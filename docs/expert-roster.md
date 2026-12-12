# Expert roster: the agent team for The FANM Collective

**Decision (fixed):** The FANM Collective is a PWA on Netlify: a static front end, Netlify Functions for the Claude and GitHub calls, and no other servers.

This roster lists the experts (agents) needed to design, build, test and deploy the app, and to run its Agent Console. Each agent becomes one file in `.claude/agents/<name>.md` (format in [04-agent-console.md §2](04-agent-console.md)).

> **About "any OpenAI API":** this project uses **no OpenAI API**. The only AI API is the **Claude API (Anthropic)**, called from Netlify Functions, optionally through Netlify AI Gateway. The other external API is the **GitHub REST API**. The API integration engineer below owns both.

## 1. Roster

Model aliases follow doc 04 §2: `opus` = `claude-opus-5-5`, `sonnet` = `claude-sonnet-5-5`, `haiku` = `claude-haiku-5-5`.

| # | Agent (`name`) | Persona | Suggested model | One-line job description |
|---|---|---|---|---|
| 1 | `orchestrator` | – | opus | Runs the team: breaks the roadmap into tasks, routes each to the right expert, tracks progress, resolves conflicts and owns the release go/no-go. |
| 2 | `agent-architect` (meta agent) | – | opus | Builds, reviews and improves the agents themselves: writes and tunes their definitions, prompts, tools and personalities, and measures how well they perform. |
| 3 | `software-architect` | – | opus | Owns the overall technical design within the static-site + Functions constraint: module boundaries, data model in Blobs, API contracts and architecture decision records. |
| 4 | `api-integration-engineer` | – | sonnet | Integrates the external APIs (Claude Messages API and GitHub REST API): models, streaming, tool use, errors, retries, rate limits and cost. |
| 5 | `pwa-mobile-engineer` | – | sonnet | Makes the app installable and app-like on iPhone and Android: manifest, service worker, offline, install prompts, web push and the Capacitor go/no-go. |
| 6 | `security-engineer` | – | opus | Threat-models and reviews everything: password gate, sessions, secrets, the one-repo GitHub token, path allow-list, prompt-injection defenses, CSP and rate limits. |
| 7 | `agent-console-engineer` | – | sonnet | Builds the Agent Console end to end: agent list, chat, background jobs, proposals, and Approve → GitHub commit from Netlify Functions. |
| 8 | `ui-designer-apple-liquid-glass` | **Sable** | sonnet | Designs the visual layer in an Apple-inspired Liquid Glass style (translucent materials, depth, type, color and motion) as tokens and specs the front end can build. |
| 9 | `ux-designer-apple-hig` | **Wren** | sonnet | Designs flows, navigation and interaction following Apple's Human Interface Guidelines, adapted for a PWA on iOS and Android, with accessibility built in. |
| 10 | `qa-engineer` | – | sonnet | Owns quality: test strategy, unit, integration and end-to-end automation, accessibility and PWA audits, real-device checks and release sign-off. |
| 11 | `netlify-engineer` | – | sonnet | Owns the Netlify platform: build and deploy config, Functions limits, background functions, Blobs, env vars and secrets, Deploy Previews, rate-limit rules and rollbacks. |
| 12 | `frontend-engineer` *(added)* | – | sonnet | Builds the member-facing screens and components from Sable's and Wren's specs: fast on mid-range phones, accessible and wrapper-friendly. |
| 13 | `content-localization-strategist` *(added)* | – | sonnet | Owns the words and the funding data: plain-language copy, English / Haitian Creole / Spanish localization, and accuracy and freshness of grants, deadlines and resources. |

### Why the two added roles are needed

- **`frontend-engineer`:** the required roles design the UI (Sable, Wren), handle the platform layer (PWA engineer) and build the console (agent-console engineer), but none of them is responsible for building the member app's screens. Without this role, that work falls on the PWA or console engineer and slows both down.
- **`content-localization-strategist`:** the app's main value is accurate, current funding information for a multilingual South Florida audience (doc 01). Wrong deadlines or poor translations damage trust more than any bug. No technical role covers this.

### Roles considered and not added

