# Pantry Pilot — Agent Instructions

## Purpose

Pantry Pilot is a local-first household grocery planner for comparing Woolworths and Coles baskets, loyalty offers, pantry stock, and purchase history. It is designed to keep family data on the host machine and to support a private Tailscale deployment.

## Architecture

- `index.html`, `styles.css`, `app.js`: dependency-free browser PWA UI.
- `server.js`: Node HTTP server for static files, shared application state, and the isolated Crazytel SMS callback.
- `seed.json`: versioned initial state used only when local state does not exist.
- `data/`: runtime state and webhook token; ignored by Git and created with restrictive permissions.
- `docs/`: architecture, decisions, and handoff notes.

The application intentionally has no database package, framework, bundler, linter, or CI workflow.

## Confirmed commands

Prerequisite: Node.js 20 or newer.

| Goal | Command |
| --- | --- |
| Run locally | `npm start` |
| Run the configured test command | `npm test` |
| Use Make target for local run | `make start` |
| Use Make target for tests | `make test` |

There is no configured install, lint, build, format, or CI command. Do not invent one or add dependencies unless the task explicitly requires it.

## Conventions

- Keep the dependency-free, ESM Node architecture unless there is a justified, approved change.
- Prefer small, focused edits. Preserve user changes and local runtime data.
- Use English for code identifiers and HTTP/API names; follow the existing UI localization pattern for user-facing text.
- Keep `seed.json` as safe sample data only. Never place household data there.
- Update `docs/architecture.md`, `docs/decisions.md`, and `docs/handoff.md` when an architectural, operational, or security-relevant change is made.

## Security

- Never commit `.env`, `data/`, browser sessions, passwords, OTPs, payment details, webhook tokens, or Tailscale configuration.
- `data/webhook-token` is the Crazytel callback bearer token and must remain local with restrictive file permissions.
- The public listener on port `10000` must expose only `/api/webhooks/crazytel`; the main app is private.
- The callback accepts URL-encoded Crazytel payloads only when its token query parameter matches the local token. OTPs are transient and must not be logged or persisted.
- Retailer logins occur on retailer-owned pages. Do not add application fields for retailer passwords.
- Never automate checkout, payment, or account changes without clear user authorization at the time of action.

## Definition of done

- Requested behavior is implemented without unrelated refactors.
- Relevant existing verification is run: at minimum `npm test` when code changes.
- Documentation and handoff notes reflect meaningful changes.
- No secrets or runtime data are staged.
- `git diff --check` is clean.
- Report exactly what was verified and any limitations.

## Git rules

- Inspect `git status` before editing; preserve unrelated work.
- Keep commits small, descriptive, and scoped to the requested change.
- Do not use destructive Git commands (`reset --hard`, forced checkout, forced push) without explicit user approval.
- Commit only intended tracked files. Do not add ignored runtime data or credentials.
