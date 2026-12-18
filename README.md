# Graias Fintech — Simulated Digital Bank for Fintech QA

🌐 **Language:** **English** | [Português (Brasil)](./README.pt-BR.md)

[![API Suite (Newman)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml)
[![E2E Suite (Playwright)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml)
[![Performance Suite (K6)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml)

> **Simulation Notice:** All accounts, credentials, balances, and transactions are 100% fictional.

Full-stack simulated digital bank built with **Next.js 14 (App Router)**, **React 18**, **TypeScript (strict)**, **Tailwind CSS**, and **13 REST Route Handlers** for API contract, browser E2E, session-isolation, and k6 load testing.

**Live Production App:** [https://graias-fintech.vercel.app](https://graias-fintech.vercel.app)

---

<details>
<summary>Preview — 30s Trailer</summary>

https://github.com/user-attachments/assets/c3c5e853-738e-4e78-8a20-ac8d471f23a0

</details>

---

## Portfolio Ecosystem (Graias Lab ↔ Graias Fintech)

1. **Phase 1 — [`graias-lab`](https://github.com/pbruzaca-qa/graias-lab):** Multi-agent QA CLI orchestrator, JS Test Oracles, Shift-Left fault injection, and Looker Studio telemetry.
2. **Phase 2 — `graias-fintech` (This Repository):** Independent full-stack digital bank SUT built for live REST contract, browser E2E, and k6 concurrency testing.

---

## Highlights

- **Isolated Sessions (`graias_session`):** Zero-login sandboxes via HMAC-SHA256 `HttpOnly` cookies (Web Crypto API shared across Edge & Node).
- **Fail-Closed Persistence:** `>= 32`-char `GRAIAS_SESSION_SECRET` in production; **Upstash Redis** (`24h` TTL + Lua distributed lock) with local LRU/TTL fallback.
- **Integer-Cents Banking (`/workspace`):** Instant Transfers (Pix `$0.00` / Wire `$2.50`, `Idempotency-Key`), Smart Card Control (masked vs. on-demand PAN/CVV), and filtered Live Statement (CSV/JSON).
- **Built-in QA Tooling:** `QaUtilityBar` reset, 7-module **QA Study Hub** (Postman `.json` export), and per-session **Chaos Monkey** (`500`/`504`/`429`, latency, `Stale Balance`, race conditions).

---

## Automated Quality Gates

| Suite | Tooling | Coverage | Workflow & Artifact |
| --- | --- | --- | --- |
| **API Contract & Chaos** | `Newman` (`newman@6`) | All `13` REST endpoints (`46` requests / `67` assertions), idempotency, PAN/CVV boundary, Chaos, `BUG-GRA-002` | [`.github/workflows/api_tests.yml`](./.github/workflows/api_tests.yml) (`newman-api-reports`) |
| **Browser E2E & Isolation** | `Playwright` (Chromium) | **8 specs / 23 tests** (`1` worker): banking flows, `BUG-GRA-002`/`003`, visitor isolation, same-session concurrency (`GRA-025`) | [`.github/workflows/e2e_tests.yml`](./.github/workflows/e2e_tests.yml) (`playwright-e2e-reports`) |
| **Performance & Load** | `Grafana k6` | `load.js` in CI (`3` scenarios, `20` peak VUs, `0%` error SLA) + local `smoke.js` (`2` VUs) | [`.github/workflows/k6_tests.yml`](./.github/workflows/k6_tests.yml) (`k6-performance-reports`) |

**Verified Production Baseline (`v1.1.2`, Lighthouse `13.5.0`):** Desktop **88** Perf / **100** A11y / **100** Best Practices (`19` reqs · `323 KiB` · LCP `0.5 s`) · Mobile **69** Perf / **100** A11y / **100** BP (`20` reqs · `327 KiB` · LCP `2.5 s`).

---

## Quick Start

```bash
npm install && npm run typecheck && npm run build
npm run dev # Local dev mode (in-memory fallback)
npm run test:e2e # Playwright (23 tests; set GRAIAS_SESSION_SECRET for next start)
npx --yes newman@6 run tests/postman/graias-api.postman_collection.json -e tests/postman/graias-local.postman_environment.json
```

*On Windows PowerShell, use `npm.cmd` / `npx.cmd`. Run `npm run test:k6:smoke` or `npm run test:k6` against a running server; see [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md) for routes and drills.*

---

## Documentation

- [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md) — Seed baseline, 13 REST endpoints, curated test drills, and suite commands
- [`docs/TEST_CATALOG.md`](./docs/TEST_CATALOG.md) — Traceable test matrix (`GRA-001`–`GRA-025`) covering banking, Chaos, isolation, and concurrency
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) — Defect triage log separating real fixes (`BUG-GRA-001`–`BUG-GRA-003`) from Chaos injections
- [`docs/STUDY_LOG.md`](./docs/STUDY_LOG.md) — Incremental engineering journal & architectural trade-offs
- [`docs/STUDY_LOG.md#trivia--ecosystem-lore`](./docs/STUDY_LOG.md#trivia--ecosystem-lore) — Mythology, visual origins, and ecosystem lore
- [`README.pt-BR.md`](./README.pt-BR.md) — Versão em Português (Brasil)
- [`LICENSE`](./LICENSE) — Repository terms (`All Rights Reserved`)
