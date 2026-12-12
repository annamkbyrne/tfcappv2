# The FANM Collective PWA: research docs

Context for the team of expert agents that will build the app: a mobile-friendly, installable **Progressive Web App** deployed on **Netlify**, plus an in-app **Agent Console** for chatting with this repo's agents and approving the code changes they propose.

Research date: **December 2026**. Platform limits and model IDs change, so re-check the linked official docs before relying on a number.

## Index

| # | Doc | Answers |
|---|---|---|
| 01 | [Use case: The FANM Collective](01-use-case-fanm-collective.md) | Who the app is for, market data with sources, the use case as structured fields, open questions |
| 02 | [PWA installability (iPhone and Android) and native wrappers](02-pwa-installability.md) | Manifest and service-worker requirements, iOS vs Android install and push behavior, when Capacitor is worth it |
| 03 | [Architecture: static Netlify site + Functions](03-architecture-netlify.md) | Netlify limits (60 s / 15 min / payloads), Blobs, env vars, AI Gateway, repo layout, `netlify.toml`, deploy flow |
| 04 | [Agent Console](04-agent-console.md) | Listing `.claude/agents`, calling Claude from a function, tools, long jobs via background functions, password gate, one-repo fine-grained token, path allow-list, rate limits, Approve → commit → redeploy |
| 05 | [Testing and accessibility](05-testing-and-accessibility.md) | Test pyramid, mocks, Playwright + axe + Lighthouse, WCAG 2.2 AA checklist for chat, diff viewer and PWA |
| 06 | [API keys and secrets](06-api-keys-and-secrets.md) | Which keys are needed, how to create them and where to put them |
| – | [Expert roster](expert-roster.md) | The agent team (13 roles), each role's job, and which agents share each skill |

## Key decisions (summary)

1. **Installable PWA first, no native wrapper in v1.** Android Chrome installs it as a real app (WebAPK). iPhone users install via Share → Add to Home Screen, which is also required on iOS before web push can work. Capacitor only if App Store presence or iOS-native capabilities become requirements (doc 02 §4).
2. **Static site on the Netlify CDN plus Netlify Functions under `/api/*` on the same origin.** Secrets live only in function environment variables. Netlify Blobs (strong consistency where needed) stores sessions, jobs, proposals and the audit log (doc 03).
3. **Claude is called only from functions** with the official `@anthropic-ai/sdk`. Default model `claude-opus-5-5`; agents can pick `claude-sonnet-5-5` / `claude-haiku-5-5` through their frontmatter `model` alias (doc 04 §2).
4. **Long agent work runs as background-function jobs** (≤ 15 min) with progress in Blobs and client polling. Short chats stream inside the 60 s limit (doc 04 §4).
5. **Agents can only *propose* changes.** A human clicks Approve, the server re-validates the path allow-list, and the server commits atomically through the GitHub Git Database API with a fine-grained token for **this repo only** (Contents read/write). Netlify redeploys on the push (doc 04 §5–6).
6. **Is an API key needed?** Yes, for the Agent Console only. Either use Netlify **AI Gateway**, which needs no key of your own on credit-based plans, or add your own `ANTHROPIC_API_KEY` in Netlify. A **GitHub fine-grained token** and a **console password hash** are always required. None were committed here; follow doc 06.

## How agents should use these docs

- Treat each doc's checklist as acceptance criteria.
- Items marked **Assumption** in doc 01 must be confirmed with the product owner before UX or content work.
- Security rules in doc 04 §5 are non-negotiable. In particular, agents must never propose changes to `netlify/`, `netlify.toml`, `.github/`, `.claude/`, `scripts/` or package manifests; those paths are on the deny-list.

## Sources and how they were read

- **MDN PWA guides:** read from MDN's source repository, [mdn/content](https://github.com/mdn/content/tree/main/files/en-us/web/progressive_web_apps), because developer.mozilla.org was not reachable from the research environment. The content is the same as on the website.
- **Netlify docs** (docs.netlify.com): read through a web-scraping service, for the same reason. Pages: Functions overview, API reference, configuration/default values, background functions, environment variables, Blobs, AI Gateway, rate limiting, password protection. Build hooks, continuous deployment and Secrets Controller came from search summaries of the Netlify docs.
- **Claude API docs:** read directly from platform.claude.com (Messages API, Models overview, Tool use, Streaming, Rate limits, Errors).
- **GitHub REST docs:** the contents endpoint was read from GitHub's OpenAPI description ([github/rest-api-description](https://github.com/github/rest-api-description)); token guidance from the docs source ([github/docs](https://github.com/github/docs)).
- **Use case and market:** public web sources cited inline in doc 01. No private product brief was used.
