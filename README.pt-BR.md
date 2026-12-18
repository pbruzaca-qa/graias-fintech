# Graias Fintech — Banco Digital Simulado para Prática de QA Fintech

🌐 **Idioma:** [English](./README.md) | **Português (Brasil)**

[![API Suite (Newman)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/api_tests.yml)
[![E2E Suite (Playwright)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/e2e_tests.yml)
[![Performance Suite (K6)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml/badge.svg)](https://github.com/pbruzaca-qa/graias-fintech/actions/workflows/k6_tests.yml)

> **Aviso de Simulação:** Todas as contas, credenciais, saldos e transações são 100% fictícios.

Banco digital simulado *full-stack* construído com **Next.js 14 (App Router)**, **React 18**, **TypeScript (strict)**, **Tailwind CSS** e **13 Route Handlers REST** para testes de contrato de API, E2E em navegador, isolamento de sessão e carga com k6.

**Aplicação em Produção:** [https://graias-fintech.vercel.app](https://graias-fintech.vercel.app)

---

<details>
  <summary>Prévia — Trailer de 30s (em inglês)</summary>
  
https://github.com/user-attachments/assets/60fb4510-af75-4727-9c87-3b1427cc3891

</details>

---

## Ecossistema de Portfólio (Graias Lab ↔ Graias Fintech)

1. **Fase 1 — [`graias-lab`](https://github.com/pbruzaca-qa/graias-lab):** Orquestrador CLI multiagente de QA, Test Oracles em JS, injeção Shift-Left e telemetria no Looker Studio.
2. **Fase 2 — `graias-fintech` (Este Repositório):** SUT bancário *full-stack* independente para testes reais de API REST, E2E em navegador e concorrência com k6.

---

## Destaques

- **Sessões Isoladas (`graias_session`):** Sandboxes sem login via cookie `HttpOnly` assinado com HMAC-SHA256 (Web Crypto API compartilhada entre Edge e Node).
- **Persistência Fail-Closed:** `GRAIAS_SESSION_SECRET` (`>= 32` chars) em produção; **Upstash Redis** (TTL `24h` + lock distribuído em Lua) com fallback local LRU/TTL.
- **Módulos em Centavos Inteiros (`/workspace`):** Transferências (Pix `$0.00` / Wire `$2.50`, `Idempotency-Key`), Cartão Inteligente (PAN/CVV mascarado vs. sob demanda) e Extrato filtrado (CSV/JSON).
- **Ferramentas de QA Integradas:** Reset em `QaUtilityBar`, **QA Study Hub** (7 módulos + export Postman `.json`) e **Chaos Monkey** por sessão (`500`/`504`/`429`, latência, `Stale Balance`, *race conditions*).

---

## Portões de Qualidade Automatizados

| Suíte | Ferramenta | Cobertura | Workflow & Artefato |
| --- | --- | --- | --- |
| **Contratos de API e Chaos** | `Newman` (`newman@6`) | Todas as `13` rotas REST (`46` requests / `67` assertions), idempotência, fronteira PAN/CVV, Chaos, `BUG-GRA-002` | [`.github/workflows/api_tests.yml`](./.github/workflows/api_tests.yml) (`newman-api-reports`) |
| **E2E em Navegador e Isolamento** | `Playwright` (Chromium) | **8 specs / 23 testes** (`1` worker): fluxos bancários, `BUG-GRA-002`/`003`, isolamento e concorrência (`GRA-025`) | [`.github/workflows/e2e_tests.yml`](./.github/workflows/e2e_tests.yml) (`playwright-e2e-reports`) |
| **Performance e Carga** | `Grafana k6` | `load.js` no CI (`3` cenários, `20` VUs de pico, SLA `0%` erro) + `smoke.js` local (`2` VUs) | [`.github/workflows/k6_tests.yml`](./.github/workflows/k6_tests.yml) (`k6-performance-reports`) |

**Baseline Verificado em Produção (`v1.1.2`, Lighthouse `13.5.0`):** Desktop **88** Perf / **100** A11y / **100** Best Practices (`19` reqs · `323 KiB` · LCP `0.5 s`) · Mobile **69** Perf / **100** A11y / **100** BP (`20` reqs · `327 KiB` · LCP `2.5 s`).

---

## Início Rápido

```bash
npm install && npm run typecheck && npm run build
npm run dev # Modo dev local (fallback em memória)
npm run test:e2e # Playwright (23 testes; defina GRAIAS_SESSION_SECRET para next start)
npx --yes newman@6 run tests/postman/graias-api.postman_collection.json -e tests/postman/graias-local.postman_environment.json
```

*No Windows PowerShell, use `npm.cmd` / `npx.cmd`. Execute `npm run test:k6:smoke` ou `npm run test:k6` com o servidor ativo; consulte [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md) para rotas e roteiros.*

---

## Documentação

> A documentação técnica detalhada do repositório é mantida em inglês.

- [`QA_PLAYBOOK.md`](./QA_PLAYBOOK.md) — Credenciais seed, 13 endpoints REST, roteiros de QA e comandos das suítes (EN)
- [`docs/TEST_CATALOG.md`](./docs/TEST_CATALOG.md) — Matriz rastreável (`GRA-001`–`GRA-025`) cobrindo banco, Chaos, isolamento e concorrência (EN)
- [`docs/bugs/bugs-log.md`](./docs/bugs/bugs-log.md) — Log de triagem separando correções reais (`BUG-GRA-001`–`BUG-GRA-003`) de injeções do Chaos (EN)
- [`docs/STUDY_LOG.md`](./docs/STUDY_LOG.md) — Diário incremental de engenharia e decisões arquiteturais (EN)
- [`docs/STUDY_LOG.md#trivia--ecosystem-lore`](./docs/STUDY_LOG.md#trivia--ecosystem-lore) — Mitologia, origens visuais e continuidade do ecossistema (EN)
- [`README.md`](./README.md) — English version of this documentation
- [`LICENSE`](./LICENSE) — Termos de uso do repositório (`All Rights Reserved`)
