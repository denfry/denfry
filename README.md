<div align="center">
  <img src="https://github.com/denfry.png" width="120" alt="Danila Yurkov" />

# Danila Yurkov

**Backend & AI engineer · Moscow**

Python · TypeScript · Go · Java · PostgreSQL · Kafka · MCP · RAG

[Portfolio](https://denfry.github.io) · [Telegram](https://t.me/denfry) · [All repositories](https://github.com/denfry?tab=repositories&type=source)
</div>

I'm looking for **Backend / Python / AI developer roles (Junior+ to Middle-)**.

- **#2 contributor to [rustyfiles](https://github.com/gelenmedya/rustyfiles)** (★9.6k), a Rust file manager for Windows and macOS: 43 merged pull requests.
- **Production software for a municipal housing and utilities company.** A live dispatch for heating and water sites, plus a task and document system with Windows and Android apps.
- **Tools for AI coding agents:** [codebase-index](https://github.com/denfry/codebase-index), [mcpfabric](https://github.com/denfry/mcpfabric), [agent-sync](https://github.com/denfry/agent-sync).

## Work

### Internal software · municipal housing & utilities company, Moscow region · 2026 – now

I write and run the company's internal systems on top of my main role, and I'm the only developer on them. The code is private. I can walk through the architecture in an interview.

**Dispatch for heating and water infrastructure.** In production since October 2026, more than 25 releases.
It shows live readings from heating substations, sewage pumping stations and water intakes, pulled from two vendor IoT clouds. Access to the clouds is read-only by design: the dispatch watches and never controls. On top of that it has alarms, trends, a map, TV wall screens, a Telegram bot for alerts, summaries and sign-in, and a Windows app with signed auto-updates. The server runs on plain Node.js with no third-party packages, and nothing ships until CI is green.

`Node.js` · `TypeScript` · `React` · `Electron` · `Telegram Bot API` · `GitHub Actions`

**Task and document workflow system.** The first release is being prepared for a pilot in one or two departments.
It covers the org structure, accounts and roles, tasks with attachments, and document editing in the browser through Collabora over WOPI. The Windows and Android apps update themselves. Server tests each get a fresh PostgreSQL database and drop it afterwards.

`Fastify` · `PostgreSQL` · `React` · `zod` · `Electron` · `Capacitor` · `Docker Compose`

## Open source

### Contributions

**[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)** · Rust · ★9.6k · 43 merged PRs, second by commits after the author

- **Disk usage:** a Duplicates tab that moves extra copies to the Recycle Bin, folder sizes that update after a delete or paste, and WSL sizes that skip `/proc`, `/sys` and the Windows drives.
- **SFTP:** browse a server's folders in a tab.
- **Dock:** taskbar badges on app icons, a live Recycle Bin icon, and an option to open a task-manager add-on instead of Windows' Task Manager.
- **Release engineering:** x64 and ARM64 build side by side from the committed `Cargo.lock`, the release build runs alongside the tests, and CI restores compiled dependencies from `main`'s caches.
- **Test reliability:** fixed tests that failed on busy machines, behind VPNs, on GPUs that round differently, and on Windows without the needed codec.

**[nvidium](https://github.com/denfry/nvidium)**: a community fork of MCRcortex/nvidium (GPU terrain rendering for Minecraft through NVIDIA mesh shaders), with 19 of my commits on top.

### My projects

**[codebase-index](https://github.com/denfry/codebase-index)** · Python · ★15
A local code map for Claude Code, Codex, OpenCode and MCP clients. It indexes a repository into SQLite, pulls symbols and dependencies out with Tree-sitter, and hands the agent ranked `file:line` context in place of a wide grep. It also does impact analysis, diff-aware impact and token-budgeted retrieval, and it needs no network by default.
On one ~55k LOC Java codebase it reached **70% Recall@3 against 40% for `rg` plus a window, with about 13× less context**. That is one published benchmark, not a general claim.

**[mcpfabric](https://github.com/denfry/mcpfabric)** · TypeScript, Java · ★28 · [Modrinth](https://modrinth.com/mod/mcpfabric)
A Fabric/NeoForge mod that lets AI agents control and observe a running Minecraft game over MCP: movement, building, crafting, inventories, screenshots, and memory that persists between sessions.

**[agent-sync](https://github.com/denfry/agent-sync)** · Python
Coordinates several AI coding-agent sessions in one repository: a shared task board, file locks with TTL, messages, decisions, and Claude Code hooks that block conflicting edits. It runs on SQLite with no server.

**[claude-skills](https://github.com/denfry/claude-skills)** · Python · ★11
Claude Code skills that make answers 30–50% shorter, measured with an A/B eval harness at a 100% assertion pass rate.

### Backend projects

I built these to show specific techniques end to end. Each has tests, CI and a Docker Compose setup.

| Project | What it shows |
|---|---|
| [streamforge-go](https://github.com/denfry/streamforge-go) | Go, Kafka, ClickHouse: a bounded worker pool with backpressure, retries and a DLQ, and contiguous per-partition offset commits |
| [rag-delivery-lab](https://github.com/denfry/rag-delivery-lab) | Python, Qdrant, FastAPI: RAG with citation checks, refusal when evidence is thin, prompt-injection guards and golden evals |
| [logscope-python](https://github.com/denfry/logscope-python) | FastAPI, PostgreSQL, Elasticsearch: a durable indexing queue with leases and retries, faceted search |
| [signalbridge-nest-java](https://github.com/denfry/signalbridge-nest-java) | NestJS, Kafka, Spring Boot: UDP/TCP ingress, idempotent ordered processing, late-event handling, a live dashboard |
| [lk-fd-demo](https://github.com/denfry/lk-fd-demo) | Next.js, Prisma, PostgreSQL: a client cabinet built from a real spec, with roles, a map, XLSX import/export and Playwright tests |

### Also

| Project | What it is |
|---|---|
| [pdfsmith](https://github.com/denfry/pdfsmith) | PDF viewer and editor for Windows (Rust, wgpu, egui) |
| [WindowsCleaner](https://github.com/denfry/WindowsCleaner) | Windows cleanup and tuning with a real dry run and undo (PowerShell) · ★17 |
| [tracewell](https://github.com/denfry/tracewell) | Windows diagnostics built on real PDH/ETW/SMART measurements (C++/WinAPI) |
| [PluginGuard](https://github.com/denfry/PluginGuard) | Static security analysis of Minecraft plugins and mods: bytecode, malware signatures, obfuscation (Java) |
| [tessera](https://github.com/denfry/tessera) | A Folia fork for large survival servers (Java) |
| [AquaGuard](https://github.com/denfry/AquaGuard) · [TerraForge](https://github.com/denfry/TerraForge) | Block logging with rollback, and real-Earth terrain for Minecraft servers (Java) |

## Private projects

**Politernal.** The production web platform and server plugins behind a Minecraft network: accounts, a shop, an admin panel, bots and integrations. I handle the schema, migrations, CI/CD, health checks and production incidents.
`Next.js` · `TypeScript` · `PostgreSQL` · `Prisma` · `Java` · `Docker Compose`

**VibeForge.** An agentic coding platform that takes an idea through requirements, architecture and backlog to agent-driven implementation. I designed it and wrote the backend: an agent framework with a provider abstraction, queues, realtime and infrastructure.
`NestJS` · `Next.js` · `PostgreSQL` · `Redis` · `BullMQ` · `WebSocket`

## Stack

**Backend:** Python (FastAPI) · TypeScript (Node.js, NestJS, Fastify) · Go · Java (Spring Boot)  
**Data:** PostgreSQL · SQLite · Redis · ClickHouse · Kafka · Elasticsearch · Qdrant  
**AI / LLM:** MCP · RAG · AI agents · context engineering · evals  
**Apps:** React · Next.js · Electron · Capacitor · Rust (egui)  
**Infra and quality:** Docker · Linux · GitHub Actions · pytest · Vitest · Playwright · Testcontainers
