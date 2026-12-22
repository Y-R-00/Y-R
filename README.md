<div align="center">

<!-- يمكنك استبدال الرابط أدناه برابط شعار المشروع أو صورتك -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=𝐘𝐎𝐔𝐒𝐈𝐕𝐀𝐑–Ω&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=THE%20INTELLIGENT%20AI%20ECOSYSTEM&descAlignY=58&descSize=18" width="100%"/>

<h3>A New Dimension of Artificial Intelligence.</h3>

<p>
  An <b>Android-first AI platform</b> combining intelligent conversations, AI providers, autonomous agents, tools, knowledge retrieval, and extensible integrations.
</p>

<!-- شارات المشروع الرئيسية (Project Status & Stack Badges) -->
<p align="center">
  <a href="https://github.com/Y-S-94/Yousivar-Ui"><img src="https://img.shields.io/badge/Platform-Android--First-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/></a>
  <a href="https://kotlinlang.org/"><img src="https://img.shields.io/badge/Kotlin-Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-Fastify-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/repo-size/Y-S-94/Yousivar-Ui?style=flat-square&color=007ec6" alt="Repo Size"/>
  <img src="https://img.shields.io/github/last-commit/Y-S-94/Yousivar-Ui?style=flat-square&color=2c5364" alt="Last Commit"/>
  <img src="https://img.shields.io/github/issues/Y-S-94/Yousivar-Ui?style=flat-square&color=orange" alt="Issues"/>
  <img src="https://img.shields.io/badge/Security-AES--GCM-success?style=flat-square&logo=lock&logoColor=white" alt="Security"/>
  <img src="https://img.shields.io/badge/API-OpenAPI%203.0-85EA2D?style=flat-square&logo=openapiinitiative&logoColor=black" alt="OpenAPI"/>
</p>

<p align="center">
  <b>Designed &amp; Engineered by <a href="https://github.com/Y-S-94">Yousef Z. A. Shaheen</a></b>
</p>

<p align="center">
  <a href="#01-introduction">Introduction</a> •
  <a href="#03-core-features">Features</a> •
  <a href="#04-platform-architecture">Architecture</a> •
  <a href="#08-installation--setup">Setup</a> •
  <a href="#09-development-roadmap">Roadmap</a> •
  <a href="#15-connect-with-the-developer">Contact</a>
</p>

</div>

---

## 01. Introduction

**𝐘𝐎𝐔𝐒𝐈𝐕𝐀𝐑–Ω** is an evolving AI ecosystem designed to bring conversational artificial intelligence, intelligent automation, developer tools, and extensible AI capabilities into one unified platform.

The project follows an **Android-first architecture** supported by a dedicated backend infrastructure. Rather than being limited to a conventional AI chat interface, YOUSIVAR is being engineered as a modular platform that can integrate multiple AI providers, execute controlled tools, manage conversations, retrieve knowledge, and support specialized AI agents.

### Core Architectural Pillars:
- 🧩 **Modular & Extensible Components** — Clean separation of concerns across clients, APIs, and services.
- 🔐 **Secure Authentication & User-Owned Data** — Strict isolation and encrypted session handling.
- 💾 **Persistent Conversations** — Full message history backed by relational storage.
- 🔌 **Provider-Independent AI Architecture** — Seamless switching and registry for multiple AI models.
- 🛡️ **Controlled Tool Execution** — Safe runtime environment with metadata logging.
- ⚡ **Scalable Backend Services** — High-performance Node.js/Fastify infrastructure.
- 🌐 **Future-Ready Integrations** — Built to connect smoothly with external platforms.

---

## 02. Project Vision

Our vision is to build a unified AI environment where users can interact with intelligent systems, manage their workflows, access specialized tools, and extend their capabilities through a single platform.

