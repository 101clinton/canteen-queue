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