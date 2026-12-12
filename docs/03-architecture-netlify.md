# 03 — Architecture: static Netlify site + Netlify Functions

Sources (Netlify docs, read December 2026): [Functions overview](https://docs.netlify.com/build/functions/overview/), [Functions API reference](https://docs.netlify.com/build/functions/api/), [Configuration for functions (default values)](https://docs.netlify.com/build/functions/configuration/), [Background Functions](https://docs.netlify.com/build/functions/background-functions/), [Environment variables and functions](https://docs.netlify.com/build/functions/environment-variables/), [Netlify Blobs](https://docs.netlify.com/build/data-and-storage/netlify-blobs/), [AI Gateway](https://docs.netlify.com/build/ai-gateway/overview/), [Secrets Controller](https://docs.netlify.com/build/environment-variables/secrets-controller/), [Build hooks](https://docs.netlify.com/build/configure-builds/build-hooks/), [Create deploys](https://docs.netlify.com/deploy/create-deploys/), [Rate limiting](https://docs.netlify.com/manage/security/secure-access-to-sites/rate-limiting/).

## 1. Platform facts that drive the design

| Limit / fact | Value (Netlify docs) |
|---|---|
| Synchronous function execution limit | **60 seconds** (not configurable) |
| Streaming response | **60 seconds** execution limit, **20 MB** response |
| Background function | runs up to **15 minutes**; client gets an immediate empty **202**; return value discarded; **no streaming** |
| Background function retries on error | retry after **1 minute**, then again **2 minutes** later, so handlers must be **idempotent** |
| Scheduled function limit | 30 seconds |
| Buffered request/response payload | **6 MB** (binary bodies are base64-encoded, so about 4.5 MB of binary) |
| Background request payload | **256 KB** |
| Memory | 1024 MB default; configurable from 1024 to 4096 MB (`memory`) or 0.5 to 2 vCPU (`vcpu`) |
| Handler shape | `export default async (req: Request, context: Context) => Response` plus `export const config: Config = { path, method, background, rateLimit, ... }` |
| `context.waitUntil()` | keeps doing work after the response is sent, within the same execution limit |
| Env vars in functions | `process.env.X`. Variables set in **`netlify.toml` are NOT available to functions**: set them in the UI, CLI or API, with the **Functions** scope. Values are fixed **at deploy time**, so redeploy after changing them. |
| Secrets | Mark a variable "Contains secret values" (Secrets Controller). Only code running on Netlify receives the raw value, and secret scanning checks build output. |
| Netlify Blobs | key/value store via `@netlify/blobs` `getStore(name)`. **Eventual consistency by default** (updates propagate within 60 s); `consistency: "strong"` per store or per read. Keys ≤ 600 bytes, objects ≤ 5 GB, metadata ≤ 2 KB. Default region `us-east-2`. |
| Deploy on git push | Continuous deployment: a commit to the production branch triggers a production deploy, and pull requests get Deploy Previews. Build hooks (a plain POST URL) can also trigger builds. |
| Bundling extra files into functions | `[functions] included_files = [...]` in `netlify.toml` (glob patterns relative to the base directory) |
| AI Gateway | On **credit-based plans**, Netlify injects `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` into functions, so `new Anthropic()` works with **no key of your own**. It bills Netlify credits. Limits: input context **200k tokens**, **no request headers passed through** (so no `anthropic-beta` headers), 5-minute prompt cache only, no batch. Per-team rate limit: Free 90, Personal 450, Pro 1,800, Enterprise 9,000 credits/minute ($1 = 180 credits). It is **disabled automatically if you set your own `ANTHROPIC_API_KEY`**. |

## 2. Recommended shape

```
Browser / installed PWA (static files on Netlify CDN)
  ├─ index.html, app JS/CSS, manifest.webmanifest, sw.js, icons
  ├─ /console        → Agent Console UI (doc 04), behind a password gate
  │
  └─ fetch('/api/...')  same origin, cookie session
         │
Netlify Functions (netlify/functions/*.mts, Node 24 runtime)
  ├─ auth-login            POST /api/auth/login        (rate-limited)
  ├─ auth-logout           POST /api/auth/logout
  ├─ agents-list           GET  /api/agents            (reads bundled agents.json)
  ├─ agent-chat            POST /api/agents/:name/chat (streams ≤ 60 s)
  ├─ agent-job-start       POST /api/jobs              (creates job, kicks background fn)
  ├─ agent-job-run         (background: true) /api/jobs/run  (≤ 15 min tool loop)
  ├─ agent-job-status      GET  /api/jobs/:id          (polling)
  ├─ proposals-list/get    GET  /api/proposals[/:id]
  ├─ proposal-approve      POST /api/proposals/:id/approve → GitHub commit
  ├─ proposal-reject       POST /api/proposals/:id/reject
  └─ app APIs              e.g. GET /api/funding, /api/events (public content)
         │
         ├─ Netlify Blobs: sessions, rate-limit counters, jobs, proposals, audit log
         ├─ Claude API (Messages API) via AI Gateway or own key
         └─ GitHub REST API (fine-grained PAT, one repo) → commit → Netlify auto-deploy
```

### Why this shape

- **Static first:** the member-facing app is static HTML/JS on the CDN. It is fast on weak mobile connections and installable (doc 02). Content can start as JSON files in the repo and move to Blobs or a database later.
- **Functions only where a secret or server logic is needed:** calling Claude, talking to GitHub, checking the password. **No secret ever reaches the browser.**
- **Same origin:** the API lives under `/api/*` on the same domain. That means no CORS, and the session cookie can be `SameSite=Strict`.
- **Blobs instead of a database for v1:** jobs, proposals and sessions are small JSON documents keyed by ID. Use `consistency: "strong"` for anything read right after it is written (job status, proposal state, rate counters).

## 3. Repository layout (proposed)

```
/                       repo root
├─ netlify.toml         build, headers, functions config (no secrets here)
├─ package.json
├─ public/              static assets (manifest, icons, sw.js, _headers)
├─ src/                 app source (framework TBD by the frontend agent; vanilla or Vite)
├─ netlify/functions/   *.mts functions (one per route above)
├─ netlify/lib/         shared server code: auth.ts, github.ts, claude.ts, allowlist.ts
├─ scripts/build-agents.mjs   reads .claude/agents/*.md → dist/agents.json at build
├─ .claude/agents/      agent definitions (doc 04 §2)
├─ tests/               unit + Playwright e2e (doc 05)
└─ docs/                this folder
```

Example `netlify.toml`:

```toml
[build]
  command = "npm run build"        # runs scripts/build-agents.mjs then the app build
  publish = "dist"

[functions]
  directory = "netlify/functions"
  node_bundler = "esbuild"
  included_files = ["dist/agents.json"]

[[headers]]
  for = "/*"
  [headers.values]
    Content-Security-Policy = "default-src 'self'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Permissions-Policy = "camera=(), microphone=(), geolocation=()"

[[headers]]
  for = "/sw.js"
  [headers.values]
    Cache-Control = "no-cache"

[[headers]]
  for = "/manifest.webmanifest"
  [headers.values]
    Content-Type = "application/manifest+json"
```

Note: `netlify.toml` must not hold secrets, and its variables don't reach functions anyway.

## 4. Function sketch (TypeScript, modern signature)

```ts
// netlify/functions/agents-list.mts
import type { Config, Context } from "@netlify/functions";
import { requireSession } from "../lib/auth.ts";
import agents from "../../dist/agents.json" with { type: "json" };

export default async (req: Request, context: Context) => {
  const denied = await requireSession(req, context);  // returns a 401 Response or null
  if (denied) return denied;
  return Response.json(agents, { headers: { "Cache-Control": "no-store" } });
};

export const config: Config = { path: "/api/agents", method: "GET" };
```

## 5. Environment variables (set in the Netlify UI with Functions scope and "Contains secret values" ticked; never in the repo)

| Name | Needed? | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | **Only if not using AI Gateway** | Claude API key from the Claude Console. Setting it turns AI Gateway off for Anthropic. |
| `GITHUB_TOKEN` | **Yes**, for Approve → commit | Fine-grained PAT limited to `annamkbyrne/tfcappv2`, Contents: read & write (doc 04 §5) |
| `GITHUB_REPO` | Yes | `annamkbyrne/tfcappv2` (not secret) |
| `GITHUB_BRANCH` | Yes | `main`, or a staging branch (doc 04 §6) |
| `CONSOLE_PASSWORD_HASH` | Yes | scrypt/argon2 hash of the console password (never the plain password) |
| `SESSION_SECRET` | Yes | ≥ 32 random bytes, used to sign session cookies |
| `INTERNAL_JOB_SECRET` | Yes | HMAC key the job-start function uses to authenticate calls to the background runner |
| `AGENT_DAILY_BUDGET_USD` | Optional | soft spend cap enforced by the app |

See doc 06 for step-by-step setup.

## 6. Deploy flow

1. Connect the GitHub repo to Netlify (continuous deployment). Production branch: `main`.
2. Every push to `main` builds and deploys, including the commits made by the Approve button. Pull requests get Deploy Previews, which is useful if proposals go to a branch first (doc 04 §6).
3. Deploys are immutable and can be rolled back in one click. That is the safety net if an approved agent change breaks the site.
4. Env var changes need a redeploy, because values are fixed at deploy time.
