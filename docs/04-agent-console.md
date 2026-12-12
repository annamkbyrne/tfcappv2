# 04 — Agent Console: design, security and long-running jobs

The Agent Console is a page inside the deployed app (`/console`) that:

1. **lists every agent** in `.claude/agents/` with its name, model and personality;
2. lets the signed-in user **chat with any agent**. Claude is called **only from a Netlify Function**, with the key in an environment variable;
3. lets an agent **propose code changes**. A change is committed to GitHub **only after the user clicks Approve**, and the commit triggers a Netlify redeploy.

Sources: Claude API docs — [Messages API (create)](https://platform.claude.com/docs/en/api/messages/create), [Models overview](https://platform.claude.com/docs/en/models/overview), [Tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools), [Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming), [Rate limits](https://platform.claude.com/docs/en/api/rate-limits), [Errors](https://platform.claude.com/docs/en/api/errors). GitHub — [Repository contents API](https://docs.github.com/en/rest/repos/contents) (spec from [github/rest-api-description](https://github.com/github/rest-api-description)), [Git database API: blobs/trees/commits/refs](https://docs.github.com/en/rest/git), [Managing personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), [Permissions for fine-grained PATs](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens). Netlify — see doc 03.

## 1. User flow

```
/console  ──(no session)──▶ password screen ──POST /api/auth/login──▶ session cookie
   │
   ├─ Agent list (cards): name · model · personality · description
   │
   ├─ Chat with <agent>: streamed replies; long tasks become "jobs" with a progress view
   │
   └─ Proposals inbox: each proposal shows agent, summary, files and a unified diff
          [Approve] ──▶ server re-validates ──▶ GitHub commit on main ──▶ Netlify deploy
          [Reject]  ──▶ proposal marked rejected (kept in the audit log)
```

## 2. Agent definitions (`.claude/agents/*.md`)

Claude Code subagent files are Markdown with YAML frontmatter, and the body is the system prompt. Standard frontmatter keys are `name`, `description`, `tools` and `model`, where `model` is an alias such as `opus`, `sonnet`, `haiku` or `inherit`, or a full model ID. **"Personality" is not a standard key**, so we add one. Claude Code ignores keys it doesn't know.

```markdown
---
name: frontend-engineer
description: Builds and fixes the PWA's UI, service worker and accessibility.
model: sonnet
personality: Calm, precise, explains trade-offs in plain language, asks before big refactors.
tools: Read, Edit, Grep, Glob
---
You are the frontend engineer for The FANM Collective PWA...
```

**How the console reads them:** at build time, `scripts/build-agents.mjs` parses every `.claude/agents/*.md` file into `dist/agents.json`, which holds `{ name, description, model, apiModel, personality, systemPrompt }`. The file is bundled into functions with `included_files` (doc 03). The list stays exactly in step with the deployed commit, and there are no GitHub reads at runtime. `systemPrompt` is used **server-side only**: the `GET /api/agents` response leaves it out.

**Model alias → Claude API model ID** (from the Models overview, December 2026):

| Frontmatter `model` | API model ID | Notes |
|---|---|---|
| `opus` / `inherit` / missing | `claude-opus-5-5` | Default. $4 / $20 per MTok. Adaptive thinking always on; default effort `medium`. |
| `sonnet` | `claude-sonnet-5-5` | $2 / $10 per MTok. Fast. |
| `haiku` | `claude-haiku-5-5` | From $0.10 / $0.50 per MTok. Cheapest; good for triage. |
| `fable` | `claude-fable-5-2` | Most capable; $8 / $40 per MTok. Only on purpose. |
| full ID (e.g. `claude-opus-5-5`) | used as-is | Validate against an allow-list of known IDs. |

Keep the mapping in one server file (`netlify/lib/models.ts`) so a model update is a one-line change. Never append date suffixes to these IDs.

## 3. Calling Claude from a Netlify Function

Use the official TypeScript SDK `@anthropic-ai/sdk`. `new Anthropic()` reads `ANTHROPIC_API_KEY`, plus `ANTHROPIC_BASE_URL` when AI Gateway injects it.

Current API behavior to design around (Claude docs, December 2026):

- **Opus 5.5 / Sonnet 5.5:** forced `tool_choice` (`any` / `tool`) returns **400**. Use `tool_choice: {type: "auto"}`, name the tool in the prompt, and set `strict: true` on tool definitions.
- **No assistant prefill** on current models. Control output format with the system prompt or structured outputs.
- **Thinking:** Opus 5.5 always uses adaptive thinking, and `{type: "disabled"}` or `budget_tokens` returns 400. Control depth and cost with `output_config: { effort: "low" | "medium" | "high" }`: `low` for chat, `medium` or `high` for code proposals.
- **Do not send `temperature` / `top_p` / `top_k`.** They are removed on current models and return 400.
- **Check `stop_reason` before reading content:** `end_turn`, `tool_use`, `max_tokens`, `pause_turn`, or `refusal` (which comes with `stop_details`). Show refusals to the user as a clear message.
- **Streaming:** events are `message_start` → `content_block_start/delta/stop` … → `message_delta` (cumulative `usage`) → `message_stop`, plus `ping` and `error` (e.g. `overloaded_error`). Ignore unknown event types. With the SDK, use `client.messages.stream(...)` and `await stream.finalMessage()`.
- **Errors:** 429 `rate_limit_error` (respect `retry-after`, which spend-cap 429s don't carry), 529 `overloaded_error`, 413 `request_too_large`. The SDK retries twice by default, so don't add your own retry loop on top.
- **Refusal fallbacks:** with your own API key, opt in to server-side fallbacks (beta header `server-side-fallback-2026-07-01`, `fallbacks: "default"`). **AI Gateway passes no request headers**, so with AI Gateway, handle `stop_reason: "refusal"` in code instead.
- **Prompt caching:** put the agent's (stable) system prompt first with `cache_control: { type: "ephemeral" }` to cut cost on repeated chats. AI Gateway supports only the 5-minute cache.

### Chat endpoint (streams; must finish inside 60 s)

```ts
// netlify/functions/agent-chat.mts
import Anthropic from "@anthropic-ai/sdk";
import type { Config, Context } from "@netlify/functions";
import { requireSession } from "../lib/auth.ts";
import { checkRate } from "../lib/ratelimit.ts";
import { getAgent } from "../lib/agents.ts";
import { TOOLS } from "../lib/tools.ts";

const client = new Anthropic();

export default async (req: Request, context: Context) => {
  const denied = await requireSession(req, context); if (denied) return denied;
  const limited = await checkRate(context, "chat", 30, 3600); if (limited) return limited;

  const agent = getAgent(context.params.name);
  if (!agent) return new Response("Unknown agent", { status: 404 });
  const { messages } = await req.json();           // validate: array, roles, size caps

  const stream = client.messages.stream({
    model: agent.apiModel,
    max_tokens: 8000,
    output_config: { effort: "low" },
    system: [{ type: "text", text: agent.systemPrompt, cache_control: { type: "ephemeral" } }],
    tools: TOOLS.readOnly,                           // read_file, list_files, propose_change
    messages,
  });

  // Re-emit text deltas as Server-Sent Events. If the model asks for a tool,
  // end the stream with {type:"needs_job"} and the client converts the turn into a background job.
  const body = new ReadableStream({
    async start(controller) {
      const enc = new TextEncoder();
      const send = (o: unknown) => controller.enqueue(enc.encode(`data: ${JSON.stringify(o)}\n\n`));
      try {
        for await (const ev of stream) {
          if (ev.type === "content_block_delta" && ev.delta.type === "text_delta") send({ type: "text", text: ev.delta.text });
        }
        const final = await stream.finalMessage();
        send({ type: "done", stop_reason: final.stop_reason, content: final.content, usage: final.usage });
      } catch (e) {
        send({ type: "error", message: "Agent call failed" });   // never echo raw upstream errors
      } finally { controller.close(); }
    },
  });
  return new Response(body, { headers: { "content-type": "text/event-stream", "cache-control": "no-store" } });
};

export const config: Config = { path: "/api/agents/:name/chat", method: "POST" };
```

### Tools the agents get (custom client tools, executed by our function)

| Tool | What it does | Guardrails |
|---|---|---|
| `list_files({ dir })` | Lists repo paths (GitHub `GET /repos/{o}/{r}/contents/{path}` or the git tree) | Read-only; hides denied paths |
| `read_file({ path })` | Returns file text at the deployed commit | Allow-listed read paths; size cap (e.g. 100 KB); never `.env*` |
| `propose_change({ summary, files: [{ path, action: "create"\|"update"\|"delete", content }] })` | **Stores a proposal in Blobs. It never commits.** | Paths checked against the write allow-list, file count and size caps, text only |

Define each with `name`, `description`, a JSON-Schema `input_schema` with `additionalProperties: false` and `required`, and `strict: true`. Return all results for one assistant turn in **one** user message of `tool_result` blocks, with `is_error: true` on failures. Parse tool inputs with `JSON.parse`, never by string matching.

Why a hand-written tool loop instead of a hosted agent product: the user's requirement is that Claude is called from a Netlify Function, and the critical step (commit) needs **human approval outside the model loop**. A manual loop on the Messages API makes it easy to guarantee that no tool can commit. Claude Managed Agents, which host the loop and a sandbox, could be evaluated later, but they would move code execution off Netlify.

## 4. Long agent jobs within Netlify's time limits

Hard limits: **60 s** for synchronous and streaming functions, **15 min** for background functions, which return 202 immediately, can't stream, accept at most **256 KB** of payload and are **retried** on error.

**Pattern: job record in Blobs, background runner, client polling.**

```
Client                    agent-job-start (sync)          agent-job-run (background)        Blobs (strong)
  │ POST /api/jobs ───────▶ auth + rate limit
  │                         create job {id, agent, messages, status:"queued"} ─────────────────▶ jobs/{id}
  │                         fetch(/api/jobs/run, {id}, X-Job-Sig: HMAC(id)) ─▶ 202
  │ ◀── 201 {id} ───────────┘                           verify HMAC; load job; if status
  │                                                      ∉ {queued, retrying} → exit (idempotent)
  │                                                      loop: messages.create → tools → ...
  │                                                        write progress events ─────────────▶ jobs/{id}
  │ GET /api/jobs/{id} (every 2–3 s, or back off) ──────────────────────────────────────────────▶ read
  │ ◀── {status, events[], proposalId?}                  final: status "done" | "failed"
```

Rules:
- **Only an ID crosses into the background function.** The conversation lives in Blobs, which avoids the 256 KB payload cap.
- **Authenticate the background runner.** Its path is public, so require an HMAC signature header made with `INTERNAL_JOB_SECRET` over `jobId + timestamp`, with a short validity window.
- **Idempotency:** retries happen at +1 min and +2 min. Store a `step` counter and the full message history after every model call. A retry resumes from the last saved step and never repeats a `propose_change` (dedupe by `tool_use_id`).
- **Budget inside the loop:** stop at about 13 minutes of wall time, a maximum number of turns (e.g. 25) and a token budget per job. Mark the job `"paused"` with a "Continue" button rather than being killed at 15 min.
- **Per-call timeout:** set the SDK `timeout` so a single model call can't eat the whole window. For large outputs use streaming plus `finalMessage()` even in the background function, because the SDK advises streaming for long requests.
- **Use Blobs with `consistency: "strong"`** for job reads and writes. The default eventual consistency can show stale status for up to 60 s.
- **Short chats stay synchronous** (streamed, `effort: "low"`). When the model wants tools, or the user asks for a code change, the UI moves the turn to a job.
- **Cancel:** `POST /api/jobs/{id}/cancel` sets `status: "cancel_requested"`, and the loop checks it between steps.

## 5. Security

### 5.1 Password gate

Netlify's built-in password protection depends on the plan: basic protection is on legacy Pro plans, team login on Enterprise, and credit-based plans use "project visibility". So we implement an **app-level gate** that only protects the console and its APIs:

- `CONSOLE_PASSWORD_HASH` is stored as a **scrypt or argon2 hash**, never the plain password. Compare with a constant-time check (`crypto.timingSafeEqual` on derived keys).
- On success, set a cookie `fanm_session=<random id>.<HMAC>`, with `HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=28800` (8 h). Store the session in Blobs (`sessions/{id}`, strong) with its expiry, so logout and "log out everywhere" work.
- **Every** console function calls `requireSession()` first: the list, chat, jobs, proposals and approve endpoints. Hiding the page alone is not protection.
- **CSRF:** `SameSite=Strict`, plus a check that `Origin` equals the site URL on every POST.
- **Brute force:** strict rate limit on `/api/auth/login` (e.g. 5 per 15 min per IP) using Netlify's `config.rateLimit` (`windowSize`, `windowLimit`, `aggregateBy: "ip"`), plus a Blobs counter with increasing lockout.
- Optional later: replace the shared password with Netlify Identity or another auth provider, plus per-user roles. If the site uses Netlify's team login protection, the function receives `context.user`.

### 5.2 GitHub token limited to one repository

Create a **fine-grained personal access token** (GitHub → Settings → Developer settings → Fine-grained tokens):

- **Resource owner:** `annamkbyrne`
- **Repository access:** *Only select repositories* → `annamkbyrne/tfcappv2`
- **Permissions:** Repository → **Contents: Read and write**. Metadata: read is added automatically. **Grant nothing else**: no Workflows, Administration, Secrets or Actions. Without Workflows, the token cannot change `.github/workflows/*`, so CI cannot be tampered with.
- **Expiration:** a set date, e.g. 90 days, with a calendar reminder to rotate it. GitHub allows 1 to 366 days or none; avoid "none".
- Store it as `GITHUB_TOKEN` in Netlify with Functions scope and *Contains secret values* ticked.
- If the repo moves to an organization, the org can require approval for fine-grained PATs. Consider a **GitHub App** for the long term, which GitHub recommends for long-lived integrations.

Optional: protect `main` with branch protection or rulesets (e.g. require Netlify's build check) and have the token write to `agent-proposals/*` branches instead (§6).

### 5.3 Allow-list of paths agents may change

Enforce it **twice**: when `propose_change` stores the proposal, and again in `proposal-approve` just before committing. The proposal in Blobs could in theory be tampered with or created by a bug, so the second check matters.

```ts
// netlify/lib/allowlist.ts
const ALLOW = [/^src\//, /^public\/(?!sw\.js$)/, /^docs\//, /^tests\//, /^content\//];
const DENY  = [
  /^netlify\//,          // functions, including auth and approval code: agents must not weaken their own guardrails
  /^netlify\.toml$/,     // headers, redirects, functions config
  /^\.github\//,         // CI
  /^\.claude\//,         // agent definitions and settings (change these by hand only)
  /^scripts\//,          // build scripts run during deploy
  /^package(-lock)?\.json$/, /^pnpm-lock\.yaml$/, /^yarn\.lock$/,  // supply chain
  /(^|\/)\.env/,         // secrets
  /^public\/sw\.js$/,    // service worker controls all caching; review by hand
];
export function isWritable(p: string): boolean {
  if (p.length > 200 || p.includes("\\") || p.startsWith("/") || p.split("/").some(s => s === ".." || s === "." || s === "")) return false;
  if (!/^[\w.\-\/]+$/.test(p)) return false;       // no spaces, control or unicode-lookalike characters
  return ALLOW.some(r => r.test(p)) && !DENY.some(r => r.test(p));
}
```

Also cap each proposal (e.g. ≤ 20 files, ≤ 200 KB per file, text/UTF-8 only, no binary) and show the full diff before Approve.

### 5.4 No secrets in the browser

- The browser only ever talks to `/api/*` on the same origin. `ANTHROPIC_API_KEY`, `GITHUB_TOKEN` and `SESSION_SECRET` exist only in function environment variables.
- Never return upstream error bodies, headers or stack traces to the client. Log them server-side, with redaction.
- `GET /api/agents` leaves out system prompts. Proposals show only diffs.
- Keep secrets out of the repo, out of `netlify.toml`, out of client bundles and out of `VITE_*` / `PUBLIC_*` variables. Netlify's secret scanning flags leaked values in builds, and the build should fail on it.
- The service worker must never cache `/api/*` console responses (doc 02 §5).
- CSP `connect-src 'self'` (doc 03) stops injected scripts from sending data to other origins.

### 5.5 Rate limits and cost controls

| Layer | Limit (starting point) |
|---|---|
| `/api/auth/login` | 5 / 15 min / IP (Netlify `config.rateLimit`) and lockout |
| `/api/agents/:name/chat` | 30 / hour / session; max 20 messages per conversation; max input size (e.g. 50 KB) |
| `/api/jobs` | 10 / hour / session; at most 2 concurrent jobs |
| `/api/proposals/:id/approve` | 10 / hour; one approve at a time (lock in Blobs) |
| Spend | Daily budget: sum `usage` tokens × price per model into Blobs and refuse new jobs past `AGENT_DAILY_BUDGET_USD`. Also set a spend limit in the Claude Console (own key) or watch Netlify credits (AI Gateway; per-team per-minute limits apply). |
| Upstream | Respect Claude 429 `retry-after` and show "busy, try again". |

Netlify's `config.rateLimit` takes `windowSize` (seconds), `windowLimit`, `aggregateBy: "ip" | "domain"` and `action: "rate_limit" | "rewrite"`. Plan availability for rule types varies, so check the plan. For per-session limits use a Blobs counter (strong consistency).

### 5.6 Prompt injection and approval integrity

- Treat everything the model produces, and every file it reads, as **untrusted data**. Files can contain text that tries to steer the agent.
- The only path to a commit is a **human clicking Approve** on a proposal they can read. The model has no commit tool.
- The approve endpoint commits **exactly** the stored, re-validated proposal, identified by ID and a content hash shown in the UI. It accepts no file content from the client at approval time.
- Record a **stale-base check**: the proposal stores the base commit SHA. If `main` has moved and any touched file changed, ask the user to regenerate the proposal.
- Keep an **audit log** in Blobs (`audit/{date}/{id}`) with who approved, when, the agent, the files, the commit SHA and the deploy.

## 6. Approve → commit → redeploy

**Multi-file, atomic commit with the Git Database API** (these endpoints fall under the fine-grained **Contents: write** permission. Check this against GitHub's [fine-grained permissions table](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens) when creating the token):

1. `GET /repos/{owner}/{repo}/git/ref/heads/main` → `baseSha`
2. `GET /repos/{owner}/{repo}/git/commits/{baseSha}` → `baseTreeSha`
3. For each file: `POST /repos/{owner}/{repo}/git/blobs` `{ content, encoding: "utf-8" }` → blob SHA (deletions: tree entry with `sha: null`)
4. `POST /repos/{owner}/{repo}/git/trees` `{ base_tree: baseTreeSha, tree: [{ path, mode: "100644", type: "blob", sha }] }`
5. `POST /repos/{owner}/{repo}/git/commits` `{ message, tree, parents: [baseSha], author: { name: "FANM Agent Console", email: "<noreply address>" } }`
6. `PATCH /repos/{owner}/{repo}/git/refs/heads/main` `{ sha: newCommitSha, force: false }`. This fails if `main` moved, which is our optimistic lock.

Single-file alternative: `PUT /repos/{owner}/{repo}/contents/{path}` with `message`, base64 `content`, `sha` (**required when updating** an existing file) and `branch`. GitHub warns that parallel PUT/DELETE calls conflict, so run them one after another. It makes one commit per file, which is why the Git Database API is preferred.

Headers: `Authorization: Bearer ${GITHUB_TOKEN}`, `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`.

Commit message convention: `agent(<agent-name>): <summary>` with a trailer `Proposal-Id: <id>` and `Approved-By: console`.

**Redeploy:** Netlify continuous deployment builds every push to `main`, so no extra call is needed. Return the commit URL to the UI, then poll for the new deploy, or just tell the user "Deploying — usually 1–2 minutes". If the change breaks the site, roll back in Netlify (one click) and revert the commit.

**Safer variant (recommended once the team grows):** commit to a branch `agent/<proposal-id>` and open a pull request (needs Pull requests: write as well). Netlify builds a **Deploy Preview**, the user checks it, and merging deploys production. The Approve button becomes "Approve & merge".

## 7. Build checklist for the agent team

- [ ] `scripts/build-agents.mjs` → `dist/agents.json` (frontmatter parse, alias → model ID, strip prompts from the public view)
- [ ] `netlify/lib/auth.ts` (hash check, signed session cookie, Blobs sessions, Origin check)
- [ ] `netlify/lib/ratelimit.ts` and `config.rateLimit` on login
- [ ] `netlify/lib/claude.ts` (client, model map, effort per route, refusal handling, usage accounting)
- [ ] `netlify/lib/tools.ts` (strict schemas; `propose_change` stores only)
- [ ] `netlify/lib/allowlist.ts` (+ unit tests, doc 05)
- [ ] `netlify/lib/github.ts` (Git Database API commit, optimistic lock)
- [ ] Job start / run (background) / status / cancel functions with HMAC and idempotency
- [ ] Console UI: agent cards, chat (SSE), job progress, proposals with diff viewer, Approve/Reject with confirmation dialog
- [ ] Audit log and daily budget