| Principle | Description |
| :--- | :--- |
| **Intelligence** | Integrating AI models and intelligent agents into daily workflows. |
| **Extensibility** | Adding providers, tools, and integrations modularly. |
| **Security** | Protecting accounts, sessions, credentials, and user data. |
| **Reliability** | Testing critical components and maintaining clear API contracts. |
| **Accessibility** | Building a seamless, Android-first user experience. |
| **Transparency** | Distinguishing implemented functionality from planned capabilities. |

---

## 03. Core Features

### 💬 AI Conversations
- Persistent conversations backed by **PostgreSQL**.
- User-isolated conversation ownership.
- Full CRUD operations (creation, retrieval, editing, deletion) & conversation search.
- Message persistence with **Server-Sent Events (SSE)** streaming support.
- Message editing, deletion, and regeneration APIs.

### 🧠 AI Provider Registry
- Centralized AI provider configuration, metadata, and capability management.
- Encrypted provider credentials using **AES-GCM**.
- Administrative provider management foundation & provider-independent architecture.
- Extensible foundation for additional AI services (*live connectivity depends on adapter implementation and valid credentials*).

### 🛠️ AI Tools Runtime
Controlled tool execution foundation with backend metadata registration and execution logging:
- **Implemented:** `Calculator`, `JSON Processing`, `Date and Time`.
- *Security Note:* Arbitrary shell execution and unrestricted code execution are intentionally excluded from this initial runtime.

### 📚 RAG & Knowledge Base
- PostgreSQL-backed knowledge storage with document chunk metadata.
- Owner-isolated retrieval and **Full-Text Search (FTS)**.
- Knowledge retrieval APIs (*vector embeddings and semantic retrieval remain under development*).

### 🤖 AI Agents
- Bounded agent execution foundation supporting agent definitions, controlled execution, tool access policies, execution boundaries, and extensible agent capabilities.

### 📱 Android Application
Native Android client built with **Kotlin** and **Jetpack Compose**:
- Authentication interface (Login & Registration screens) with encrypted session storage.
- **Retrofit** API client with conversation & tool interfaces.
- **SSE parsing**, cancellation-state foundation, and message management integration.
- Android unit-test foundation (*final build verification depends on dependency resolution and compilation*).

---

## 04. Platform Architecture

