# 🚀 Automation Idea Intake

[![OpenAI Codex](https://img.shields.io/badge/Built_with-OpenAI_Codex-black?style=for-the-badge&logo=openai)](https://developers.openai.com/codex/cli)
[![UiPath](https://img.shields.io/badge/Platform-UiPath_Coded_Apps-FA4616?style=for-the-badge&logo=uipath)](https://cloud.uipath.com)
[![Entire](https://img.shields.io/badge/Sessions_Tracked-Entire-0066FF?style=for-the-badge)](https://entire.com)
[![React](https://img.shields.io/badge/React_19-Vite-61DAFB?style=for-the-badge&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Status](https://img.shields.io/badge/Deployment-Live_in_Cloud-success?style=for-the-badge)](https://auroradeemedtobeuniversity.uipath.host/auroradeemedtobeuniversity)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-black?style=for-the-badge&logo=vercel)](https://codex-meetup.vercel.app)

> **Live Production App (UiPath Cloud):** [https://auroradeemedtobeuniversity.uipath.host/auroradeemedtobeuniversity](https://auroradeemedtobeuniversity.uipath.host/auroradeemedtobeuniversity)  
> **Live Web App (Vercel):** [https://codex-meetup.vercel.app](https://codex-meetup.vercel.app)  
> *Developed and shipped in under 2 hours during the OpenAI Codex & UiPath Meetup.*

---

## 🌟 Overview

In modern enterprises, employees spend thousands of hours on repetitive, manual tasks (copy-pasting invoices, data migration, ERP reconciliations). However, managers and automation teams struggle to evaluate which ideas deliver the highest Return on Investment (ROI).

**Automation Idea Intake** bridges this gap. It provides a self-service intake portal where team members describe their repetitive manual processes. In the background, a **UiPath AI Flow** analyzes the parameters, calculates precise annual hours and financial savings, projects the payback period, synthesizes an executive pitch, and persists the record into **UiPath Data Fabric**.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    User([👤 Employee / User]) -->|1. Submit Task Details| Frontend[💻 UiPath Coded App / React 19]
    Frontend -->|2. Authenticated API Call| SDK[@uipath/uipath-typescript SDK]
    SDK -->|3. Trigger Process| Flow[⚡ UiPath Maestro Flow / IdeaScorer]
    
    subgraph UiPath Cloud Orchestrator
        Flow -->|4. Math & Business Logic| Scorer[📊 ROI & Priority Engine]
        Flow -->|5. AI Agent Generation| Pitch[🤖 AI Pitch Synthesizer]
        Flow -->|6. Store Record| DF[(🗄️ UiPath Data Fabric\nAutomationIdea Entity)]
    end

    DF -->|7. Live Synced Records| Board[📋 Real-time Ranked Idea Board]
    Pitch -->|8. Formatted Pitch Card| Frontend
```

---

## ✨ Key Capabilities

- **⚡ Instant ROI & Payback Computation:** Computes annualized hours saved, dollar cost savings, and payback period in weeks:
  - $\text{Hours/Year} = \frac{\text{Minutes}}{\text{Run}} \times \frac{\text{Runs}}{\text{Week}} \times 52 \times \text{People}$
  - $\text{Annual Savings} = \text{Hours/Year} \times \text{Hourly Cost}$
- **🎯 Dynamic Priority Classification:** Automatically classifies candidate projects into **High**, **Medium**, or **Low** priority tiers based on payback time and development effort.
- **🤖 Automated Executive Pitches:** Synthesizes ready-to-present justification summaries to get immediate manager approval.
- **🗃️ Enterprise Cloud Persistence:** Records are stored directly in UiPath **Data Fabric** for cross-organization visibility.
- **🔍 Full Session Traceability (Entire Checkpoints):** Every commit links directly to Entire checkpoint transcripts, preserving the agent's prompts and architectural trade-offs.

---

## 📊 Live Test Case Result

During the live deployment session, the system scored the following sample enterprise task:

| Parameter | Value |
| :--- | :--- |
| **Task Name** | *Copy invoice data into the ERP* |
| **Submitted By** | *Demo Team* |
| **Frequency** | 15 mins/run · 40 runs/week · 3 people |
| **Labor Cost** | $35 / hour |
| **Build Effort** | 5 days |

### 📈 AI Evaluation Output:
- **Priority:** `High` 🟢
- **Annual Hours Saved:** `1,560 hours / year`
- **Annual Cost Savings:** `$54,600 / year`
- **Payback Period:** `2 weeks` ⚡
- **Executive Pitch:**
  > *"Automating 'Copy invoice data into the ERP' frees 1,560 hours a year, worth about $54,600 in cost. It pays for itself in 2 weeks. Priority: High."*

---

## 🛠️ Tech Stack & Integrations

- **Agentic Engineering:** [OpenAI Codex CLI](https://developers.openai.com/codex/cli) (`v0.172.0`)
- **Memory & Provenance:** [Entire CLI](https://entire.com) (`v0.13.5`) with Graph & Brain plugins
- **Host & Cloud Backend:** [UiPath Cloud Community](https://cloud.uipath.com)
- **App Platform:** UiPath Coded Apps (`@uipath/codedapp-tool`)
- **Automation Flow:** UiPath Maestro Flow Builder SDK (`@uipath/maestro-builder-sdk`)
- **Database:** UiPath Data Fabric (`AutomationIdea` Entity)
- **Frontend Framework:** React 19, TypeScript, Vite

---

## 🚀 Getting Started Locally

### Prerequisites
- Node.js 20+ (Node 24 LTS recommended)
- Git & GitHub CLI (`gh`)
- OpenAI Codex CLI (`npm install -g @openai/codex`)
- UiPath CLI (`npm install -g @uipath/cli`)

### Installation & Run

```bash
# 1. Clone this repository
git clone https://github.com/JeedimetlaCharan704/codex-uipath-app.git
cd codex-uipath-app

# 2. Install dependencies
npm install

# 3. Check environment health
npm run doctor

# 4. Start local development server
npm run dev
```

Visit `http://localhost:5173` to interact with the local development instance.

### Deployment

```bash
# Deploy Coded App to UiPath Cloud
npm run ship

# Deploy Backend Flow & Data Fabric Entities
npm run flow:ship
```

---

## 🤝 Acknowledgments

Special thanks to:
- **[Yash Sharma](https://www.linkedin.com/in/yash-sharma-4276b61b5/)** (Developer Advocate at UiPath) for organizing the meetup and providing the foundation starter.
- **[Haimantika Mitra](https://www.linkedin.com/in/haimantika-mitra/)** (AI Developer Advocate at Entire) for the hands-on session on agent memory and provenance.
- The **OpenAI** and **UiPath** developer communities for empowering engineers to build next-generation AI workflows.

---

<p align="center">
  <b>Built with ❤️ using OpenAI Codex, Entire, and UiPath</b>
</p>
