### Hi, I'm Imam 👋

**Lead Backend Engineer** · 7 years · healthtech, insurance & payments · Bogor, Indonesia

I lead the backend at **[YesDok](https://yesdok.com)**, an Indonesian telemedicine platform (video & chat consultations, insurance-covered care, medicine delivery). I design APIs and architecture, own our integrations with insurers and payment gateways, keep production running, and coordinate a team of 6 developers.

> 🟢 **Open to Senior / Lead Backend roles from January 2027** · Jakarta hybrid or remote (incl. international)

[![Portfolio](https://img.shields.io/badge/Interactive_portfolio-1f6b3f?style=flat-square&logo=googlechrome&logoColor=white)](https://iamfirmansyah.github.io)
[![CV](https://img.shields.io/badge/CV_(PDF)-141a16?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://iamfirmansyah.github.io/Imam-Firmansyah-CV.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/iam-fireman)
[![Email](https://img.shields.io/badge/imamfirmansyah724@gmail.com-c5221f?style=flat-square&logo=gmail&logoColor=white)](mailto:imamfirmansyah724@gmail.com)

---

#### 🏗️ What I've worked on at YesDok

- **API Gateway v4** (~450 routes, ~15 services), designed and built by me
- **V5 modular monolith** on Bun + Hono + TypeScript, migrated route by route with ADRs; I maintain it now
- **Integrations:** Mandiri InHealth (FitAja), IFG ONE, DOKU, Midtrans, K24, OneSignal, with HMAC-SHA512 signing and AES-256 + RSA encryption
- **Features:** AI eye scan for cataract detection, video call & chat, payment gateway, database replication, VivaMedika web video, specialist & GP doctor system, internal monitoring
- **Operations & people:** led recovery from a ransomware incident; led 3 engineers, now coordinate 6 across backend, web and QA; cover PM/BA work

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

👉 Click through the full system on my **[interactive portfolio](https://iamfirmansyah.github.io)**.

---

#### 🧰 Stack

| | |
|---|---|
| **In production** | PHP · Laravel · Lumen · TypeScript · Bun · Hono · NestJS · Node.js · Go · MySQL · PostgreSQL · MongoDB · Redis/Valkey · BullMQ · Socket.IO · LiveKit · Nginx · Docker · Sentry |
| **Learning now** | Java 21 · Spring Boot · Quarkus · Kafka · Kubernetes · ArgoCD · AWS |
| **How I work** | ADR per decision · don't break existing clients · agentic coding with Claude Code, with lint, types and tests green before merge |

#### 🚀 Side projects

- **[YukPuncak](https://yukpuncak.com)**: villa booking for the Puncak area, web + iOS/Android (Next.js)
- **[WealthWise](https://finance-private.vercel.app/dashboard)**: personal finance & wealth management PWA (Next.js, MongoDB, Vercel)
- **XAUUSD trading analytics** (private): 24/7 Python engine, Claude API analysis, MetaTrader 5 execution, Telegram alerts
- **Spring Boot vs Quarkus**: the same REST API in two Java frameworks with the same test suite

<sub>"Mulai aja dulu." — just start.</sub>
