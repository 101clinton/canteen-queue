# Canteen Queue

A token queue for Banyan Court Canteen: students take a token on their phone, sit down, and the page tells them when it
is their turn. This repository starts as the canteen's information page; the queue app arrives in Task 2.

## Run it

Open `public/index.html` in a browser. There is nothing to install: the page is plain HTML and CSS, and the queue settings live in `config/queue.json`.
## How we work

- `main` is protected by a ruleset: changes arrive only through pull requests, force pushes and deletion are blocked, and every conversation must be resolved before merging.
- Branches are named *type/short-name* (`feature/closing-notice`, `fix/tuesday-typo`, `docs/contributing`).
- Every pull request uses the template, is reviewed before merging (self-review while working alone, stated honestly), and is merged with **Create a merge commit**.
- The full agreement is in [CONTRIBUTING.md](CONTRIBUTING.md).
## Merge conflict story
Two branches changed the same line of `config/queue.json`: `lab/faster-counter` set `averageServiceSeconds` to 75 because two counters are open at lunch, and `lab/slower-counter` set it to 120 because the new thali takes longer to serve. I merged the faster-counter pull request (#8) first, and GitHub then told me the slower-counter pull request (#9) had conflicts that must be resolved. I resolved it on my computer by merging `main` into the branch, where Git showed both values between conflict markers and waited for my decision. Both reasons were true, so I resolved the value to 90 seconds, the original average, as a compromise between faster counters and a slower dish. Before pushing, I checked that no conflict markers remained and that the file was still valid JSON. Next time, I will agree shared settings like this in an issue before anyone edits them, so two branches do not change the same line in different ways.

## Releases

Versions follow semantic versioning. The latest release is **v0.1.0** (2026-12-29), the canteen information page with the last-token notice and dark mode. Release notes are on the [Releases page](https://github.com/101clinton/canteen-queue/releases), and the full history is in [CHANGELOG.md](CHANGELOG.md).
## Continuous integration

![CI](https://github.com/101clinton/canteen-queue/actions/workflows/ci.yml/badge.svg)

Every push to main and every pull request runs `.github/workflows/ci.yml` on GitHub Actions:

1. Install Node.js 26 and the exact dependencies (`npm ci`, with npm's downloads cached).
2. Lint with ESLint (`npm run lint`).
3. Run the 30 tests with coverage (`npm run coverage`); the run fails below 80% of lines.
4. Show the coverage table on the run's summary page and keep `lcov.info` for 7 days.

The check **Lint and test** is required by the ruleset on main: a pull request cannot merge until it passes.

### Evidence

| What | Link |
|---|---|
| A failing run: the two TODO functions in `src/queue.mjs` were not written yet, so 12 of 30 tests failed | https://github.com/101clinton/canteen-queue/actions/runs/52514183741 |
| A passing run after writing `formatToken` and `estimateWait` | https://github.com/101clinton/canteen-queue/actions/runs/52545026400 |
| A pull request blocked by the required check | https://github.com/101clinton/canteen-queue/pull/15 |
| The run that restored the cache (`Cache restored from key: node-cache-...`) | https://github.com/101clinton/canteen-queue/actions/runs/52753882336 |

### Numbers

| Measure | Value |
|---|---|
| Install steps before caching (s) | 7 (Install Node.js 5 + npm ci 2) |
| Install steps with the cache restored (s) | 2 (Install Node.js 1 + npm ci 1) |
| Line coverage | 98.4% |
| Branch coverage | 92.7% |

### What I learned

The failing run was useful evidence, not a mistake to hide: it proved the pipeline catches broken code before merge, and making the check required turned that warning into a real gate. Caching saved only a few seconds because this project has few packages, so the honest numbers matter more than a big claim. Coverage is high, but `src/server.mjs` is not counted because no test starts the real server, so 98.4% means 98.4% of the loaded lines. I also learned YAML indentation is structure: two pushes failed instantly until the workflow file was rewritten with correct spacing. Next I would add a deployment step after the tests pass.

