<div align="center">
  <img src="https://github.com/denfry.png" width="120" alt="Данила Юрков" />

# Данила Юрков

**Backend / AI-разработчик**

Python · TypeScript · Node.js · NestJS · FastAPI · React · PostgreSQL · AI/LLM · MCP · RAG

[Портфолио](https://denfry.github.io) · [Все репозитории](https://github.com/denfry?tab=repositories)
</div>

## Обо мне

Разрабатываю backend- и AI-системы: API, базы данных, интеграции, AI-агентов, retrieval/context-инфраструктуру, realtime-сервисы и внутренние инструменты автоматизации.

Использую **Claude Code и Codex** как часть инженерного процесса: от декомпозиции требований и проектирования архитектуры до ревью, тестирования и deployment. Отдельный интерес — **agentic systems, context engineering, MCP, RAG и инструменты для работы AI-агентов с большими кодовыми базами**.

Рассматриваю позиции **Backend / Python / AI Developer уровня Junior+ / Middle-**, а также сильные инженерные стажировки.

## Избранные проекты

### [codebase-index](https://github.com/denfry/codebase-index) — личный open-source проект

Локальный retrieval/context layer для **Claude Code, Codex, OpenCode и MCP-клиентов**. Индексирует репозиторий, извлекает символы и зависимости через Tree-sitter и формирует для AI-агента релевантный контекст с точными ссылками `file:line`.

`Python` · `SQLite / FTS5` · `Tree-sitter` · `MCP` · `Hybrid / Vector Retrieval`

- hybrid и opt-in vector retrieval;
- граф символов, вызовов, импортов и наследования;
- impact analysis и diff-aware impact analysis;
- token-budgeted retrieval и skeletonized context;
- CLI, skills/plugins и MCP server;
- локальная работа без сети по умолчанию.

**Измеренный benchmark:** на одной реальной Java-кодовой базе ~55k LOC — **Recall@3 70% против 40% у `rg` + window**, при примерно **13× меньшем answer-context**. Метрика относится только к опубликованному benchmark и не заявляется как универсальный результат.

### [agent-sync](https://github.com/denfry/agent-sync) — личный open-source проект

Инструмент координации нескольких AI coding-agent сессий в одном репозитории.

`Python` · `SQLite` · `Claude Code Skills / Hooks`

- общая доска задач и зависимости между ними;
- file/resource locks с TTL;
- обмен сообщениями и shared state;
- activity log и архитектурные решения;
- Claude Code hooks, которые помогают предотвращать конфликтующие правки;
- live operator console для контроля параллельной работы агентов.

### [streamforge-go](https://github.com/denfry/streamforge-go) — инженерный проект

Event-driven backend для обработки и аналитики событий с фокусом на конкурентность и надёжность.

`Go` · `Kafka` · `ClickHouse` · `PostgreSQL` · `Redis` · `Docker Compose`

- bounded worker pool и backpressure;
- retries и DLQ;
- PostgreSQL / ClickHouse migrations;
- health checks и Prometheus metrics;
- integration tests через Testcontainers.

### [logscope-python](https://github.com/denfry/logscope-python) — инженерный проект

Сервис ingestion и поиска структурированных логов с durable indexing pipeline.

`Python` · `FastAPI` · `PostgreSQL` · `Elasticsearch` · `Redis` · `Docker` · `GitLab CI`

- PostgreSQL-backed jobs с leases, retries и deterministic document IDs;
- typed full-text, exact-filter и facet search;
- health / readiness endpoints, Prometheus metrics и integration tests.

### [rag-delivery-lab](https://github.com/denfry/rag-delivery-lab) — AI-инженерный проект

Локальный RAG workbench с прозрачным retrieval → answer pipeline и evidence trail для каждой выдачи.

`Python` · `FastAPI` · `React` · `Qdrant` · `FastEmbed` · `Docker Compose`

- детерминированный chunking и document IDs;
- Qdrant retrieval с source filters, score threshold и bounded context;
- extractive mode по умолчанию и опциональный OpenAI-compatible provider;
- citation validation, refusal на недостаточных данных и защита prompt injection;
- golden evals для recall, citations, refusal correctness и prompt-injection regression;
- React evidence workbench, health/readiness, metrics, CI и Compose smoke path.

### [signalbridge-nest-java](https://github.com/denfry/signalbridge-nest-java) — инженерный проект

Local-first pipeline для ordered device signals: UDP/TCP ingress, Kafka transport, Spring processor, PostgreSQL persistence и live dashboard.

`NestJS` · `TypeScript` · `Kafka` · `Java` · `Spring Boot` · `PostgreSQL` · `WebSocket` · `React` · `Docker Compose`

- bounded UDP/TCP ingress с валидацией и framed protocol;
- idempotent event processing по `event_id` и sequence watermark per source;
- late-event classification, DLQ metadata и readiness/metrics;
- React dashboard с REST snapshot, live updates и явными loading/empty/error states;
- Testcontainers integration path, Compose smoke client, CI и secret scan.

### [lk-fd-demo](https://github.com/denfry/lk-fd-demo) — fullstack проект

Система управления OOH-медиа, реализованная по прикладному техническому заданию.

`Next.js 16` · `React` · `TypeScript` · `PostgreSQL` · `Prisma` · `Auth.js` · `Vitest` · `Playwright`

- роли CLIENT / ADMIN и защищённые маршруты;
- REST API, CRUD и серверная бизнес-логика;
- карта, фильтрация, календарные сценарии и расчёты;
- CSV/XLSX import с idempotent upsert и Excel export;
- unit и E2E tests.

## Закрытые и production-проекты

Исходный код части проектов приватный; при необходимости могу рассказать об архитектуре и показать релевантные части на техническом интервью.

### VibeForge — собственный приватный проект

Agentic coding platform: от идеи и требований до архитектуры, backlog, AI-agent orchestration и deployment-инфраструктуры.

`NestJS` · `TypeScript` · `Next.js` · `React` · `Prisma` · `PostgreSQL` · `Redis` · `BullMQ` · `WebSocket` · `Docker`

Моя зона ответственности — архитектура проекта и реализация backend/fullstack частей: AI-agent framework с provider abstraction, API, очереди, realtime, интеграции, deployment и инфраструктурный слой.

### Politernal web platform — production-проект

Веб-платформа с аккаунтами, магазином, административными инструментами, ботами и внешними интеграциями.

`Next.js` · `React` · `TypeScript` · `PostgreSQL` · `Prisma` · `Docker Compose` · `GitHub Actions`

Работа с production-эксплуатацией: миграции БД, CI/CD, health checks, интеграции, исправление сбоев и deployment на Linux/VDS.

## Технологии

**Backend:** Python · TypeScript · Node.js · NestJS · FastAPI · REST · WebSocket · Java · Go  
**Frontend:** React · Next.js · TypeScript · SSR  
**Data:** PostgreSQL · MySQL · SQLite · Prisma · SQLAlchemy · Redis · ClickHouse  
**AI / LLM:** MCP · RAG / Retrieval · AI agents · context engineering · LLM integrations  
**Infrastructure:** Docker · Docker Compose · Linux · Nginx / Caddy · GitHub Actions · CI/CD  
**Testing:** pytest · Vitest · Playwright · integration / E2E testing  
**Other:** Swagger / OpenAPI · JWT / sessions · OAuth · BullMQ · Kafka · S3 / MinIO

## Что могу обсудить на интервью

- архитектуру retrieval и context pipelines для LLM;
- MCP и интеграцию AI-агентов с инструментами;
- backend-архитектуру на Python / TypeScript;
- проектирование REST API и схем данных;
- async / queues / realtime;
- Docker, CI/CD и production deployment;
- подход к AI-assisted разработке: декомпозиция → реализация → review → tests → security checks.
