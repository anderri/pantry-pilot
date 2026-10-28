# Architecture

## Runtime model

Pantry Pilot is a dependency-free Node.js application. `server.js` serves the static PWA and maintains shared JSON state in `data/state.json`. The browser UI in `app.js` loads and updates that state through `/api/state`.

```text
Browser PWA
  ├─ static assets: index.html, app.js, styles.css, manifest.webmanifest
  └─ /api/state ──> server.js ──> data/state.json (local, ignored)

Crazytel SMS provider
  └─ public tunnel ──> port 10000 /api/webhooks/crazytel
                           └─ validates local bearer token
                           └─ matches an in-memory pending 2FA request
```

## Components

| Component | Responsibility |
| --- | --- |
| `app.js` | Renders the PWA, localizes the interface, manages shopping lists, pantry, offers, profiles, and browser-side interactions. |
| `server.js` | Serves static content, persists shared state, receives the constrained Crazytel callback, and holds short-lived pending authentication requests. |
| `seed.json` | Default demonstrative data used only if no local runtime state is present. |
| `data/` | Runtime-only state and callback token. It must never be versioned. |

## Network boundaries

The primary app server uses port `4173` by default and is intended for private access, including Tailscale Serve. The separate listener uses port `10000` and returns `404` for every path except the Crazytel callback. A public tunnel may point only at this constrained listener.

## State and persistence

The server writes the complete client state document to `data/state.json` after validating its top-level collections. This is intentionally simple for local use; it is not multi-user transactional storage. The active runtime state is not equivalent to `seed.json`.

## External retailer pages

The PWA links users to Woolworths, Coles, Everyday Rewards, and Flybuys official pages. Retailer credentials are entered only on those pages. Current retailer offer activation relies on authorized browser sessions; no password vault or retailer API client is implemented in this repository.