```text
                       ┌───────────────────────────────┐
                       │      YOUSIVAR–Ω ECOSYSTEM     │
                       └───────────────┬───────────────┘
                                       │
                 ┌─────────────────────┴─────────────────────┐
                 ▼                                           ▼
     ┌───────────────────────┐                   ┌───────────────────────┐
     │     ANDROID CLIENT    │                   │   BACKEND PLATFORM    │
     ├───────────────────────┤                   ├───────────────────────┤
     │ • Kotlin / Compose    │                   │ • Fastify / TypeScript│
     │ • Retrofit API        │◄── REST / SSE ───►│ • Auth & Authorization│
     │ • SSE Client          │                   │ • Rate Limiting       │
     │ • Encrypted Storage   │                   │ • Request Validation  │
     └───────────────────────┘                   └───────────┬───────────┘
                                                             │
                                                             ▼
                                                 ┌───────────────────────┐
                                                 │     CORE SERVICES     │
                                                 ├───────────────────────┤
                                                 │ • Conversations & Msg │
                                                 │ • Provider Registry   │
                                                 │ • Tools Runtime       │
                                                 └───────────┬───────────┘
                                                             │
                                                             ▼
                                                 ┌───────────────────────┐
                                                 │   DATA LAYER (PGSQL)  │
                                                 ├───────────────────────┤
                                                 │ • Accounts & Sessions │
                                                 │ • Messages & Threads  │
                                                 │ • RAG Knowledge Data  │
                                                 └───────────────────────┘

05. Technology Stack
| Component | Technology | Badge |
|---|---|---|
| Android Client | Kotlin |  |
| UI Framework | Jetpack Compose |  |
| Android Networking | Retrofit |  |
| Backend Runtime | Node.js |  |
| Backend Language | TypeScript |  |
| Backend Framework | Fastify |  |
| Database | PostgreSQL |  |
| API Documentation | OpenAPI |  |
| Authentication | Session-based Auth |  |
| Encryption | AES-GCM |  |
| Streaming | Server-Sent Events (SSE) |  |
| Build & Package | Gradle / npm |  |
| CI/CD & VCS | GitHub Actions / Git |  |
06. Security Architecture
Security is a foundational requirement of YOUSIVAR. The backend enforces:
 * Authentication, session management, and strict user ownership enforcement.
 * Authorization checks, input validation, rate limiting, and request identification.
 * Secure encrypted provider credential storage & database migrations.
 * Security-oriented testing and protection against unauthorized access.
> Security Principles:
>  * Never expose provider API keys through public API responses.
>  * Never store plaintext provider credentials when encrypted storage is required.
>  * Never allow one user to access another user's conversations.
>  * Never execute arbitrary commands through the ordinary API process.
>  * Keep production security configuration explicit, validate every input, and apply least-privilege access policies.
> 
07. Project Structure
<details>
<summary><b>📂 Click to expand repository directory tree</b></summary>
Yousivar-Ui/
├── .github/
│   └── workflows/               # CI/CD GitHub Actions pipelines
├── app/                         # Native Android Application (Kotlin / Compose)
├── backend/                     # Fastify / TypeScript Backend Service
│   ├── src/
│   ├── migrations/              # PostgreSQL schema migrations
│   └── openapi/                 # OpenAPI specification files
├── docs/                        # Technical & architectural documentation
│   ├── API_REFERENCE.md
│   ├── SECURITY.md
│   ├── PROJECT_ROADMAP.md
│   ├── IMPLEMENTATION_AUDIT.md
│   └── FINAL_IMPLEMENTATION_REPORT.md
├── gradle/
├── .env.example                 # Environment variables template
├── AGENTS.md
├── API_SETUP.md
├── BUILD.md
├── PROJECT_STATUS.md
├── README.md
├── TERMUX_BUILD.md
├── build.gradle.kts
├── gradle.properties
├── gradlew
└── settings.gradle.kts

Note: High-level representation. Consult the repository for the complete current structure.
</details>
08. Installation & Setup
Prerequisites
 * Android Studio or a compatible Android Gradle environment
 * JDK compatible with the project's Gradle configuration
 * Node.js & npm
 * PostgreSQL
 * Git
1. Clone Repository
git clone [https://github.com/Y-S-94/Yousivar-Ui.git](https://github.com/Y-S-94/Yousivar-Ui.git)
cd Yousivar-Ui

2. Backend Setup
cd backend
npm ci
cp ../.env.example .env

Configure the required database connection, production environment, session secrets, and encryption keys inside .env.
> ⚠️ Important: Never commit .env or real credentials to GitHub. Review package.json for documented migration and startup scripts.
> 
3. Android Build
From the repository root:
./gradlew --no-daemon test assembleDebug

APK Output: app/build/outputs/apk/debug/app-debug.apk
For Termux-specific requirements and troubleshooting, refer to TERMUX_BUILD.md.
09. Development Roadmap
YOUSIVAR is developed incrementally, with implementation and verification tracked separately.
| Subsystem | Current Status |
|---|---|
| Android Native Foundation |  |
| Backend API |  |
| Authentication |  |
| Persistent Conversations |  |
| Conversation Management APIs |  |
| SSE Backend & Android Parser |  |
| Message Edit/Delete/Regenerate APIs |  |
| Android Message Management |  |
| AI Provider Registry |  |
| Encrypted Provider Credentials |  |
| Live AI Provider Connectivity |  |
| Calculator / JSON / Date Tools |  |
| RAG Full-Text Retrieval |  |
| Vector Embeddings |  |
| AI Agents |  |
| External Integrations |  |
| Terminal Sandbox |  |
| Admin Management |  |
| Full Android Build Verification |  |
| Remote CI Verification |  |
Upcoming Engineering Priorities
 * [ ] Complete Android SSE consumption and streaming UI.
 * [ ] Finish Android conversation editing and management controls.
 * [ ] Verify live AI provider connections.
 * [ ] Complete vector embedding and semantic retrieval.
 * [ ] Implement isolated sandbox workers.
 * [ ] Expand AI agent orchestration and execution policies.
 * [ ] Complete external integration adapters.
 * [ ] Expand administrative controls and monitoring.
 * [ ] Verify Android builds on a supported environment.
 * [ ] Complete remote GitHub Actions verification.
10. Testing & Quality Assurance
Reported verification checks for the latest backend milestone:
 * ✅ 29 backend tests passed.
 * ✅ PostgreSQL migrations applied successfully (including repeat-application checks).
 * ✅ npm dependency audit reported zero vulnerabilities.
 * ✅ OpenAPI lint passed.
 * ⏳ Android compilation pending verification (Google Maven/DNS resolution unavailable in latest milestone).
 * ⏳ Remote GitHub Actions subject to repository approval policy.
Verification results must always be interpreted against the exact commit and CI run being inspected.
11. API Documentation
The backend API contract is documented using OpenAPI:
 * API Reference
 * OpenAPI Specification
 * Security Documentation
 * Project Roadmap
12. Configuration & Environment
Configuration is managed via environment variables covering:
Application Environment • Database Connection • Authentication Secrets • Session Configuration • Provider Encryption Key • CORS Policy • Rate Limiting • External Provider Credentials
Refer to .env.example and backend documentation for exact variable names. Never publish production secrets in documentation, screenshots, commits, or issues.
13. GitHub & CI/CD
 * Repository: github.com/Y-S-94/Yousivar-Ui
 * Workflows: .github/workflows/
 * Check execution and approval status directly via the repository's Actions tab.
14. Developer Profile
<div align="center">
Yousef Z. A. Shaheen
Founder · Developer · Software Engineer
📍 Amman, Jordan 🇯🇴 — Haifa, Palestine 🇵🇸
Building technology, engineering ideas, and creating intelligent digital experiences.
</div>
15. Connect With the Developer
<div align="center">
Social Media
<a href="https://github.com/Y-S-94" target="_blank"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
<a href="https://t.me/YOUR_USERNAME" target="_blank"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
<a href="https://instagram.com/YOUR_USERNAME" target="_blank"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
<a href="https://linkedin.com/in/YOUR_USERNAME" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://x.com/YOUR_USERNAME" target="_blank"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
<a href="https://facebook.com/YOUR_USERNAME" target="_blank"><img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook"/></a>
<a href="https://youtube.com/@YOUR_USERNAME" target="_blank"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/></a>
<a href="https://discord.com/users/YOUR_ID" target="_blank"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/></a>
</div>
16. Official Contact Emails
| Purpose | Email Address | Direct Link |
|---|---|---|
| YOUSIVAR Project | yousivar.00@gmail.com |  |
| Developer / Group | shaheen.group000@gmail.com |  |
| Alternative Contact | shaheen.group000@yahoo.com |  |
17. Contributing
Contributions, technical discussions, bug reports, and architectural suggestions are welcome!
Before submitting a contribution:
 * Review the current project architecture.
 * Check existing issues and open pull requests.
 * Keep changes modular and maintainable.
 * Add or update tests where appropriate.
 * Update relevant technical documentation.
 * Never include API keys, credentials, or personal secrets.
 * Submit a clear pull request describing the implementation and verification.
18. License
The licensing terms are defined by the repository's LICENSE file.
If no license file is present, all rights remain reserved by the copyright holder. Do not assume that the project is open source under a permissive license without an explicit license grant.
<div align="center">
𝐘𝐎𝐔𝐒𝐈𝐕𝐀𝐑–Ω
THINK BEYOND. BUILD INTELLIGENCE.
One Platform. Multiple Intelligence Systems. Unlimited Possibilities.
Designed & Engineered by Yousef Z. A. Shaheen
GitHub · Telegram · Instagram
<sub>© 2026 YOUSIVAR–Ω. All rights reserved, subject to the repository license.</sub>
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%"/>
</div>

