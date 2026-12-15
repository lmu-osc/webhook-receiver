# AGENTS.md: webhook-receiver

Instructions for AI coding agents (and a quick orientation for people) working on the
LMU Open Science Center's webhook receiver. Human documentation: `README.md` and the
"Main Website Deployment" page of the OSC manual.

## What this is, and why to be careful

A small Go service (`main.go`, `handler_webhook.go`, Go 1.26, one dependency) that
receives GitHub push webhooks and keeps a branch of a repository checked out on disk. In
production it deploys the OSC website: every push to the `prod-pages` branch of
`lmu-osc/lmu-osc.github.io` makes it fetch and hard-reset the served copy.

It is meant to run without maintenance. **If the website isn't updating, follow the
troubleshooting steps** in `README.md` and the manual before changing any code: the usual
causes are the webhook delivery, the server or nginx, not this program.

## Configuration

- All settings come from environment variables (`WEBHOOK_SECRET`, `REPO_URL`, `REPO_DIR`,
  `TARGET_REF`, `TARGET_BRANCH`, `SERVE_PORT`), read from `.env` on the server.
- The defaults in the code and README point to `gh-pages`; production overrides them in
  its `.env` to deploy `prod-pages`. Don't change defaults in the belief that production
  uses them.
- Never create, read, print or commit `.env` or any secret. `.dockerignore` keeps secrets
  out of the image; keep it that way.

## Invariants to preserve

- The signature check (`X-Hub-Signature-256`, HMAC-SHA256 with `hmac.Equal`) runs before
  anything else and rejects unsigned or wrongly signed requests.
- Only `push` events for `TARGET_REF` trigger an update.
- Git is called with an argument list (`exec.Command("git", ...)`), never through a shell,
  and never with values taken from the request payload.
- Overlapping events are coalesced: one update at a time, at most one queued.
- The update makes the working tree exactly match the remote branch (fetch, hard reset,
  clean). That is intended: the served directory must never hold local changes.

## Changing the code

- Keep changes small and behavior-preserving unless the change is the point.
- Run `gofmt -l .`, `go vet ./...` and `go build ./...`. There are no tests yet: add a
  `_test.go` for behavior you change (e.g. signature validation, event filtering) and run
  `go test ./...`.
- Build the image with `docker compose build` if you touch `Dockerfile` or
  `docker-compose.yml`.
- **Merging doesn't deploy.** The server runs whatever was last pulled and rebuilt there
  (`git pull && docker compose up -d --build`, see "Updating the service" in `README.md`).
  Say so when a change is merged, and give the maintainer the exact steps, including how to
  roll back (previous commit, rebuild).

## Conventions and rules for AI agents

- Branch names: `<issue-number>-<kebab-title>` when there is an issue; small changes
  without one use `fix/…`, `feature/…`, `docs/…` or `refactor/…`. Significant changes
  start with an issue. Open a pull request for review; never commit directly to `main`.
- Don't push, open, merge or close PRs or issues, or change repository or webhook
  settings, without explicit approval from a maintainer. Show the diff before every commit.
- You have no access to the server. Don't suggest commands that expose secrets (e.g.
  printing `.env` or the container environment).
