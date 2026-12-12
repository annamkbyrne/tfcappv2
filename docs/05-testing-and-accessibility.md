# 05 — Testing and accessibility

Targets: the member-facing PWA and the Agent Console. Standard: **WCAG 2.2 Level AA**. Accessibility guidance below follows WCAG 2.2 and MDN's PWA best practices ("Make it accessible"), which point to MDN's accessibility docs.

## 1. Test pyramid

| Layer | Tool (suggested) | What to cover |
|---|---|---|
| Unit | Vitest | `allowlist.isWritable` (traversal, `..`, backslashes, deny wins over allow, unicode lookalikes); model alias map; session signing and expiry; rate-limit counter; agents frontmatter parser; proposal size caps |
| Function integration | Vitest + `netlify dev` or a direct handler call with a fake `Request`/`Context` | 401 without a session on **every** console route; 403 on bad `Origin`; 429 after the limit; approve re-checks the allow-list; approve refuses a stale base SHA; the background runner rejects a bad HMAC; job retries don't duplicate proposals |
| External APIs | Mocked: `msw`, or a fake Anthropic client and a fake GitHub | Claude `stop_reason` cases: `end_turn`, `tool_use`, `max_tokens`, `refusal`, 429 with `retry-after`, 529 overloaded, stream `error` event. GitHub cases: 409/422 on ref update (moved `main`), 401 expired token, 403 missing permission |
| End-to-end | Playwright (Chromium, WebKit, mobile emulation such as `devices['iPhone 15']`, `devices['Pixel 7']`) | Login → list agents → chat (mocked SSE) → job progress → proposal diff → Approve (mock GitHub) → success state; offline page; install hint on iOS emulation |
| PWA audit | Lighthouse CI (PWA/installability, performance, accessibility, best practices) and Chrome DevTools → Application → Manifest | No installability errors; manifest icons 192/512; service worker controls the page; offline start_url works |
| Accessibility | `@axe-core/playwright` in every e2e page test, plus a **manual** screen-reader pass | No serious or critical axe violations; manual checks below |
| Security | Unit + e2e assertions; `npm audit` in CI; Netlify secret scanning | No secrets in `dist/` (grep the build for key prefixes such as `sk-ant-`, `github_pat_`); CSP header present; console APIs never cached by the SW |
| Real devices | One iPhone (Safari) and one Android (Chrome) before each release | Add to Home Screen / Install, launch standalone, push opt-in from a button (iOS: Home Screen only), offline, update banner |

Run Playwright with `--trace off` in CI and switch traces on only to debug a failing test.

### Never call real Claude or GitHub in CI

Use fakes by default. If a live "smoke" test is wanted, run it by hand against a **staging** Netlify site, with a **separate** fine-grained token for a sandbox repo, a separate low-budget Claude key, and a tiny `max_tokens`.

### Deploy Previews as test environments

Every pull request gets a Netlify Deploy Preview (doc 03). Point Lighthouse CI and Playwright e2e at the preview URL. Use separate env var values per deploy context (e.g. a staging `GITHUB_BRANCH`), so previews can never commit to `main`.

## 2. Accessibility requirements (WCAG 2.2 AA), mobile-first

**Structure and semantics**
- One `<h1>` per view; a logical heading order; landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`); `lang="en"` on `<html>`, and `lang` on any Haitian Creole or Spanish passages.
- Native elements first (`<button>`, `<a href>`, `<label for>`, `<dialog>`). ARIA only when no native element fits.
- A "Skip to main content" link.

**Keyboard and focus** (2.1.1, 2.4.3, 2.4.7, 2.4.11 *Focus Not Obscured*)
- Everything works by keyboard. Focus is visible (≥ 3:1 contrast ring) and never hidden under sticky headers or the install banner.
- Dialogs (Approve confirmation, install hint) trap focus, close with Esc and return focus to the button that opened them.

**Touch and pointer** (2.5.8 *Target Size (Minimum)*: at least 24×24 CSS px; aim for 44×44 on mobile; 2.5.7 *Dragging Movements*: offer a non-drag alternative)

**Color and text** (1.4.3 contrast 4.5:1 for text, 3:1 for large text and UI parts; 1.4.4 resize to 200%; 1.4.10 reflow at 320 CSS px; 1.4.12 text spacing)
- Respect `prefers-reduced-motion` and `prefers-color-scheme`. Check contrast for both themes, and the `theme_color` against the status bar.
- Don't disable zoom (no `maximum-scale=1` / `user-scalable=no`).

**Forms and errors** (3.3.1, 3.3.2, 3.3.7 *Redundant Entry*, 3.3.8 *Accessible Authentication*)
- Visible labels. Errors are described in text and linked with `aria-describedby`.
- The console password field allows paste and password managers (`autocomplete="current-password"`), as 3.3.8 requires: no cognitive tests such as CAPTCHAs that can't be bypassed.

**Dynamic content: chat and jobs** (4.1.3 *Status Messages*)
- The streaming chat transcript is a `role="log"` region with `aria-live="polite"`. Announce on message completion, not on every token, which would overwhelm screen readers: buffer and set `aria-busy="true"` while streaming.
- Job progress uses `role="status"`. Errors use `role="alert"`.
- Each message is marked with its speaker ("Agent frontend-engineer said…") for screen readers.
- Show Markdown output as semantic HTML (lists, code blocks with labels). **Sanitize** model output (e.g. DOMPurify) before inserting it into the page, which is also an XSS defense.

**Diff viewer** (1.3.1, 1.4.1 *Use of Color*)
- Added and removed lines need a text or symbol marker (`+` / `−` and a visually hidden "added"/"removed"), not color alone.
- Offer an option to view the full file and wrap long lines (reflow).

**PWA-specific**
- The manifest `name`/`short_name` reads well when announced. Icons have adequate contrast. The install prompt and iOS hint are dismissible and never block content.
- The offline page explains the state in text and offers a retry button.
- Notifications (push) are opt-in, describe their purpose, and can be turned off in-app.

**Manual test pass before release**
- VoiceOver on iPhone (Safari and installed standalone) and TalkBack on Android (Chrome): sign in, chat, approve.
- Keyboard-only on desktop: full console flow.
- 200% zoom and 320 px width: no horizontal scroll, no clipped controls.

## 3. CI pipeline (GitHub Actions or the Netlify build)

1. `npm ci` → lint and typecheck → unit tests
2. Build → check that the bundle has no secrets
3. Netlify Deploy Preview → Playwright e2e with axe → Lighthouse CI budgets (accessibility ≥ 95, installable, performance budget for mid-range mobile)
4. Merge to `main` → production deploy → smoke test of `/` and `/manifest.webmanifest` and `/api/health`

If the team uses GitHub Actions, note that the console token deliberately has **no** Workflows permission (doc 04 §5.2), so agents can never edit CI.
