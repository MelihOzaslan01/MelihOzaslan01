# Hi, I'm Melih 👋

I build intelligent automation systems: RPA, backend engineering, and AI combined to run enterprise operations at scale.

I previously designed and ran a production orchestrator for **80+ RPA bots** on a SQL-backed queue. Today I work on .NET backend services, orchestration and observability for automation, and AI-assisted platforms built around real business processes.

## ⭐ Featured project

### [FlowForge](https://github.com/MelihOzaslan01/flowforge): distributed job orchestration in .NET 9

My redesign of that production orchestrator for distributed scale, built from scratch.

- **Kafka** (KRaft) messaging with a transactional **Outbox** and an **Inbox** for idempotent, at-least-once consumers
- **Choreography Saga** with a reverse compensation chain, retry and DLQ
- **Kubernetes** HPA (2→6 workers) and a pod-kill failover demo
- Structured logs to **Elasticsearch / Kibana**
- **Testcontainers** integration tests against real Kafka and PostgreSQL, CI on GitHub Actions
- Three [architecture decision records](https://github.com/MelihOzaslan01/flowforge/tree/main/docs/adr) on the trade-offs

## 🏢 Production work (private, can be demoed in an interview)

| Project | What it does |
|---|---|
| **RPA Monitoring Dashboard** | Health tracking, analytics and operational reporting for robotic processes |
| **AI Forecasting Platform** | Spare-part demand forecasting from historical operational data |
| **Customer Relations AI** | Complaint analysis and classification with local LLM pipelines |
| **ATS & Recruitment Platform** | Candidate evaluation and recruitment workflow with automation integrations |

## ⚙️ Tech stack

- **Backend & architecture:** C# • .NET 8/9 • ASP.NET Core • Blazor • SignalR • REST • Quartz.NET • EF Core
- **Distributed systems:** Kafka • Outbox/Saga patterns • Docker • Kubernetes
- **Data:** SQL Server • PostgreSQL • Elasticsearch • Power BI
- **Automation & RPA:** UiPath • SAP automation • Outlook/Excel automation • workflow orchestration
- **AI:** Python • local LLMs • OCR/VLM • forecasting
- **Quality & ops:** xUnit • Testcontainers • GitHub Actions • Serilog • Linux

## 🧠 How I work

I care about the parts of automation that usually get skipped: observability, failure recovery, and being honest about guarantees (at-least-once plus idempotency, not "exactly-once" on paper). I write down the trade-offs as ADRs so the next engineer knows *why*, not just *what*.

---

📫 [LinkedIn](https://www.linkedin.com/in/melih-%C3%B6zaslan/) • İstanbul