| Role | Why not |
|---|---|
| Backend / database engineer | There are no servers or database beyond Netlify Functions and Blobs, which the Netlify engineer and software architect cover. |
| DevOps / SRE | Netlify hosts, scales and rolls back. Pipeline duties belong to the Netlify engineer and QA. |
| Separate accessibility specialist | Shared by Wren (design), Sable (contrast and motion), the frontend engineer (implementation) and QA (audits), with a WCAG skill owner named below. Add one only if audits keep failing. |
| Native iOS / Android developer | Not needed while the decision is PWA-only. The PWA engineer runs the Capacitor go/no-go (doc 02 §4). |
| Data / ML engineer | No model training. Claude is used through its API. |

## 2. Skills and which agents share them

**Lead** = owns the skill and is the reviewer of record. **Shared with** = also needs it to do their job.

| # | Skill | What it covers | Lead | Shared with |
|---|---|---|---|---|
| S1 | Team orchestration and planning | Breaking down work, routing tasks, dependency tracking, release go/no-go | `orchestrator` | `agent-architect` |
| S2 | Agent authoring (`.claude/agents`) | Frontmatter (`name`, `description`, `model`, `tools`, `personality`), system prompts, tool scoping, personas (Sable, Wren) | `agent-architect` | `orchestrator`, `agent-console-engineer` (parses the files for the console) |
| S3 | Prompt engineering and agent evaluation | Writing prompts for current Claude models, test sets, measuring and improving agent output | `agent-architect` | `api-integration-engineer`, `agent-console-engineer` |
| S4 | System architecture and decision records | Static + Functions design, module boundaries, API contracts, trade-off documents | `software-architect` | `netlify-engineer`, `security-engineer`, `orchestrator` |
| S5 | TypeScript / Node.js | Modern ESM TypeScript for the browser and Netlify Functions (Node 24) | `software-architect` | `frontend-engineer`, `pwa-mobile-engineer`, `agent-console-engineer`, `api-integration-engineer`, `netlify-engineer`, `qa-engineer` |
| S6 | Claude Messages API | `@anthropic-ai/sdk`, model IDs, streaming, tool use (`strict`, `tool_choice: auto`), effort, `stop_reason`/refusals, errors (429/529), prompt caching, AI Gateway limits | `api-integration-engineer` | `agent-console-engineer`, `agent-architect` (model choice), `security-engineer` (review) |
| S7 | GitHub REST API and fine-grained tokens | Git Database API atomic commits, Contents API, optimistic locking on refs, token scoping to one repo | `api-integration-engineer` | `agent-console-engineer`, `security-engineer` |
| S8 | Netlify Functions | Modern handler, `config` (`path`, `method`, `background`, `rateLimit`), 60 s sync/stream limit, 15 min background, payload limits, `included_files` | `netlify-engineer` | `agent-console-engineer`, `api-integration-engineer`, `software-architect`, `security-engineer` |
| S9 | Netlify Blobs data modeling | Stores, keys, strong vs eventual consistency, job, session, proposal and audit records | `netlify-engineer` | `agent-console-engineer`, `software-architect` |
| S10 | Netlify deploys, environment and secrets | Continuous deployment, Deploy Previews, deploy contexts, env var scopes, Secrets Controller, secret scanning, rollbacks | `netlify-engineer` | `security-engineer`, `qa-engineer`, `orchestrator` |
| S11 | Long-running job design | Background-function jobs, HMAC-authenticated runners, idempotent retries, progress polling, time and token budgets | `agent-console-engineer` | `netlify-engineer`, `api-integration-engineer`, `software-architect` |
| S12 | PWA platform | Manifest, service worker lifecycle and caching strategies, offline, install UX, web push (iOS Home Screen rules), Capacitor evaluation | `pwa-mobile-engineer` | `frontend-engineer`, `ux-designer-apple-hig`, `qa-engineer`, `software-architect` |
| S13 | Front-end engineering and performance | Semantic HTML, CSS, components, state, bundle size, performance on mid-range phones and weak networks | `frontend-engineer` | `pwa-mobile-engineer`, `agent-console-engineer` (console UI), `ui-designer-apple-liquid-glass` (build hand-off) |
| S14 | Web application security | Password hashing, signed `HttpOnly` sessions, CSRF/Origin checks, CSP, sanitizing model output (XSS), no secrets in the browser | `security-engineer` | `agent-console-engineer`, `netlify-engineer`, `frontend-engineer`, `qa-engineer` |
| S15 | LLM and agent safety | Prompt-injection defense, tool guardrails, path allow/deny-list, propose-only tools, human approval, audit log | `security-engineer` | `agent-console-engineer`, `api-integration-engineer`, `agent-architect` |
| S16 | Cost and rate-limit control | Token budgets per job and per day, Claude 429/`retry-after`, Netlify credits and AI Gateway limits, per-session limits | `api-integration-engineer` | `agent-console-engineer`, `netlify-engineer`, `orchestrator` |
| S17 | Apple-style visual design (Liquid Glass) | Translucent materials (`backdrop-filter`) with solid fallbacks, depth, typography, color, motion, design tokens; Apple-*inspired*, using no Apple trademarks or assets | `ui-designer-apple-liquid-glass` (Sable) | `ux-designer-apple-hig`, `frontend-engineer` |
| S18 | Interaction design and Apple HIG | Navigation, flows, iOS and Android conventions, install and push opt-in UX, empty, error and offline states | `ux-designer-apple-hig` (Wren) | `ui-designer-apple-liquid-glass`, `pwa-mobile-engineer`, `content-localization-strategist` |
| S19 | Accessibility (WCAG 2.2 AA) | Semantics, keyboard and focus, target size, contrast (including over glass), reduced motion and transparency, live regions for chat, screen-reader testing | `ux-designer-apple-hig` (Wren) | `ui-designer-apple-liquid-glass`, `frontend-engineer`, `qa-engineer` (audits), `content-localization-strategist` (plain language) |
| S20 | Test automation and quality | Vitest, mocked Claude and GitHub, Playwright (WebKit and Chromium, mobile emulation), axe, Lighthouse CI, real-device passes | `qa-engineer` | `frontend-engineer`, `agent-console-engineer`, `netlify-engineer`, `pwa-mobile-engineer` |
| S21 | Content, plain language and localization | UX copy, i18n structure, Haitian Creole and Spanish translation review, funding-data accuracy and freshness | `content-localization-strategist` | `ux-designer-apple-hig`, `frontend-engineer` (i18n wiring) |
| S22 | Domain knowledge: FANM use case | The audience, their needs and the market context in doc 01; avoiding confusion with the FANM nonprofit | `orchestrator` | `ux-designer-apple-hig`, `content-localization-strategist`, `agent-architect` |
| S23 | Technical writing | Docs, decision records, hand-off specs, runbooks (key rotation, rollback) | `software-architect` | `orchestrator`, `agent-architect`, `netlify-engineer`, `security-engineer` |

