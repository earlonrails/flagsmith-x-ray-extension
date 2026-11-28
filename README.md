# Flagsmith X-Ray

**Flagsmith X-Ray** is a zero-config Chrome Extension (Manifest V3) + self-hosted Flagsmith stack + interactive demo storefront built for the Flagsmith Hackathon ("Run Flagsmith yourself and build around it").

It gives developers and QA engineers an **X-Ray view** into browser-side Flagsmith traffic:
- **Traffic inspection**: Hooks `fetch` and `XMLHttpRequest` in the page's `MAIN` world at `document_start` to observe requests to `/api/v1/flags/` and `/api/v1/identities/`.
- **Source labels**: When the environment baseline is available, X-Ray compares it with the identity response. It labels differences `Segment / Identity` and unchanged values `Default`. This comparison cannot identify the specific rule or detect an override that returns the same value as the default. `Local Override` indicates a change applied by the extension.
- **Local overrides**: Toggle flags or edit their config values by rewriting responses in the browser. The extension does not change flag settings on the Flagsmith server.
- **Live refresh**: If the page exposes `window.flagsmith.getFlags()`, applying or resetting overrides calls it to refresh the app's flags.
- **Shareable QA states**: Export and import local overrides as JSON from the extension popup or the **Flagsmith X-Ray** DevTools panel.

---

## Project Structure

```text
flagsmith-x-ray-extension/
├── docker-compose.yml       # Self-hosted Flagsmith + PostgreSQL on http://localhost:8000
├── scripts/seed.mjs         # Idempotent seed script (admin, org, project, flags, beta_users segment, .env.local)
├── demo-app/                # Vite + React + TypeScript storefront using the official `flagsmith` JS SDK
├── extension/               # Manifest V3 Chrome Extension (Vite + React + TypeScript)
└── package.json             # Root convenience scripts
```

---

## Quickstart

### 1. Install dependencies

```bash
npm run setup
```

### 2. Boot self-hosted Flagsmith

```bash
docker compose up -d
```

Flagsmith will be available at `http://localhost:8000`.

### 3. Seed Flagsmith & generate `demo-app/.env.local`

```bash
npm run seed
```

The script waits for `http://localhost:8000/health` and signs in or registers the demo admin (`admin@xray.local` / `XRayDemo123!`). It creates or reuses **X-Ray Demo Org** and **X-Ray Demo App**, seeds the demo configuration, and writes the environment key and API base URL to `demo-app/.env.local` as `VITE_FLAGSMITH_ENV_KEY` and `VITE_FLAGSMITH_API`.

### 4. Start the Demo Web App

```bash
npm run dev:demo
```

Open `http://localhost:5173` in Chrome.

### 5. Build & load the Chrome Extension

```bash
npm run build:extension
```

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode** (top right).
3. Click **Load unpacked** and select `extension/dist`.
4. Open `http://localhost:5173`, then either click the **Flagsmith X-Ray** extension icon or open Chrome DevTools (`F12`) and switch to the **Flagsmith X-Ray** tab.

---

## How Flagsmith Is Used

- **Self-hosted Flagsmith (`docker-compose.yml`).** Docker Compose publishes `flagsmith/flagsmith:latest` on port 8000, backed by `postgres:15-alpine`. The stack is configured for local registration and permissive CORS.
- **Management API (`scripts/seed.mjs`).** The seed script provisions the `Development` environment and five flags for checkout, dark mode, the promo banner, recommendations, and the catalog limit. It seeds a `beta_users` segment for users with the `beta=true` trait. Segment overrides enable Express Checkout and recommendations and replace the promo banner text.
- **Client SDK (`demo-app/`).** The storefront initializes the `flagsmith` JavaScript SDK with the seeded environment key and API URL. It calls `identify()` with Alice's or Bob's traits and `logout()` when switching back to Anonymous. It uses `hasFeature()` for enabled states and `getValue()` for the banner text and catalog limit.
- **Browser extension (`extension/`).** X-Ray reads the observed `X-Environment-Key` header and requests `/api/v1/flags/` from the same API base to get the anonymous baseline for identity comparisons. Local overrides change the enabled state or config value in the response the browser app receives.
