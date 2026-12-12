# 06 — API keys and secrets: what is needed and how to add it

**Short answer:** the public PWA needs **no** key. The **Agent Console** needs three secrets: a Claude credential, a GitHub token, and a console password with its session secrets. **Never commit any of them to this repo**: all go into Netlify's environment variables. They were *not* added to this repository, on purpose. An AI agent cannot create these keys for you; each needs your own account login.

## 1. Claude (Anthropic) access: two options

| Option | When to choose | What to do |
|---|---|---|
| **A. Netlify AI Gateway (no key of your own)** | Your Netlify team is on a **credit-based plan** (Free, Personal or Pro) and you're fine paying in Netlify credits | Do nothing. Netlify injects `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` into functions automatically, once the site has had at least one production deploy. Limits: 200k-token input, no beta headers, 5-minute prompt cache, per-team per-minute credit limit (Free 90, Personal 450, Pro 1,800). |
| **B. Your own Claude API key** | Legacy or Enterprise plan, need for beta features (e.g. server-side refusal fallbacks), larger context, or separate billing | 1. Sign in to the **Claude Console** (platform.claude.com) → API keys → create a key named e.g. `fanm-netlify-prod`. 2. Set a monthly **spend limit** in the Console. 3. In Netlify: Site configuration → Environment variables → Add `ANTHROPIC_API_KEY`, scope **Functions**, tick **Contains secret values**. 4. Redeploy. Setting this key turns AI Gateway off for Anthropic. |

Recommendation: start with **A** if the plan allows it. It needs zero key handling. Move to **B** if you hit its limits.

## 2. GitHub fine-grained personal access token (required for Approve → commit)

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
2. Name: `fanm-agent-console`. Expiration: **90 days**, with a calendar reminder to rotate.
3. Resource owner: `annamkbyrne`. Repository access: **Only select repositories** → `tfcappv2`.
4. Repository permissions: **Contents → Read and write**. Leave everything else at *No access*, especially Workflows, Administration and Secrets. If you later use the pull-request flow (doc 04 §6), also add **Pull requests → Read and write**.
5. Copy the token once, and add it to Netlify as `GITHUB_TOKEN` (Functions scope, secret). Also add the non-secret variables `GITHUB_REPO=annamkbyrne/tfcappv2` and `GITHUB_BRANCH=main`.

## 3. Console password and session secrets

Generate these locally on your own computer, not in a shared chat:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
```

Run it twice: once for `SESSION_SECRET` and once for `INTERNAL_JOB_SECRET`. For the password, choose a long passphrase. The `auth` helper the team builds will include a small script that prints its scrypt hash; store only that as `CONSOLE_PASSWORD_HASH`.

## 4. Variable checklist (Netlify UI, scope Functions, secret ✔)

| Variable | Secret? | Required |
|---|---|---|
| `ANTHROPIC_API_KEY` | ✔ | Only for option B |
| `GITHUB_TOKEN` | ✔ | Yes |
| `GITHUB_REPO` | – | Yes |
| `GITHUB_BRANCH` | – | Yes (use a different value for Deploy Previews) |
| `CONSOLE_PASSWORD_HASH` | ✔ | Yes |
| `SESSION_SECRET` | ✔ | Yes |
| `INTERNAL_JOB_SECRET` | ✔ | Yes |
| `AGENT_DAILY_BUDGET_USD` | – | Optional |

Netlify facts to remember: variables in `netlify.toml` are **not** visible to functions, and changes apply only on the **next deploy**.

## 5. Local development

Use `netlify dev` with `netlify env:import` or a local `.env` file that is **git-ignored** (add `.env*` to `.gitignore` before the first commit of code). Commit only a `.env.example` with empty values. Use a separate sandbox repo token and a low-limit key locally, never the production ones.

## 6. If a secret leaks

Revoke it right away: for the Claude key, Claude Console → API keys; for the GitHub token, GitHub → Fine-grained tokens. Create a new one, update Netlify, redeploy, and check GitHub's audit or security log and the Claude Console usage for misuse.
