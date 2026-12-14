# Graias Fintech - Simulated Digital Bank for Fintech QA

**Language:** **English** · [Português (BR)](./README.pt-BR.md)

[![API Suite (Newman)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml)
[![E2E Suite (Playwright)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml)
[![Performance Suite (K6)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml)

> Educational QA environment. All accounts, credentials, balances, and transactions are 100% fictional.

A full-stack simulated digital bank built with **Next.js 14 (App Router)**, **React 18**, **TypeScript (strict)**, **Tailwind CSS**, and **13 REST Route Handlers** for manual, exploratory, API contract, browser E2E, and load/concurrency QA engineering practice.

**Live Environment (Vercel):** [`https://graias-fintech.vercel.app`](https://graias-fintech.vercel.app)

---

## Portfolio Ecosystem (`Graias Lab ↔ Graias Fintech`)

1. **Phase 1 - [`graias-lab`](https://github.com/pbruzaca-qa/graias-lab):** Multi-agent QA CLI orchestrator, deterministic JS Test Oracles, Shift-Left defect injection, and Looker Studio telemetry.
2. **Phase 2 - `graias-fintech` (This Repository):** Independent full-stack digital bank SUT built for live REST contract, browser E2E, session-isolation, and k6 load testing.

---

## Core SUT & Architecture Highlights

- **Isolated Anonymous Sessions (`graias_session`):** Zero login friction. Each visitor gets an isolated sandbox via an `HttpOnly`, `SameSite=Lax` cookie signed with **HMAC-SHA256** (Web Crypto API shared between Edge `src/middleware.ts` and Node.js `/api/*`).
- **Fail-Closed Secret & Dual-Adapter Persistence:** `NODE_ENV=production` strictly enforces `GRAIAS_SESSION_SECRET` (`>= 32` chars; `HTTP 500 SESSION_CONFIGURATION_ERROR` if missing). Production/Preview persists to **Upstash Redis** (24h TTL + distributed `SET NX PX` / atomic Lua lock, surfacing structured `HTTP 503` on outage/contention), with automatic **in-memory LRU/TTL** fallback locally and in CI.
- **Banking Modules (`/workspace`) & Integer-Cents Math:**
  - `01 Instant Transfers`: Pix (`$0.00` fee) & Wire (`$2.50` fee), `$5,000` per-tx / `$10,000` daily limits, self-transfer blocking, and `Idempotency-Key` replays.
  - `02 Smart Card Control`: Masked `GET /api/account` vs. on-demand `POST /api/card/credentials`, freeze/unfreeze, invoice limits (`$100`–`$25,000`), purchase simulation, and invoice payment.
  - `03 Live Statement`: Server-side filters (`type`, `status`, `q`), accessible JSON inspector (`Esc`/focus restore), and CSV/JSON exports.
- **Built-in QA Tooling & Platform Polish:** Sticky `QaUtilityBar` (`Reset environment`, `QA // Study Hub` 7 modules with Postman `.json` export & `graias-fintech-study-tracks-v1` checklist, and per-session `Chaos Monkey` for `500`/`504`/`429`, latency, validation bypass, `Stale Balance`, and race conditions), self-hosted `.woff2` fonts (`next/font/local`), pure-SVG Perseus constellation (`GraiasCardVisual`), custom `404`, `sitemap.xml`, `robots.txt`, and Edge `opengraph-image`.

*Full seed credentials, REST routes, and operational walkthroughs: [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md).*

---

## Automated Quality Gates & Production Baseline

All pull requests to `main` require up-to-date branches and **4 mandatory status checks** (`Vercel`, `api-tests`, `e2e-tests`, `k6-tests`) with Markdown summaries (`$GITHUB_STEP_SUMMARY`) and retained artifacts:

| Suite | Tooling | Coverage | Workflow & Artifact |
| --- | --- | --- | --- |
| **API Contract & Chaos** | Newman (`newman@6`) | All 13 REST endpoints (`46` requests / `67` assertions), idempotency, PAN/CVV boundary, Chaos (`500`/`504`/`429`), `BUG-GRA-002` | [`.github/workflows/api_tests.yml`](./.github/workflows/api_tests.yml) (`newman-api-reports`) |
| **Browser E2E & Isolation** | Playwright (Chromium) | **8 specs / 23 tests** (`workers: 1`): core flows, `Esc`/focus, `BUG-GRA-002`/`003`, visitor isolation & same-session concurrency (`GRA-025`) | [`.github/workflows/e2e_tests.yml`](./.github/workflows/e2e_tests.yml) (`playwright-e2e-reports`) |
| **Performance & Load** | Grafana k6 | `smoke.js` (`2` VUs) & `load.js` (`read_heavy_baseline`, `pix_write_concurrency`, `20`-VU `post_write_burst`), `0%` error SLA | [`.github/workflows/k6_tests.yml`](./.github/workflows/k6_tests.yml) (`k6-performance-reports`) |

**Verified Vercel Production Baseline (`/` — `v1.1.2`, Lighthouse `13.5.0`):**
- **Desktop:** `19` requests · `323 KiB` transferred · FCP `0.4 s` · LCP `0.5 s` · CLS `0.002` · Lighthouse **Performance `88`**, **Accessibility `100`**, **Best Practices `100`**.
- **Mobile:** `20` requests · `327 KiB` transferred · FCP `1.8 s` · LCP `2.5 s` · CLS `0` · Lighthouse **Performance `69`**, **Accessibility `100`**, **Best Practices `100`**.

---

## Quick Start & Local Verification

> On Windows PowerShell, use `npm.cmd` and `npx.cmd`.

```bash
npm install
npm run typecheck
npm run build
npm run dev # Local dev mode (zero-config in-memory fallback)
```

For production-mode testing (`npm run start`, Newman, or k6), set `GRAIAS_SESSION_SECRET` (`>= 32` chars) in `.env.local` or your shell (`UPSTASH_REDIS_REST_*` optional locally):

```bash
npm run test:e2e # Playwright (23 tests)
npx --yes newman@6 run tests/postman/graias-api.postman_collection.json -e tests/postman/graias-local.postman_environment.json
npm run test:k6:smoke # k6 2-VU smoke (requires k6 + start)
npm run test:k6 # k6 full load suite
```

---

## Documentation & QA Artifacts Index

- [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md) - Seed baseline, 13 REST endpoints, curated test drills, and suite commands (EN)
- [`docs/TEST_CATALOG.md`](./docs/TEST_CATALOG.md) - Traceable test matrix (`GRA-001`–`GRA-025`) covering banking, Chaos, isolation, and concurrency (EN)
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) - Defect triage log separating real fixes (`BUG-GRA-001`–`BUG-GRA-003`) from Chaos injections (EN)
- [`docs/STUDY_LOG.md`](./docs/STUDY_LOG.md) - Incremental engineering journal & architectural trade-offs (EN)
- [`docs/STUDY_LOG.md#trivia--ecosystem-lore`](./docs/STUDY_LOG.md#trivia--ecosystem-lore) - Mythology, design origins, and ecosystem lore (EN)
- [`LICENSE`](./LICENSE) - All Rights Reserved (Portfolio Showcase & Technical Evaluation Only)
