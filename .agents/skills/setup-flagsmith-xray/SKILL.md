---
name: setup-flagsmith-xray
description: Set up or troubleshoot the local Flagsmith X-Ray checkout, including npm dependency setup, the Docker Compose stack, demo seeding, the storefront dev server, and the Chrome extension build.
---

# Set up Flagsmith X-Ray

Run commands from the repository root containing `package.json` and `docker-compose.yml`. Check the README Quickstart and npm scripts for changes to the workflow. Run only the stages needed for the request. If the user specifically asks to run `npm run setup`, that stage installs dependencies for `demo-app` and `extension`.

## Preflight

- In WSL, run from the Linux checkout with Linux Node and npm. Check `node -p 'process.platform + " " + process.execPath'`, `command -v npm`, and `npm --version`. Expect `linux`, a Linux npm path, and a Node/npm pair that works without a compatibility warning. From a Windows shell, use `wsl.exe --cd <Linux checkout path> -- <command>` if the project is in the default distro, or select the correct distro with `-d`. A Windows `cmd.exe` UNC-path warning followed by an npm write to `C:\Windows` means the wrong npm was selected.
- For the full demo, check that `docker compose version` and `docker info` succeed. The Compose stack publishes Flagsmith on port 8000. Check for an existing listener or Compose stack if that port is busy.

## Local demo

1. Run `npm run setup`.
2. Run `docker compose up -d` and check `docker compose ps`. The Flagsmith health URL is `http://localhost:8000/health`. The seed script also waits for this health check.
3. Run `npm run seed` against the local demo instance. Check that it exits successfully, reports `Flagsmith seed complete!`, and writes `demo-app/.env.local` with `VITE_FLAGSMITH_ENV_KEY` and `VITE_FLAGSMITH_API`. Seeding can update the sample flags and replace the generated env file. Check for custom settings before overwriting an existing non-generated file. Keep the credentials and key printed by the script out of the handoff.
4. For a running storefront, start `npm run dev:demo` in a persistent terminal or tool session. Use Vite's printed URL, normally `http://localhost:5173`, and verify an HTTP response. Port 8000 is the Flagsmith dashboard. For a WSL browser connectivity issue, check the storefront URL with `curl` inside WSL first. Keep the dev server running if the user asked to use it.
5. If the extension is needed, run `npm run build:extension` and verify `extension/dist/manifest.json`. Give the user the path to `extension/dist` to load unpacked in Chrome.

## If a stage fails

- For startup and health failures, inspect `docker compose ps` and `docker compose logs --tail=80 flagsmith postgres`.
- For seed errors involving a required `feature` filter, null `feature_state_value`, or a duplicate segment link, inspect `scripts/seed.mjs` and check whether the checkout contains the published seed fix. It scopes segment lookup by environment and feature, reuses existing links, and omits the config value for boolean-only overrides. Rerun after resolving the cause. Preserve the Postgres volume and any local code changes.
- Report which stage failed and the relevant error. For stages that succeeded, report the URLs or build path actually verified.
