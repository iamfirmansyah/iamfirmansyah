<a href="https://iamfirmansyah.github.io"><img src="assets/header.svg" alt="Imam Firmansyah — Lead Backend Engineer, open to work from January 2027" width="100%"/></a>

<p align="center">
  <a href="https://iamfirmansyah.github.io"><img src="https://img.shields.io/badge/▶_Interactive_portfolio-1f6b3f?style=for-the-badge" alt="Interactive portfolio"/></a>
  <a href="https://iamfirmansyah.github.io/Imam-Firmansyah-CV.pdf"><img src="https://img.shields.io/badge/↓_CV_PDF-141a16?style=for-the-badge" alt="CV PDF"/></a>
  <a href="https://linkedin.com/in/iam-fireman"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:imamfirmansyah724@gmail.com"><img src="https://img.shields.io/badge/Email_me-c5221f?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://wa.me/6281210693437"><img src="https://img.shields.io/badge/WhatsApp_0812--1069--3437-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp +62 812-1069-3437"/></a>
</p>

<img src="assets/stats.svg" alt="7 years, ~450 routes in the API gateway I designed, 6+ partner integrations, 6 developers coordinated" width="100%"/>

### 🩺 I build the backend behind a telemedicine platform

At **[YesDok](https://yesdok.com)** patients see doctors by video and chat, insurers cover it, and medicine gets delivered. I lead the backend: **APIs and architecture**, **insurer & payment integrations**, **production**, and a **team of 6**.

<a href="https://iamfirmansyah.github.io"><img src="assets/architecture.svg" alt="Animated diagram: one consultation travelling through YesDok's V5 architecture" width="100%"/></a>
<p align="center"><sub>☝️ the dot is one consultation going through the system · <a href="https://iamfirmansyah.github.io">click every box on the live version</a></sub></p>

### ✅ Things I've worked on

<table>
<tr>
<td width="50%" valign="top">

**Architecture**
- 🏗️ API Gateway v4 · ~450 routes, ~15 services *(designed & built)*
- 🧱 V5 modular monolith · Bun, Hono, TypeScript *(maintain it now)*
- 🗄️ Database replication

**Integrations**
- 🛡️ Mandiri InHealth · IFG ONE *(HMAC-SHA512, AES-256 + RSA)*
- 💳 DOKU · Midtrans
- 💊 K24 · 🔔 OneSignal · 🎥 VivaMedika

</td>
<td width="50%" valign="top">

**Features**
- 👁️ AI eye scan for cataract detection
- 📹 Video call & chat system
- 🩺 Specialist & GP doctor system
- 📈 Internal monitoring system

**Beyond code**
- 🚨 Led recovery from a ransomware incident
- 👥 Led 3 engineers → coordinate 6 (BE, web, QA)
- 📋 PM/BA work: partners, specs, contracts

</td>
</tr>
</table>

### 🚀 Projects

<table>
<tr>
<td colspan="2"><a href="https://medismu.com"><img src="assets/proj-medismu.svg" alt="MedisMu: Software Architect &amp; Full-Stack Lead. Telemedicine and employee health benefits, Next.js and PostgreSQL" width="100%"/></a></td>
</tr>
<tr>
<td><a href="https://yukpuncak.com"><img src="assets/proj-yukpuncak.svg" alt="YukPuncak — Founder &amp; Product Manager" width="100%"/></a></td>
<td><a href="https://finance-private.vercel.app/dashboard"><img src="assets/proj-wealthwise.svg" alt="WealthWise" width="100%"/></a></td>
</tr>
<tr>
<td><img src="assets/proj-xauusd.svg" alt="XAUUSD trading analytics (private)" width="100%"/></td>
<td><a href="https://github.com/iamfirmansyah?tab=repositories"><img src="assets/proj-java.svg" alt="Spring Boot vs Quarkus" width="100%"/></a></td>
</tr>
</table>

### 🧰 Stack

**In production**<br/>
<img src="https://skillicons.dev/icons?i=php,laravel,ts,react,nextjs,vue,bun,nodejs,nestjs,go,mysql,postgres,mongodb,redis,nginx,docker,linux,git&perline=15" alt="PHP, Laravel, TypeScript, React, Next.js, Vue.js, Bun, Node.js, NestJS, Go, MySQL, PostgreSQL, MongoDB, Redis, Nginx, Docker, Linux, Git"/>

**Learning now**<br/>
<img src="https://skillicons.dev/icons?i=java,spring,kafka,kubernetes,aws,python" alt="Java, Spring, Kafka, Kubernetes, AWS, Python"/>

<details>
<summary><b>🔍 Deep dive: why we moved from V4 to V5</b> (click)</summary>
<br/>

The V4 services looked like microservices, but **68–88% of their tables were shared** in one MySQL: a distributed monolith. V5 puts everything in one modular codebase where each module owns its tables, migrated route by route so apps and partners never changed URLs.

```mermaid
flowchart LR
  subgraph V4["V4 · before"]
    GW["API Gateway v4<br/>~450 routes"] --> S["~15 services"] --> DB[("one shared MySQL<br/>68–88% table overlap")]
  end
  subgraph V5["V5 · now"]
    NX["nginx<br/>same URLs"] --> M["modular monolith<br/>api · realtime · worker"]
    M --> MY[("MySQL")]
    M --> VK[("Valkey")]
  end
  V4 -- "strangler waves W0 → W4" --> V5
```
</details>

<details>
<summary><b>🧭 How I work</b> (click)</summary>
<br/>

- **Decide on paper first:** one ADR per significant decision.
- **Don't break clients:** old endpoints keep working; new behaviour gets a new route.
- **AI with guardrails:** agentic coding with Claude Code, and nothing merges until lint, types and tests are green.
</details>

<p align="center"><sub>Bogor, Indonesia · open to Senior / Lead Backend roles from <b>January 2027</b> · Jakarta hybrid or remote · 📱 +62 812-1069-3437 · <i>"Mulai aja dulu."</i></sub></p>
