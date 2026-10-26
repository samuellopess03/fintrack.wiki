# FinTrack — Wiki

Controle financeiro pessoal com processamento assíncrono de extratos bancários.

Esta Wiki é a documentação de referência do sistema. Para fluxo de trabalho,
templates de issue e guia de contribuição, veja o
[CONTRIBUTING.md](../blob/main/CONTRIBUTING.md) no repositório.

---

## Navegação

### Especificações do sistema (SPECs)

Descrevem **o quê** o sistema faz e **como** cada parte é estruturada.
Leia os SPECs antes de implementar qualquer módulo.

| # | SPEC | O que cobre |
|---|---|---|
| 00 | [Visão geral](specs/00-overview) | Problema, objetivos, escopo, fluxo principal, arquitetura |
| 01 | [Requisitos](specs/01-requirements) | Requisitos funcionais (RF) e não funcionais (RNF) |
| 02 | [Banco de dados](specs/02-database) | Schema PostgreSQL, Drizzle, índices, migrations, keyset pagination |
| 03 | [Backend](specs/03-backend) | Arquitetura Fastify, módulos, endpoints, padrões de resposta |
| 04 | [Pipeline assíncrono](specs/04-async-pipeline) | RabbitMQ, worker, Strategy, Chain of Responsibility, Unit of Work |
| 05 | [Cache](specs/05-cache) | Redis, chaves, TTLs, invalidação, degradação graceful |
| 06 | [Frontend](specs/06-frontend) | React, TanStack Query, estrutura de pastas, polling |
| 07 | [Testes](specs/07-testing) | Jest, testes unitários, integração, fixtures |
| 08 | [Observabilidade](specs/08-observability) | Prometheus, Grafana, Pino, métricas, dashboards, alertas |
| 09 | [Infraestrutura](specs/09-infra) | Docker, Docker Compose, GitHub Actions CI/CD, Terraform |
| 10 | [Segurança](specs/10-security) | Autenticação, autorização, IDOR, XSS, CORS, rate limiting |
| 11 | [Acessibilidade](specs/11-accessibility) | WCAG 2.1 AA, semântica, teclado, formulários, testes a11y |
| 12 | [Performance](specs/12-performance) | SLOs, índices, pool, bundle splitting, virtualização, k6 |
| 13 | [Tratamento de erros](specs/13-error-handling) | Taxonomia, circuit breaker, retry, graceful shutdown |
| 14 | [Internacionalização](specs/14-i18n) | pt-BR, moeda BRL, datas, fusos, encoding bancário |
| 15 | [Convenções de código](specs/15-code-conventions) | TypeScript strict, naming, commits, ESLint, code review |
| 16 | [Privacidade e LGPD](specs/16-privacy-lgpd) | Base legal, direitos do titular, retenção, incidentes |
| 17 | [Design de API](specs/17-api-design) | REST semântico, versionamento, envelopes, idempotência, OpenAPI |

### Setup e operação

Guias práticos para rodar e operar o sistema.

- [Ambiente local](setup/ambiente-local) — pré-requisitos, Docker Compose, primeiro boot
- [Variáveis de ambiente](setup/variaveis-de-ambiente) — referência completa do `.env`
- [Banco de dados](setup/banco-de-dados) — migrations, seeds, Drizzle Studio
- [RabbitMQ](setup/rabbitmq) — topologia, filas, management UI
- [Observabilidade](setup/observabilidade) — Prometheus, Grafana, dashboards

### Referência da API

- [Endpoints](api/endpoints) — todas as rotas com método, path, parâmetros e exemplos
- [Autenticação](api/autenticacao) — fluxo JWT, refresh token, headers
- [Códigos de erro](api/erros) — tabela de códigos e mensagens

### Referência do domínio

- [Glossário](Glossario) — termos do domínio financeiro usados no sistema

---

## Decisões arquiteturais (ADRs)

Os ADRs estão versionados **no repositório** em `docs/adr/`, não na Wiki,
porque precisam ser commitados junto com o código que implementa a decisão.

| ADR | Decisão |
|---|---|
| [ADR-001](../blob/main/docs/adr/ADR-001-fastify.md) | Fastify como framework HTTP |
| [ADR-002](../blob/main/docs/adr/ADR-002-drizzle.md) | Drizzle como ORM |
| [ADR-003](../blob/main/docs/adr/ADR-003-rabbitmq.md) | RabbitMQ como message broker |
| [ADR-004](../blob/main/docs/adr/ADR-004-zod.md) | Zod para validação |
| [ADR-005](../blob/main/docs/adr/ADR-005-jest-swc.md) | Jest + @swc/jest para testes |
| [ADR-006](../blob/main/docs/adr/ADR-006-react.md) | React como biblioteca de UI |
| [ADR-007](../blob/main/docs/adr/ADR-007-redis-cache.md) | Redis exclusivo para cache |
| [ADR-008](../blob/main/docs/adr/ADR-008-prometheus-grafana.md) | Prometheus + Grafana para observabilidade |
| [ADR-009](../blob/main/docs/adr/ADR-009-backend-architecture.md) | Arquitetura modular por domínio |
| [ADR-010](../blob/main/docs/adr/ADR-010-frontend-architecture.md) | Arquitetura do frontend em camadas |
| [ADR-011](../blob/main/docs/adr/ADR-011-backend-techniques.md) | Keyset Pagination, Unit of Work, Fail-Fast |
| [ADR-012](../blob/main/docs/adr/ADR-012-frontend-techniques.md) | TanStack Query, polling, union types de UI |
| [ADR-013](../blob/main/docs/adr/ADR-013-monorepo.md) | Monorepo com npm workspaces |

---

## Stack resumida

| Camada | Tecnologia |
|---|---|
| Frontend | React 18 + TypeScript + TanStack Query |
| Backend | Fastify + Node.js + TypeScript |
| Banco de dados | PostgreSQL + Drizzle ORM |
| Cache | Redis |
| Mensageria | RabbitMQ (AMQP) |
| Testes | Jest + @swc/jest |
| Observabilidade | Prometheus + Grafana + Pino |
| Infra local | Docker Compose |
| Infra cloud | AWS (ECS Fargate, RDS, ElastiCache) |
| IaC | Terraform |
| CI/CD | GitHub Actions |
