# CampaignPilot Decision Log

This document records the key technical and product decisions made while building CampaignPilot and the reasoning behind them.

---

## 1. Google Sheets as the Operational Database

### Decision

Use Google Sheets as the primary operational datastore instead of PostgreSQL.

### Reason

The goal of CampaignPilot is to demonstrate a lightweight GTM engineering workflow.

Google Sheets provides:
- Easy collaboration
- Simple inspection of workflow outputs
- Native integration with n8n
- Minimal setup for portfolio demonstrations

For production-scale systems, a relational database would be more appropriate.

---

## 2. n8n for Workflow Automation

### Decision

Build the orchestration layer in n8n.

### Reason

The project focuses on GTM Engineering, where no-code and low-code automation platforms are widely adopted.

Using n8n allows the workflow to remain visual, modular, and easy to extend without custom backend services.

---

## 3. AI-Based Account Qualification

### Decision

Use an LLM to evaluate target accounts.

### Reason

Instead of relying on fixed scoring rules, the workflow evaluates companies using campaign context and company attributes to generate structured recommendations.

This enables more flexible qualification across different outbound campaigns.

---

## 4. Conditional Processing

### Decision

Skip companies that have already been processed.

### Reason

This reduces unnecessary AI API calls, lowers operating costs, and prevents duplicate analysis.

The workflow checks whether an AI score already exists before invoking the AI Agent.

---

## 5. Structured AI Responses

### Decision

Require the AI model to return structured JSON.

### Reason

Structured responses simplify downstream automation and allow workflow nodes to reliably update Google Sheets without additional parsing.

---

## 6. Manual Export Tabs

### Decision

Include Instantly and HeyReach export sheets without automating them.

### Reason

The purpose of the project is to demonstrate the account qualification stage of a GTM workflow.

The export tabs illustrate how qualified accounts could be handed off to outbound tools while keeping the project's scope focused.

---

## 7. Documentation Strategy

### Decision

Maintain a single README and a concise decision log.

### Reason

The README serves as the primary source of project documentation.

The decision log complements it by explaining key architectural choices without duplicating setup instructions or screenshots.

---

## Future Enhancements

Potential improvements include:
- CRM integrations
- Contact enrichment
- Multi-campaign management
- Automated exports to outbound platforms
- Analytics dashboard
- Error monitoring and notifications