# telemetry-lite

Tiny, dependency-free, offline-first web telemetry and error-tracking SDK.

## Layout

- `telemetry.js`: SDK. `telemetry.test.js`: tests. `server/ingest.mjs`: reference ingest server (`npm run serve`). `demo/`: example page.

## Verify

Matches CI (`.github/workflows/ci.yml`):

- `npm install --no-audit --no-fund`
- `npm test`

## Rules

- Public repository: no credentials, personal data, private repository references, or absolute local paths.
