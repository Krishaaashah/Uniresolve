<div align="center">

<img src="assets/banner.svg" alt="UniResolve: Gen-AI autonomous grievance redressal and outage intelligence" width="100%">

<br>

**A customer complaint is never one thing. It's what they said, what actually happened, and what they need next.**
<br>
**UniResolve puts all three in one place, then notices when five people are describing the same broken thing.**

<br>

`PS5 · Unified Omnichannel Grievance Ingestion & AI Triage`  ·  `iDEA 2.0 · PSBs Hackathon Series 2026`

<img src="assets/rule.svg" alt="" width="100%">

</div>

<br>

## Project video

<div align="center">

<a href="https://github.com/Krishaaashah/Uniresolve/blob/main/assets/uniresolve-project.mp4"><img src="assets/solution.png" alt="UniResolve project video preview — click to play on GitHub" width="92%"></a>




https://github.com/user-attachments/assets/d729f668-f936-42a3-95c5-fb3c2a815294




</div>

<br>

<img src="assets/rule.svg" alt="" width="100%">




## 01 &nbsp;/&nbsp; The ticket is the wrong unit

A bank gets the same complaint through the app, an email, a call, a branch visit and a screenshot of an error. Each channel makes its own ticket. Someone reads it, verifies it, tags it, routes it, replies, follows up, and the whole time an RBI 30-day clock is running.

<div align="center">
<img src="assets/problem.png" alt="Banking complaints are everywhere, but their resolution isn't" width="92%">
</div>

<br>

<div align="center">
<img src="assets/ticket.png" alt="A complaint is more than just a ticket" width="92%">
</div>

<br>

<img src="assets/rule.svg" alt="" width="100%">

## 02 &nbsp;/&nbsp; The life of one complaint

This is what UniResolve does with a single sentence. *(An illustrative run, written to show the flow. It is not a log.)*

```text
 GRV-78432                                         received via UPI  ·  09:41
 │
 │   "My UPI payment failed, but money was deducted."
 │
 ├─ 00  SCRUB       name, card, Aadhaar, mobile masked before any model reads it
 ├─ 01  UNDERSTAND  language: English   category: UPI & Payments
 │                  severity: HIGH      sentiment: distressed
 ├─ 02  VERIFY      core-banking check  →  debit present, no matching credit
 ├─ 03  PRIORITIZE  SLA deadline set from the category, breach risk tracked live
 ├─ 04  CONNECT     6 similar complaints found, from 6 different customers
 ├─ 05  ACT         systemic alert raised, ticket linked to the incident,
 │                  draft reply written in the customer's language,
 │                  held for supervisor approval (fraud, high value or SLA breach)
 │
 └─ ✓   every step sealed into a hash-chained audit ledger
```

<br>

<div align="center">
<img src="assets/flow.png" alt="From complaint to resolution, automatically" width="92%">
</div>

<br>

<img src="assets/rule.svg" alt="" width="100%">

## 03 &nbsp;/&nbsp; One screen for the whole grievance

Text, screenshots and voice notes come in. What comes out is a prioritized, verified, de-duplicated case with a reply already drafted, and a dashboard that shows SLA health and sentiment while the work happens.

<div align="center">
<img src="assets/solution.png" alt="Introducing UniResolve: one platform for every customer grievance" width="92%">
</div>

<br>

<img src="assets/rule.svg" alt="" width="100%">

## 04 &nbsp;/&nbsp; Five sentences, one outage

This is the part we care about most.

> *UPI payment failed.*<br>
> *Money deducted, payment failed.*<br>
> *UPI transaction unsuccessful.*<br>
> *Amount debited but payment failed.*<br>
> *Failed UPI transfer.*

Five customers, five different wordings, five tickets on five desks. Keyword matching sees five unrelated problems. UniResolve reads them as meaning, groups them, and once **five unique customers** land in one cluster it raises a systemic alert. The bank hears about the outage from its own complaints before the complaints pile up.

<div align="center">
<img src="assets/learns.png" alt="We don't just resolve complaints. We learn from them." width="92%">
</div>

<br>

<img src="assets/rule.svg" alt="" width="100%">

## 05 &nbsp;/&nbsp; Under the hood

| Stage | What happens | Built with |
| :-- | :-- | :-- |
| **Ingest** | Email, social, mobile app, call, branch, voice notes and screenshots become one stream | FastAPI · IMAP and Reddit connectors · Gemini / Claude for audio and image transcription |
| **Scrub** | Sensitive data is masked before triage | Microsoft Presidio with custom Indian-banking recognizers, regex fallback |
| **Filter** | Spam is dropped early | Pretrained BERT text classifier |
| **Reason** | Outage check → language → triage → info check → core-banking verification → compliance → human approval → draft reply | LangGraph multi-agent graph |
| **Connect** | Semantic duplicate detection and systemic-issue clustering | SentenceTransformers · FAISS · Qdrant |
| **Govern** | Role-based access, per-category SLA deadlines, escalation levels, regulatory report with CSV export, tamper-evident audit trail | JWT RBAC · SQLAlchemy · PostgreSQL / SQLite · hash-chained ledger |
| **Serve** | Live agent dashboard with voice complaint entry | Next.js 15 · React 19 · Tailwind · shadcn/ui · Docker |

Draft replies are written in the language the customer used (English, Hindi or Marathi). Fraud cases, amounts over ₹10,000 and SLA breaches pause at a human-approval gate before the draft is released.

<br>

<img src="assets/rule.svg" alt="" width="100%">

## 06 &nbsp;/&nbsp; What changes

<div align="center">
<img src="assets/impact.png" alt="UniResolve turns grievance management into intelligence" width="92%">
</div>

<br>

UniResolve is an AI-assisted grievance management project for banking teams. It brings complaints from digital and offline channels into one view, masks sensitive data, classifies topics and urgency, tracks SLA deadlines, and groups similar reports so teams can spot broader service issues.

Agents can review a prioritized case with its context and a suggested reply. High-risk complaints can be held for supervisor approval, while the dashboard helps teams see recurring problems across customers and channels.

<div align="center">

<table>
<tr>
<td align="center"><strong>Unified intake</strong><br>Complaints across channels</td>
<td align="center"><strong>AI-assisted triage</strong><br>Topic, urgency and sentiment</td>
<td align="center"><strong>Earlier signals</strong><br>Duplicates, SLA risk and patterns</td>
</tr>
</table>

</div>

<br>

<img src="assets/rule.svg" alt="" width="100%">

<div align="center">

<sub>All demo data is synthetic. No real customer or bank records were used.</sub>

<br>

<b>One complaint. One complete view.</b>

</div>

