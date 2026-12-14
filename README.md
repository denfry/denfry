<div align="center">
  <img src="https://github.com/denfry.png" width="130" alt="Danila Yurkov" />

# Danila Yurkov

### Backend & AI engineer · Moscow

<a href="https://denfry.github.io"><img src="https://img.shields.io/badge/Portfolio-denfry.github.io-0A0A0A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://t.me/denfry"><img src="https://img.shields.io/badge/Telegram-@denfry-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
<img src="https://img.shields.io/badge/Open_to-Backend_/_Python_/_AI_roles-2EA44F?style=for-the-badge" alt="Open to Backend / Python / AI roles" />

</div>

---

<table>
<tr>
<td width="33%" valign="top">

### 🏭 Production
In-house developer at a municipal housing & utilities company **since 2024**. A live dispatch for heating and water sites, a task & document system, Windows and Android apps.

</td>
<td width="33%" valign="top">

### 🦀 Open source
**#2 contributor** to [rustyfiles](https://github.com/gelenmedya/rustyfiles), a Rust file manager with **9.6k ★**.
**43 merged PRs.**

</td>
<td width="33%" valign="top">

### 🤖 AI tooling
Tools for AI coding agents: [codebase-index](https://github.com/denfry/codebase-index), [mcpfabric](https://github.com/denfry/mcpfabric), [agent-sync](https://github.com/denfry/agent-sync). MCP, retrieval, multi-agent work.

</td>
</tr>
</table>

## 💼 Work

### Municipal housing & utilities company · Moscow region · 2024 – now

I build and run the company's internal software alongside my main role, as its only developer. The code is private, and I'm happy to walk through the architecture in an interview.

#### 🌡️ Dispatch for heating and water infrastructure
![status](https://img.shields.io/badge/status-in_production-2EA44F?style=flat-square) ![releases](https://img.shields.io/badge/releases-26-blue?style=flat-square)

- Live readings from heating substations, sewage pumping stations and water intakes, pulled from **two vendor IoT clouds**
- **Read-only by design:** the dispatch watches and never controls
- Alarms, trends, a map, TV wall screens, a **Telegram bot** for alerts and sign-in
- **Windows app** with signed auto-updates; the server runs on plain Node.js with **zero third-party packages**
- Nothing ships until CI is green

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

#### 📋 Task and document workflow system
![status](https://img.shields.io/badge/status-pilot_in_preparation-F0A30A?style=flat-square)

- Org structure, accounts and roles, tasks with attachments
- Document editing in the browser through **Collabora (WOPI)**
- **Windows and Android apps** that update themselves
- Server tests each get a fresh PostgreSQL database and drop it afterwards

![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## 🦀 Open source contributions

### [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)

![stars](https://img.shields.io/github/stars/gelenmedya/rustyfiles?style=flat-square&logo=github&label=stars) ![merged PRs](https://img.shields.io/badge/my_merged_PRs-43-8957E5?style=flat-square&logo=github) ![rank](https://img.shields.io/badge/contributor-%232_by_commits-8957E5?style=flat-square) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)

| Area | What I shipped |
|---|---|
| 💽 **Disk usage** | Duplicates tab that moves extra copies to the Recycle Bin · live folder sizes after delete/paste · WSL sizes without `/proc`, `/sys` and Windows drives |
| 🌐 **SFTP** | Browsing a server's folders in a tab |
| 🧭 **Dock** | Taskbar badges on app icons · live Recycle Bin icon · task-manager add-on instead of Windows' Task Manager |
| 🚀 **Release engineering** | x64 + ARM64 built side by side · release build in parallel with tests · dependency caches from `main` |
| 🧪 **Test reliability** | Fixed flaky tests on busy machines, behind VPNs, on GPUs that round differently, on Windows without a codec |

Also: [**nvidium**](https://github.com/denfry/nvidium), a community fork of MCRcortex/nvidium (GPU terrain rendering for Minecraft via NVIDIA mesh shaders), with 19 of my commits on top.

## 🤖 My projects

| Project | | What it does |
|---|---|---|
| [**codebase-index**](https://github.com/denfry/codebase-index) | ![stars](https://img.shields.io/github/stars/denfry/codebase-index?style=flat-square&label=★) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | Local code map for Claude Code, Codex and MCP clients: SQLite + Tree-sitter, ranked `file:line` context, impact analysis. **70% Recall@3 vs 40% for `rg`, ~13× less context** on a 55k LOC benchmark |
| [**mcpfabric**](https://github.com/denfry/mcpfabric) | ![stars](https://img.shields.io/github/stars/denfry/mcpfabric?style=flat-square&label=★) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) | Fabric/NeoForge mod that lets AI agents play Minecraft over MCP: movement, building, crafting, screenshots, persistent memory · [Modrinth](https://modrinth.com/mod/mcpfabric) |
| [**agent-sync**](https://github.com/denfry/agent-sync) | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | Several AI agents in one repo without conflicts: task board, file locks, messages, hooks that block clashing edits |
| [**claude-skills**](https://github.com/denfry/claude-skills) | ![stars](https://img.shields.io/github/stars/denfry/claude-skills?style=flat-square&label=★) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | Claude Code skills: answers 30–50% shorter at a 100% assertion pass rate, measured with an A/B eval harness |

## ⚙️ Backend projects

Built to show specific techniques end to end. Each has tests, CI and Docker Compose.

| Project | Stack | What it shows |
|---|---|---|
| [**streamforge-go**](https://github.com/denfry/streamforge-go) | ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Kafka](https://img.shields.io/badge/-Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![ClickHouse](https://img.shields.io/badge/-ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black) | Bounded worker pool with backpressure, retries, DLQ, per-partition offset commits |
| [**rag-delivery-lab**](https://github.com/denfry/rag-delivery-lab) | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Qdrant](https://img.shields.io/badge/-Qdrant-DC244C?style=flat-square) | RAG with citation checks, refusal on thin evidence, prompt-injection guards, golden evals |
| [**logscope-python**](https://github.com/denfry/logscope-python) | ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/-Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) | Durable indexing queue with leases and retries, faceted search |
| [**signalbridge-nest-java**](https://github.com/denfry/signalbridge-nest-java) | ![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Spring](https://img.shields.io/badge/-Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Kafka](https://img.shields.io/badge/-Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) | UDP/TCP ingress, idempotent ordered processing, late events, live dashboard |
| [**lk-fd-demo**](https://github.com/denfry/lk-fd-demo) | ![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Prisma](https://img.shields.io/badge/-Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) | Client cabinet from a real spec: roles, map, XLSX import/export, Playwright tests |

<details>
<summary><b>🧰 More projects</b> (desktop apps, Minecraft server tooling)</summary>

<br />

| Project | What it is |
|---|---|
| [pdfsmith](https://github.com/denfry/pdfsmith) | PDF viewer and editor for Windows (Rust, wgpu, egui) |
| [WindowsCleaner](https://github.com/denfry/WindowsCleaner) ![stars](https://img.shields.io/github/stars/denfry/WindowsCleaner?style=flat-square&label=★) | Windows cleanup and tuning with a real dry run and undo (PowerShell) |
| [tracewell](https://github.com/denfry/tracewell) | Windows diagnostics on real PDH/ETW/SMART measurements (C++/WinAPI) |
| [PluginGuard](https://github.com/denfry/PluginGuard) | Static security analysis of Minecraft plugins and mods (Java) |
| [tessera](https://github.com/denfry/tessera) | Folia fork for large survival servers (Java) |
| [AquaGuard](https://github.com/denfry/AquaGuard) | Block logging with rollback for modded servers (Java) |
| [TerraForge](https://github.com/denfry/TerraForge) | Real-Earth terrain for Minecraft Paper (Java) |

</details>

<details>
<summary><b>🔒 Private projects</b></summary>

<br />

**Politernal** · production web platform and server plugins for a Minecraft network: accounts, shop, admin panel, bots, integrations. Schema, migrations, CI/CD, health checks, incidents.

**VibeForge** · agentic coding platform: idea → requirements → architecture → backlog → agent-driven implementation. Agent framework with provider abstraction, queues, realtime.

</details>

## 🛠️ Stack

| | |
|---|---|
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white) |
| **AI / LLM** | ![MCP](https://img.shields.io/badge/MCP-111111?style=for-the-badge&logo=modelcontextprotocol&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white) |
| **Apps** | ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white) |
| **Infra & QA** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) |
