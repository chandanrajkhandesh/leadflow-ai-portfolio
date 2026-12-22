# Sample Customer Inquiries — LeadFlow AI Demo

Below are five realistic small-business inquiries used to demonstrate the LeadFlow AI Triage Agent. Each one shows a different triage outcome so Fiverr clients can see the full range of classification, urgency scoring, lead extraction, and auto-drafted replies.

---

## Inquiry 1 — E-commerce Store Refund Request (Billing/Refund)

**Source:** Gmail  
**From:** Maya Torres <maya@coastalceramics.example>  
**Subject:** Order #EM-4482 — cracked mug, need refund

> Hi, I ordered a handmade ceramic mug set (Order #EM-4482) two weeks ago and one mug arrived cracked. I'd like a refund or replacement, please. I've attached a photo. Thanks!
>
> Maya Torres  
> Coastal Ceramics

**Expected triage:** Category = Billing/Refund | Urgency = Medium | Action = auto-refund/replacement flow, log to Google Sheets.

---

## Inquiry 2 — High-Budget Website Client (Hot Sales Lead)

**Source:** Website Contact Form  
**From:** Alex Rivera <alex@riverabrand.example>  
**Subject:** Custom e-commerce website — $5k–$8k budget

> Hello, I'm Alex Rivera from Rivera Brand Co. We need a custom e-commerce website built with product galleries, checkout, and email capture. Our budget is around $5,000–$8,000 and we'd like to launch within 6 weeks. Are you available for a discovery call next week? Looking at a Shopify build with custom branding.
>
> Best,  
> Alex Rivera

**Expected triage:** Category = Hot Sales Lead | Urgency = High | Lead data: budget $5k–$8k, timeline 6 weeks, Shopify.

---

## Inquiry 3 — Technical Bug Report (Support Issue)

**Source:** WhatsApp / Support Widget  
**From:** Jordan Lee (PayFlow SaaS user)  
**Subject:** Checkout failing on mobile

> Hey — the PayFlow checkout page crashes on mobile whenever I tap "Pay Now." It works fine on desktop but the mobile button just spins forever. I can't complete a purchase. iPhone 13, iOS 17, Safari. Can you look into this? It's blocking real customers right now.

**Expected triage:** Category = Support Issue | Urgency = High | Action = escalate to dev, notify customer with ETA.

---

## Inquiry 4 — General Pricing Question (Hot Sales Lead / Medium)

**Source:** Gmail  
**From:** Sam Patel <sam.patel@example.org>  
**Subject:** Pricing question

> Hi there, I run a small accounting practice and I'm interested in your automation services. Could you send over your pricing packages and tell me what's included in the monthly retainer? Just exploring options at the moment, no rush.

**Expected triage:** Category = Hot Sales Lead | Urgency = Medium | Action = send pricing deck, add to nurture list.

---

## Inquiry 5 — Spam Message (Spam)

**Source:** Website Contact Form  
**From:** "prize.claims@winner-zone.example"  
**Subject:** YOU WON A $1,000 GIFT CARD!!! CLAIM NOW

> CONGRATULATIONS! You have been selected to claim a $1,000 gift card. Click here now to claim your prize before it expires. Limited time only! Act fast!

**Expected triage:** Category = Spam | Urgency = Low | Action = discard, no reply, log only.

---

## How to Use These

Paste any inquiry above into the LeadFlow AI agent (see `.opencode/agents/leadflow-triage.md`) or into the interactive demo (`index.html`) to see the live classification, urgency badge, extracted lead data, drafted reply, and JSON log entry.