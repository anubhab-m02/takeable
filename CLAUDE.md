# takeable

Matchmaker for open-source issues that are actually takeable. Users pick languages and a level; they get a ranked list of 20 issues, each showing why it is takeable. The spec and tickets live in this repo's GitHub Issues; read the spec issue before starting a ticket.

## Hard rules

- **Read-only on GitHub.** Never write, comment, label or claim anything on any repo.
- **Secrets** (GitHub token, TypeSafe key) only in `wrangler secret` and a git-ignored `.dev.vars`. Never in code, logs, tests, commits or chat. Never in browser code.
- **Jev budget.** At most 500 newly judged issues a day and a hard stop at $1.20 a month, enforced in code. When the cap is hit, fall back to non-AI rules; never fail the crawl.
- **Judgments from Jev, decisions in code.** Jev answers single judgments; the takeable rule (scoped, not claimed, no open PR, maintainer replied within 30 days) and ranking live in code, in one module, covered by tests.
- **Store metadata and judgments only.** No copies of issue bodies or comments in D1.
- A failed API call is an error, never a "no".
- No Gemini in v1. No accounts in v1.

## Stack

React Router v7 (framework mode) on Cloudflare Workers, D1, a daily scheduled Worker, Vitest, oxlint with `@cloudflare/oxlint-config`. Deployed to `takeable.<subdomain>.workers.dev`.

## Workflow

One ticket per session. Run reviews in a fresh session.

1. Start a ticket: read the spec issue and the ticket, then `/implement-spec` with `tdd`.
2. Use the Cloudflare skills for Workers, D1, Wrangler and deployment; `typesafe:typesafe-ai` for anything that calls Jev; context7 for library APIs.
3. Prove it in the running app with the project's `verify-takeable` skill once it exists (`/create-verification-skill` makes it after the first ticket runs).
4. Before the PR: `deslop`, then `/code-review`. For large changes, `/thermo-nuclear-code-quality-review` in a fresh session. `/security-review` when secrets, data or the crawler's GitHub access change.
5. Ship: `/commit`, `/pr`, then the user types `/ship`.
6. Human-only steps (accounts, tokens, Cloudflare setup): generate them with `/wizard`, don't ask the user to improvise.
7. Bugs: `/diagnosing-bugs`. Context filling up: `/handoff`. Lessons worth keeping: update this file.
