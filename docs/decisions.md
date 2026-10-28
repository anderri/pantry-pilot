# Architecture Decisions

## Local-first JSON state

**Decision:** Persist household state in a local JSON file managed by the Node server.

**Why:** The initial product needs an easy-to-run, dependency-free local deployment and must avoid moving household purchase data to a third-party service.

**Consequence:** The state model is simple but not designed for concurrent multi-process writes or advanced querying. A future SQLite migration should preserve the local-first boundary.

## Passwordless application integration

**Decision:** Do not collect or persist Woolworths, Coles, Everyday Rewards, or Flybuys passwords in Pantry Pilot.

**Why:** Credentials belong on retailer-owned login pages. Browser sessions may be used after a user-authenticated login, but the app must not become a credential store.

**Consequence:** Retailer session expiry, MFA, or CAPTCHA requires the user to re-authenticate on the retailer page.

## Isolated public SMS callback

**Decision:** Keep the main application private and expose only the Crazytel callback through a separate listener/tunnel.

**Why:** The callback needs internet reachability; the rest of the household application does not.

**Consequence:** The callback is protected by a local bearer token, accepts only its dedicated path, and does not retain SMS bodies or OTPs.

## Manual checkout by default

**Decision:** Shopping automation can prepare a plan or cart, but payment and checkout remain manual unless separately and explicitly authorized.

**Why:** Checkout is a financial action and prices, substitutions, delivery windows, and payment methods need user review.

**Consequence:** Any future automated checkout needs explicit safeguards, auditability, and action-time user consent.
