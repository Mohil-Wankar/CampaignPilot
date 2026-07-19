# 🚀 CampaignPilot – AI-Powered GTM Decision Engine

<p align="center">
  <img src="assets/n8n-workflow.png" alt="CampaignPilot Workflow" width="900"/>
</p>

---

<p align="center">
  <img src="https://img.shields.io/badge/OpenAI-GPT--5-blue" alt="OpenAI" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Google%20Sheets-%2334A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets" />
  <img src="https://img.shields.io/badge/Apollo-Prospecting-purple" alt="Apollo" />
</p>

---

# Overview

CampaignPilot is an AI-powered GTM (Go-To-Market) decision engine that helps sales teams evaluate target accounts before outreach.

The workflow combines campaign criteria with company data, uses an LLM to qualify accounts, generates structured GTM insights, and automatically updates Google Sheets with lead scores, recommendations, and outreach readiness.

The project demonstrates how no-code automation, AI, and structured workflows can reduce manual prospect qualification while keeping the process scalable and cost-efficient.

---

# Problem

Outbound teams often spend hours manually reviewing company lists before starting outreach.

Typical challenges include:

- Manual account qualification
- Inconsistent lead scoring
- Generic prioritization
- Time-consuming spreadsheet work
- Repeated evaluation of the same accounts

CampaignPilot automates this qualification process using AI.

---

# Solution

CampaignPilot processes company records through an automated workflow that:

- Reads campaign configuration
- Imports company data
- Evaluates each account against an ICP
- Assigns AI lead scores
- Generates qualification reasoning
- Classifies outreach readiness
- Updates the database automatically
- Skips companies that have already been processed

---

# Features

✅ AI Account Qualification

Evaluate companies against predefined ICP criteria.

---

✅ AI Lead Scoring

Generate a structured score representing account quality.

---

✅ GTM Decision Engine

Produce actionable recommendations including:

- Qualification
- Strengths
- Risks
- Recommended action

---

✅ Google Sheets Integration

Automatically update enriched company records.

---

✅ Batch Processing

Process multiple companies within a single workflow execution.

---

✅ Cost Optimization

Previously processed companies are automatically skipped to reduce API usage.

---

# Workflow

<p align="center">
<img src="assets/n8n-workflow.png" width="950">
</p>

## Pipeline Overview

```mermaid
    flowchart LR
    A[Apollo / Google Sheets] --> B[Campaign Config]
    B --> C[Raw Import]
    C --> D{AI Score empty?}
    D -- Yes --> E[Prepare GTM Context]
    E --> F[AI Agent]
    F --> G[Add AI Data in Sheets]
    G --> H[Update Status]
    H --> I[Update row in sheet]
    D -- No --> J[Skip processed row]
```

---

# Technology Stack

| Category | Tools |
|-----------|------|
| Automation | n8n |
| AI | OpenAI GPT |
| Database | Google Sheets |
| Prospecting | Apollo |
| Data Format | JSON |
| Workflow | JavaScript |

---

# Google Sheets Database

### Campaign Configuration

Stores campaign goals, ICP, filters, keywords and targeting rules.

<img src="assets/google-sheets-campaign-config.png">

---

### Raw Import

Contains imported company records together with AI-generated enrichment.

<img src="assets/google-sheets-raw-import.png">

---

### Accounts Pipeline

Displays qualified companies ready for outbound workflows.

<img src="assets/google-sheets-accounts-pipeline.png">

---

## Dashboard

The dashboard provides a high-level operational view of campaign performance, qualification metrics, and workflow health.

<p align="center">
  <img src="assets/dashboard.png" width="100%">
</p>

---

# Results

The current implementation successfully demonstrates:

- Processed 50 SaaS companies
- Automated AI qualification
- Automated lead scoring
- Structured GTM recommendations
- Google Sheets synchronization
- Duplicate prevention
- Batch workflow execution
- Cost-optimized processing using conditional execution

---

# Repository Structure

```
CampaignPilot/

├── assets/
├── docs/
├── n8n/
├── prompts/
├── sample-data/
└── README.md
```

---

# Future Improvements

Future versions may include:

- Contact enrichment
- CRM integrations
- Instantly export automation
- HeyReach export automation
- Multi-campaign management
- Dashboard analytics
- Automated email generation
- LinkedIn personalization

---

# Lessons Learned

This project helped me explore practical GTM Engineering concepts including:

- AI workflow orchestration
- Prompt engineering
- Automation design
- Conditional workflow optimization
- Batch processing
- AI-powered lead qualification
- Google Sheets as an operational database
- Workflow documentation

---

# Author

**Mohil Wankar 💎**

Linktree: https://linktr.ee/mohil.wankar

If you found this project interesting, star with repo and feel free to connect or explore my profile.