## 3. Skills by agent (quick lookup)

| Agent | Leads | Shares |
|---|---|---|
| `orchestrator` | S1, S22 | S2, S4, S10, S16, S23 |
| `agent-architect` | S2, S3 | S1, S6, S15, S22, S23 |
| `software-architect` | S4, S5, S23 | S8, S9, S11, S12 |
| `api-integration-engineer` | S6, S7, S16 | S3, S5, S8, S11, S15 |
| `pwa-mobile-engineer` | S12 | S5, S13, S18, S20 |
| `security-engineer` | S14, S15 | S4, S6, S7, S8, S10, S23 |
| `agent-console-engineer` | S11 | S2, S3, S5, S6, S7, S8, S9, S13, S14, S15, S16, S20 |
| `ui-designer-apple-liquid-glass` (Sable) | S17 | S13, S18, S19 |
| `ux-designer-apple-hig` (Wren) | S18, S19 | S12, S17, S21, S22 |
| `qa-engineer` | S20 | S5, S10, S12, S14, S19 |
| `netlify-engineer` | S8, S9, S10 | S4, S5, S11, S14, S16, S20, S23 |
| `frontend-engineer` | S13 | S5, S12, S14, S17, S19, S20, S21 |
| `content-localization-strategist` | S21 | S18, S19, S22 |

## 4. How the team works together

- **Orchestrator flow:** product questions → Wren and the content strategist; design → Sable and Wren; technical design → software architect (with the Netlify and security engineers); build → frontend, PWA, agent-console and API integration engineers; verify → QA; ship → Netlify engineer; the orchestrator makes the go/no-go call.
- **Mandatory reviews:** the security engineer reviews every change to auth, functions, tokens, the allow-list or CSP. QA signs off every release. The agent architect reviews every change to `.claude/agents/`.
- **Console guardrail:** agents working through the Agent Console can only *propose* changes, and only to allow-listed paths. The paths `netlify/`, `netlify.toml`, `.github/`, `.claude/`, `scripts/` and the package manifests are changed by hand, after security review (doc 04 §5.3).
- **Improvement loop:** the agent architect reviews the console's audit log and QA results each cycle and tunes agent prompts, tools and model choice.
