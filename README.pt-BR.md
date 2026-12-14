# Graias Fintech - Banco Digital Simulado para Prática de QA Fintech

**Idioma:** **Português (BR)** · [English](./README.md)

[![API Suite (Newman)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml)
[![E2E Suite (Playwright)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml)
[![Performance Suite (K6)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml)

> Ambiente educacional de QA. Todas as contas, credenciais, saldos e transações são 100% fictícios.

Banco digital simulado *full-stack* construído com **Next.js 14 (App Router)**, **React 18**, **TypeScript (strict)**, **Tailwind CSS** e **13 Route Handlers REST** para prática real de QA manual, exploratório, contratos de API, automação E2E em navegador e testes de carga/concorrência.

**Ambiente em Produção (Vercel):** [`https://graias-fintech.vercel.app`](https://graias-fintech.vercel.app)

---

## Ecossistema de Portfólio (`Graias Lab ↔ Graias Fintech`)

1. **Fase 1 - [`graias-lab`](https://github.com/pbruzaca-qa/graias-lab):** Orquestrador CLI multiagente de QA, Test Oracles determinísticos em JS, injeção Shift-Left e telemetria no Looker Studio.
2. **Fase 2 - `graias-fintech` (Este Repositório):** SUT bancário *full-stack* independente construído para testes reais de API REST, E2E em navegador, isolamento de sessão e carga com k6.

---

## Destaques do SUT e Arquitetura

- **Sessões Anônimas Isoladas (`graias_session`):** Sem fricção de login. Cada visitante opera em um sandbox próprio via cookie `HttpOnly`, `SameSite=Lax` assinado com **HMAC-SHA256** (Web Crypto API compartilhada entre Edge `src/middleware.ts` e rotas Node.js `/api/*`).
- **Segredo Fail-Closed & Persistência Dual-Adapter:** Em `NODE_ENV=production`, `GRAIAS_SESSION_SECRET` (`>= 32` caracteres) é obrigatório (`HTTP 500 SESSION_CONFIGURATION_ERROR` se ausente). Produção/Preview usa **Upstash Redis** (TTL 24h + lock distribuído `SET NX PX` com liberação atômica em Lua, retornando `HTTP 503` em indisponibilidade/contenção), com *fallback* automático em **memória LRU/TTL** localmente e no CI.
- **Módulos Bancários (`/workspace`) em Centavos Inteiros:**
  - `01 Instant Transfers`: Pix (taxa `$0.00`) e Wire (taxa `$2.50`), limites de `$5,000` por envio / `$10,000` diário, bloqueio de autotransferência e replay por `Idempotency-Key`.
  - `02 Smart Card Control`: `GET /api/account` mascarado vs. `POST /api/card/credentials` sob demanda, bloqueio/desbloqueio, limite (`$100`–`$25,000`), compras simuladas e pagamento de fatura.
  - `03 Live Statement`: Filtros no servidor (`type`, `status`, `q`), modal inspetor JSON acessível (`Esc`/foco) e exportação CSV/JSON.
- **Ferramentas de QA & Acabamento:** Barra fixa `QaUtilityBar` (`Reset environment`, `QA // Study Hub` com 7 módulos, download Postman `.json` e checklist `graias-fintech-study-tracks-v1`, além de `Chaos Monkey` por sessão para `500`/`504`/`429`, latência, bypass de validação, `Stale Balance` e *race condition*), fontes `.woff2` locais (`next/font/local`), constelação de Perseu em SVG (`GraiasCardVisual`), `404` customizada, `sitemap.xml`, `robots.txt` e `opengraph-image` em Edge.

*Credenciais seed, lista das 13 rotas e roteiros detalhados em [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md).*

---

## Portões de Qualidade (CI/CD) e Baseline em Produção

Pull Requests na `main` exigem branch atualizada e **4 checks obrigatórios** (`Vercel`, `api-tests`, `e2e-tests`, `k6-tests`), gerando resumos em Markdown (`$GITHUB_STEP_SUMMARY`) e artefatos:

| Suíte | Ferramenta | Cobertura | Workflow & Artefato |
| --- | --- | --- | --- |
| **Contratos de API & Chaos** | Newman (`newman@6`) | Todas as 13 rotas REST (`46` requests / `67` assertions), idempotência, fronteira PAN/CVV, Chaos (`500`/`504`/`429`), `BUG-GRA-002` | [`.github/workflows/api_tests.yml`](./.github/workflows/api_tests.yml) (`newman-api-reports`) |
| **E2E em Navegador & Isolamento** | Playwright (Chromium) | **8 specs / 23 testes** (`workers: 1`): fluxos completos, `Esc`/foco, `BUG-GRA-002`/`003`, isolamento e concorrência (`GRA-025`) | [`.github/workflows/e2e_tests.yml`](./.github/workflows/e2e_tests.yml) (`playwright-e2e-reports`) |
| **Performance & Carga** | Grafana k6 | `smoke.js` (`2` VUs) e `load.js` (`read_heavy_baseline`, `pix_write_concurrency`, burst de `20` VUs), SLA de `0%` de erros | [`.github/workflows/k6_tests.yml`](./.github/workflows/k6_tests.yml) (`k6-performance-reports`) |

**Baseline Verificado na Vercel (`/` — `v1.1.2`, Lighthouse `13.5.0`):**
- **Desktop:** `19` requests · `323 KiB` transferidos · FCP `0.4 s` · LCP `0.5 s` · CLS `0.002` · Lighthouse **Performance `88`**, **Accessibility `100`**, **Best Practices `100`**.
- **Mobile:** `20` requests · `327 KiB` transferidos · FCP `1.8 s` · LCP `2.5 s` · CLS `0` · Lighthouse **Performance `69`**, **Accessibility `100`**, **Best Practices `100`**.

---

## Início Rápido e Verificação Local

> No Windows PowerShell, utilize `npm.cmd` e `npx.cmd`.

```bash
npm install
npm run typecheck
npm run build
npm run dev # Modo dev local (fallback em memória sem configuração externa)
```

Para validar em modo produção (`npm run start`, Newman ou k6), defina `GRAIAS_SESSION_SECRET` (`>= 32` caracteres) em `.env.local` ou no terminal (`UPSTASH_REDIS_REST_*` é opcional localmente):

```bash
npm run test:e2e # Playwright (23 testes)
npx --yes newman@6 run tests/postman/graias-api.postman_collection.json -e tests/postman/graias-local.postman_environment.json
npm run test:k6:smoke # Smoke k6 com 2 VUs (requer k6 + start)
npm run test:k6 # Suíte completa de carga k6
```

---

## Índice de Documentação e Artefatos de QA

> A documentação técnica oficial do repositório é mantida em inglês.

- [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md) - Credenciais seed, 13 endpoints REST, roteiros práticos e comandos das suítes (EN)
- [`docs/TEST_CATALOG.md`](./docs/TEST_CATALOG.md) - Matriz rastreável (`GRA-001`–`GRA-025`) cobrindo banco, Chaos, isolamento e concorrência (EN)
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) - Log de triagem separando correções reais (`BUG-GRA-001`–`BUG-GRA-003`) de injeções do Chaos (EN)
- [`docs/STUDY_LOG.md`](./docs/STUDY_LOG.md) - Diário incremental de engenharia e decisões arquiteturais (EN)
- [`docs/STUDY_LOG.md#trivia--ecosystem-lore`](./docs/STUDY_LOG.md#trivia--ecosystem-lore) - Mitologia, origens visuais e contexto do ecossistema (EN)
- [`LICENSE`](./LICENSE) - Todos os Direitos Reservados (Exposição de Portfólio)
