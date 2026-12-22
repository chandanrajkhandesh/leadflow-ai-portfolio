# LeadFlow AI — Freelance Client Inquiry & Support Triage Agent

**Portfolio project for Fiverr freelancing services.** Built to demonstrate how I automate incoming customer inquiries, qualify sales leads, draft instant replies, and log everything neatly — without manual effort.

---

## The Problem

Small-business owners lose sales and waste hours every week manually sorting through customer emails, WhatsApp messages, and contact-form submissions. Refund requests sit next to high-budget sales leads, support bugs get buried under spam, and no one has time to write a thoughtful reply to every inquiry.

## The Solution: LeadFlow AI

LeadFlow AI is a read-only AI agent (built with OpenCode) that triages every incoming message and returns:

1. **Classification** — Hot Sales Lead, Support Issue, Billing/Refund, or Spam
2. **Urgency score** — High / Medium / Low
3. **Extracted lead data** — name, budget/plan, company, issue summary
4. **Ready-to-send reply draft** — polite, brand-safe, copy-paste ready
5. **Clean JSON log entry** — plugs straight into Google Sheets, n8n, or Zapier

## Live Demo

Open [`index.html`](index.html) in your browser. It runs entirely client-side — no backend, no paid API keys, works offline, and deploys cleanly to GitHub.

- Click any of the 5 sample inquiries (e-commerce refund, high-budget website lead, technical bug report, pricing question, spam)
- Or paste your own message to see the agent classify it in real time
- View the urgency badge, extracted lead data, drafted reply, and JSON log

## Sample Data

See [`sample-inquiries.md`](sample-inquiries.md) for the 5 realistic small-business inquiries used in the demo, each mapped to its expected triage outcome.

## Agent Definition

See [`.opencode/agents/leadflow-triage.md`](.opencode/agents/leadflow-triage.md) for the custom OpenCode subagent prompt (read-only, YAML frontmatter, mode: subagent).

## Tools Used

| Tool | Role |
|------|------|
| **OpenCode** | Custom subagent prompt & triage logic |
| **AI Agents / Prompt Engineering** | Classification, urgency scoring, entity extraction, reply drafting |
| **n8n / Zapier** | No-code automation glue (Gmail → agent → Sheets → reply) |
| **Tailwind CSS** | Dark SaaS demo UI |
| **Github** | Static hosting (zero backend) |

## Time Saved

Manual triage: ~10–15 minutes per inquiry (read, categorize, research customer, draft reply, log in sheet).

LeadFlow AI: seconds per inquiry, fully logged, with a ready-to-send draft. Scales to hundreds of messages without adding headcount.

## Suggested n8n / Zapier Workflow

```
Gmail/WhatsApp/Webhook (new message)
    ↓
Run LeadFlow AI triage agent (OpenCode prompt)
    ↓
Branch by Category
├── Hot Sales Lead  → Slack alert + create Deal in CRM + send pricing deck
├── Support Issue   → Create helpdesk ticket + notify dev team
├── Billing/Refund  → Create refund task + notify finance
└── Spam            → Archive + log only (no reply)
    ↓
Append row to Google Sheets (full JSON log)
    ↓
Save reply draft in Gmail for your review / send automatically
```

## 30-Second Video Demo Script (for Fiverr gig)

> "Hi, I'm Khandesh Chandan Raj, I build AI agents that automate client communication. This is LeadFlow AI.
>
> Imagine you're a small business owner. Every morning your inbox is full — refund requests, sales leads, support bugs, and spam. Sorting through it all takes hours.
>
> With LeadFlow AI, every incoming message is instantly classified, scored for urgency, and the key details are extracted — name, budget, issue. A polite, ready-to-send reply is drafted automatically, and everything is logged to Google Sheets via n8n or Zapier.
>
> Here's the demo: I'll paste a customer email. Watch — in one second, the agent tags it a High-urgency Hot Sales Lead, extracts the $5,000–$8,000 budget, and writes a professional reply.
>
> No backend, no API keys. It connects to your Gmail, WhatsApp, and Google Sheets in minutes.
>
> Want this for your business? I can build a custom version tailored to your inbox. Order on Fiverr."

---

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository.
2. Open Settings > Pages and set Source to Deploy from a branch (`main`, `/ (root)`).
3. Build command: none (static site). Publish directory: root (`/`).
4. Your live demo URL (`https://chandanrajkhandesh.github.io/leadflow-ai-portfolio/`) is ready to share on your Fiverr gig.

---

*LeadFlow AI — Fiverr Portfolio Demo. Built with OpenCode.*
