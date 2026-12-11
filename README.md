# KarSathi

A WhatsApp AI assistant that answers Indian business compliance questions for MSMEs, in Hindi or English, the way a CA friend would over text.

Small business owners miss GST, TDS, labour law and FSSAI deadlines because the rules are scattered and a CA is expensive for everyday questions. KarSathi sits in WhatsApp, learns the business from the conversation (state, turnover, GST status, business type, employees), and gives short, specific answers grounded in a compliance knowledge graph instead of free generation.

## What it does

* **Compliance Q&A** in pure Devanagari Hindi, English or Hinglish, matching how the user writes
* **Personalised GST calendar**: deadlines computed from the user's turnover, state and filing scheme (monthly or QRMP)
* **Proactive reminders** at 9 AM IST for GST deadlines within 7 days and overdue invoices (APScheduler)
* **Invoice parsing** from photos (Llama 4 Scout vision on Groq) and PDFs (pdfplumber), with a confirmation step before saving
* **MSMED Act risk engine**: the 45 day vendor payment rule, Section 16 penalty interest and the Section 43B(h) tax deduction loss
* **Form I assessment** and vendor tools: MSME vendor list, overdue invoices, MSME status updates
* **Payment SMS parsing** that matches bank SMS payments to open invoices
* **Government paperwork guidance**: steps, documents, fees and portal links for registrations like Udyam, GST and FSSAI
* **Account deletion** on request, with a feedback step

## Architecture

```
WhatsApp Cloud API
      │  webhook (HMAC SHA256 verified, rate limited)
      ▼
FastAPI  ──►  input sanitisation  ──►  intent routing
                                        │  1. regex fast path (no LLM call)
                                        │  2. Groq classifier fallback
                                        ▼
                         intent handlers / compliance engine
                                        │
              ┌─────────────────────────┼──────────────────────────┐
              ▼                         ▼                          ▼
      Supabase (Postgres)        Groq Llama 3.3 70B        WhatsApp reply
      knowledge graph,           (answers, extraction,
      users, invoices,            summaries)
      facts, summaries
                                        │
                     reply sent ──► background memory tasks
```

**Intent routing.** A keyword classifier handles clear cases (deadlines, SMS payments, Form I, vendor lists, paperwork, deletion) with no model call. Only ambiguous messages go to a Groq classifier capped at a few output tokens.

**Knowledge graph.** Compliance knowledge lives in Postgres tables, not in the prompt: business segments and NIC codes, laws, rules and conditions, state specific laws for 10 states (RJ, GJ, MH, UP, TN, WB, KA, DL, TS, AP), a compliance calendar, penalties, step by step compliance actions in English and Hindi, and thresholds. Thresholds like the GST registration limit sit in a table, so a Budget or GST Council change is a database update, not a code change. The engine falls back to safe hardcoded defaults if the database is unavailable.

**Memory without latency.** The reply is sent first. Then, in background tasks, the bot:
1. extracts the business profile from the message (skipped once the profile is complete, saving a model call)
2. silently extracts one named fact per message into `user_facts` (skipping short or trivial messages)
3. writes a rolling summary of the conversation every 20 messages into `conversation_summaries`

On the next message, the prompt is built in layers: previous summary, known facts, profile, then knowledge graph and deadline data, alongside the last 20 messages. None of this memory work sits on the reply path.

**Security.** WhatsApp webhook signatures are verified with HMAC SHA256 and a constant time compare. User input is truncated, stripped of control characters and checked for prompt injection before it reaches the model. The webhook is rate limited (slowapi, 100 requests per minute).

## Project structure

| File | Purpose |
|---|---|
| `main.py` | FastAPI app: webhook, intent routing, handlers, prompt building, memory tasks |
| `compliance_engine.py` | Knowledge graph queries, law detection, personalised deadlines |
| `risk_engine.py` | MSMED Act 45 day rule, penalty interest, 43B(h) tax loss |
| `form_i_engine.py` | Form I assessment and vendor summaries |
| `invoice_parser.py` / `pdf_parser.py` | Invoice extraction from images and PDFs |
| `sms_parser.py` / `match_engine.py` | Bank SMS parsing and payment to invoice matching |
| `reminders.py` | Daily proactive reminders |
| `database.py` | Supabase data access |
| `db/migrations/` | Schema and knowledge graph seed data (run in order, 001 to 012) |
| `test_karsathi.py` | 52 case end to end test suite |

## Running locally

1. Create a Supabase project and run the SQL files in `db/migrations/` in order.
2. Create a `.env`:

```
SUPABASE_URL=
SUPABASE_KEY=
GROQ_API_KEY=
WHATSAPP_TOKEN=
PHONE_NUMBER_ID=
VERIFY_TOKEN=
WHATSAPP_APP_SECRET=
```

3. Install and run:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

4. Point your WhatsApp Cloud API webhook at `/webhook`. For local testing without WhatsApp, use `POST /test/chat`.

## Tests

`test_karsathi.py` runs 52 end to end cases against a running local server through `/test/chat`, across 10 groups: onboarding, GST deadlines, knowledge graph backed compliance answers, profile extraction, TDS logic, SMS payment parsing, multi step flows, the GST calendar, paperwork guidance, and Form I and vendor tools.

```bash
uvicorn main:app &
python test_karsathi.py
```

## Stack

Python, FastAPI, Supabase (PostgreSQL), Groq (Llama 3.3 70B, Llama 4 Scout vision), WhatsApp Cloud API, APScheduler, pdfplumber, slowapi
