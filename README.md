# takeable

Open-source issues you can actually take.

"Good first issue" labels are unreliable: many are stale, already claimed in the comments, or need deep knowledge of the codebase. takeable reads open issues from healthy public repos every day, judges each one, and shows you the ones that are clearly scoped, unclaimed, have no open pull request, and have an active maintainer, filtered to your languages and level.

**Status:** pre-v1, under active development.

## How it works

- A daily Cloudflare Worker finds labelled beginner-friendly issues across public GitHub repos with recent activity.
- Each issue is judged once by [TypeSafe's Jev](https://typesafe.ai) (scoped? needs wide context? already claimed? difficulty, kind of work) and the takeable decision is made in plain code, so every result shows *why* it is takeable.
- takeable only reads from GitHub. It never comments on or claims issues for you.

## Stack

React Router v7 on Cloudflare Workers, D1, a scheduled Worker, Vitest, oxlint.

## License

[MIT](LICENSE)
