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
| 00 | [Visão geral](00-overview) | Problema, objetivos, escopo, fluxo principal, arquitetura |
| 01 | [Requisitos](01-requirements) | Requisitos funcionais (RF) e não funcionais (RNF) |
| 02 | [Banco de dados](02-database) | Schema PostgreSQL, Drizzle, índices, migrations, keyset pagination |
| 03 | [Backend](03-backend) | Arquitetura Fastify, módulos, endpoints, padrões de resposta |
| 04 | [Pipeline assíncrono](04-async-pipeline) | RabbitMQ, worker, Strategy, Chain of Responsibility, Unit of Work |
| 05 | [Cache](05-cache) | Redis, chaves, TTLs, invalidação, degradação graceful |
| 06 | [Frontend](06-frontend) | React, TanStack Query, estrutura de pastas, polling |
| 07 | [Testes](07-testing) | Jest, testes unitários, integração, fixtures |
| 08 | [Observabilidade](08-observability) | Prometheus, Grafana, Pino, métricas, dashboards, alertas |
| 09 | [Infraestrutura](09-infra) | Docker, Docker Compose, GitHub Actions CI/CD, Terraform |
| 10 | [Segurança](10-security) | Autenticação, autorização, IDOR, XSS, CORS, rate limiting |
| 11 | [Acessibilidade](11-accessibility) | WCAG 2.1 AA, semântica, teclado, formulários, testes a11y |
| 12 | [Performance](12-performance) | SLOs, índices, pool, bundle splitting, virtualização, k6 |
| 13 | [Tratamento de erros](13-error-handling) | Taxonomia, circuit breaker, retry, graceful shutdown |
| 14 | [Internacionalização](14-i18n) | pt-BR, moeda BRL, datas, fusos, encoding bancário |
| 15 | [Convenções de código](15-code-conventions) | TypeScript strict, naming, commits, ESLint, code review |
| 16 | [Privacidade e LGPD](16-privacy-lgpd) | Base legal, direitos do titular, retenção, incidentes |
| 17 | [Design de API](17-api-design) | REST semântico, versionamento, envelopes, idempotência, OpenAPI |

### Setup e operação

Guias práticos para rodar e operar o sistema.

- [Ambiente local](ambiente-local) — pré-requisitos, Docker Compose, primeiro boot
- [Variáveis de ambiente](variaveis-de-ambiente) — referência completa do `.env`

### Referência da API

- [Endpoints](endpoints) — todas as rotas com método, path, parâmetros e exemplos

### Referência do domínio

- [Glossário](Glossario) — termos do domínio financeiro usados no sistema

---

## Decisões arquiteturais (ADRs)

Os ADRs estão versionados **no repositório** em `docs/adrs/`, não na Wiki,
porque precisam ser commitados junto com o código que implementa a decisão.
Os guias de engenharia seguem a mesma lógica, em `docs/guides/`:

- [Princípios de engenharia (Clean Code, SOLID, padrões)](../blob/main/docs/guides/engineering-principles.md)
- [ESLint Boundaries (regras de fronteira forçadas)](../blob/main/docs/guides/eslint-boundaries.md)

| ADR | Decisão |
|---|---|
| [ADR-001](../blob/main/docs/adrs/ADR-001-fastify.md) | Fastify como framework HTTP |
| [ADR-002](../blob/main/docs/adrs/ADR-002-drizzle.md) | Drizzle como ORM |
| [ADR-003](../blob/main/docs/adrs/ADR-003-rabbitmq.md) | RabbitMQ como message broker |
| [ADR-004](../blob/main/docs/adrs/ADR-004-zod.md) | Zod para validação |
| [ADR-005](../blob/main/docs/adrs/ADR-005-jest.md) | Jest + ts-jest para testes |
| [ADR-006](../blob/main/docs/adrs/ADR-006-react.md) | React como biblioteca de UI |
| [ADR-007](../blob/main/docs/adrs/ADR-007-redis-cache.md) | Redis exclusivo para cache |
| [ADR-008](../blob/main/docs/adrs/ADR-008-observabilidade.md) | Prometheus, Loki, Tempo + Grafana para observabilidade |
| [ADR-009](../blob/main/docs/adrs/ADR-009-backend-architecture.md) | Arquitetura modular por domínio |
| [ADR-010](../blob/main/docs/adrs/ADR-010-frontend-architecture.md) | Arquitetura do frontend em camadas |
| [ADR-011](../blob/main/docs/adrs/ADR-011-backend-techniques.md) | Keyset Pagination, Unit of Work, Fail-Fast |
| [ADR-012](../blob/main/docs/adrs/ADR-012-frontend-techniques.md) | TanStack Query, polling, union types de UI |
| [ADR-013](../blob/main/docs/adrs/ADR-013-monorepo.md) | Monorepo com npm workspaces |

---

## Stack resumida

| Camada | Tecnologia |
|---|---|
| Frontend | React 19 + TypeScript + TanStack Query |
| Backend | Fastify + Node.js + TypeScript |
| Banco de dados | PostgreSQL + Drizzle ORM |
| Cache | Redis |
| Mensageria | RabbitMQ (AMQP) |
| Testes | Jest + ts-jest |
| Observabilidade | Prometheus + Grafana + Pino |
| Infra local | Docker Compose |
| Infra cloud | AWS (ECS Fargate, RDS, ElastiCache) |
| IaC | Terraform |
| CI/CD | GitHub Actions |
