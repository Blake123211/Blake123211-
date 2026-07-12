# Blake Bonanno

Supply Chain graduate (Michigan State University) building production AI
automation and agentic workflows. I like taking messy, manual business
processes and turning them into systems that actually run on their own —
with the guardrails to prove they're safe to trust.

Based in Franklin, TN
[LinkedIn](https://www.linkedin.com/in/blake-bonanno-b390b4232/)

---

## Featured Projects

### Secure AI Shopping Assistant
[github.com/Blake123211/shopping-assistant](https://github.com/Blake123211/shopping-assistant)
A Google ADK 2.0 agent built as a security sandbox — three automated gates
(design-time threat modeling, pre-commit Semgrep secret scanning, and a
runtime hook blocking destructive commands) wrapped around a discount-code
and loyalty-points tool set.
Technologies: Google ADK, Gemini, Semgrep, pre-commit, pytest

### Ambient Expense Approval Agent
[github.com/Blake123211/ambient-expense-agent](https://github.com/Blake123211/ambient-expense-agent)
A graph-based ADK workflow that routes expense reports by dollar threshold,
redacts PII before it reaches any model, and detects/contains prompt
injection attempts by bypassing the LLM entirely and escalating to a human.
Evaluated with a custom LLM-as-judge suite — 5.0/5.0 on both routing
correctness and security containment across all test scenarios.
Technologies: Google ADK, Gemini, LLM-as-judge evals, Pydantic

### Gmail Email Classifier (Real Estate)
[github.com/Blake123211/gmail-email-classifier-real-estate](https://github.com/Blake123211/gmail-email-classifier-real-estate)
Real-time email priority routing system built for a real estate professional
— 80+ regex patterns across 4 priority tiers, running 24/7 to separate
transaction-critical emails (wire instructions, closings, contracts) from
low-priority outreach.
Technologies: n8n, Gmail API

### B2B Lead Generation Pipeline
[github.com/Blake123211/b2b-lead-generation-pipeline](https://github.com/Blake123211/b2b-lead-generation-pipeline)
Automated B2B lead generation and cold outreach pipeline — processes 1,000+
leads via Apollo.io and Apify, then sends personalized emails on autopilot
using Claude AI, cutting manual prospecting time by 80%.
Technologies: n8n, Claude API, Gmail API, Apollo.io, Apify

---

## Skills

**AI & Automation:** Claude API, Claude Code, Google ADK 2.0, Antigravity IDE, n8n, MCP servers, LLM-as-judge evaluation, prompt injection defense, agent security (STRIDE threat modeling, Semgrep)

**Data & Analytics:** Python, SQL, Excel (advanced), Tableau, Power BI, Salesforce, R/RStudio

**Supply Chain & Operations:** Vendor risk analysis, procurement, process improvement, LEAN principles, root cause analysis

---

## Certifications

- Claude Code in Action — Anthropic
- Google 5-Day AI Agents Intensive — Kaggle/Google
- AI Fluency Framework & Foundations — Anthropic
- Claude 101 — Anthropic
