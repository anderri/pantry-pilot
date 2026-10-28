# Handoff

## Current state

- Dependency-free Node.js/PWA application on branch `main`.
- Shared local state is served through `/api/state`; runtime data is ignored in `data/`.
- A constrained Crazytel callback endpoint exists at `/api/webhooks/crazytel` and uses a local token file.
- The UI supports profiles, linked loyalty accounts, manual offer records, shopping lists, pantry tracking, history CSV import, barcode capture, and retailer offer-page links.
- Retailer pages can be used through authenticated browser sessions; passwords are not stored by the project.

## Verification performed for this handoff

- Initial inspection confirmed `npm start` and `npm test` are the only package scripts.
- No CI workflow, linter, build command, or third-party dependency is configured.
- `node --check app.js` and `node --check server.js` had passed before this documentation handoff.

## Pending work

- Create persistent, isolated browser-session management for each family/store account without storing passwords.
- Convert browser-observed retailer offers into a structured local offer import flow.
- Add test coverage; `npm test` currently uses Node's test runner but no repository tests are present.
- Implement a production-grade scheduler/audit log for daily offer monitoring if the product needs to run independently of the agent scheduler.
- Implement cart connectors only with clear retailer policy review and explicit checkout safeguards.

## Risks and operational notes

- The app currently has no authentication or concurrency control for `/api/state`; keep it on a trusted private network.
- The SMS endpoint relies on a token in its URL because the configured Crazytel route posts URL-encoded data; do not expose that URL in Git, logs, or screenshots.
- Existing README wording about an HMAC environment secret is stale relative to the current token-protected implementation; align it in a dedicated documentation change after confirming the intended operational model.
- Do not modify or commit `data/`, `.env*`, browser profiles, Tailscale configuration, or credentials.

## Prompt for the next agent

Continue Pantry Pilot from the current `main` branch. Read `AGENTS.md` first. Preserve the dependency-free local-first architecture. Inspect `git status`, package scripts, and `docs/handoff.md` before editing. Prioritize one small, verified improvement to persistent per-account retailer session handling or structured offer import. Do not store retailer passwords, OTPs, or payment details; do not automate checkout.
