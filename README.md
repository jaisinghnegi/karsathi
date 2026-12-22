# KarSathi

**A compliance assistant for Indian small businesses that lives inside WhatsApp.**

Shop owners already run their business on WhatsApp, so KarSathi works there too. Ask about a GST deadline in Hindi, English or Hinglish, send a photo of an invoice, or paste a bank SMS. It replies in the same chat and warns you before a due date slips.

`Python` `FastAPI` `Supabase` `Groq` `WhatsApp Cloud API`

## What it does

| You send | KarSathi does |
| :-- | :-- |
| "GST return kab bharna hai?" | Lists your next deadlines, based on your state, turnover and GST status |
| A photo or PDF of an invoice | Reads the vendor, amount and date, asks you to confirm, then starts the payment clock |
| A bank SMS or UPI message | Matches the payment to an open invoice, even if the name is only close ("Ramesh" and "Ramesh Traders") |
| "Form I bharna hai kya?" | Checks your overdue MSME vendors for the current half year |
| "FSSAI licence kaise lena hai?" | Walks through the registration steps |
| "Mera data delete karo" | Asks why, confirms, then deletes your data |

It also sends reminders every morning around 9 AM IST: GST deadlines within the next 7 days, and invoices that have gone overdue.

## The problem it solves

Under the MSMED Act, a business has to pay its micro and small suppliers within 45 days, or 15 days if there is no written agreement. Pay late and two things happen: interest builds up at three times the bank rate, and Section 43B(h) of the Income Tax Act blocks the deduction for that expense.

Most owners find out at tax time. KarSathi tracks every invoice from the day it arrives and shows the cost of paying late in rupees.

## How it works

```mermaid
flowchart LR
    U[WhatsApp user] --> W[FastAPI webhook<br/>signature check, rate limit]
    W -->|text| I{Intent<br/>keywords first,<br/>LLM if unclear}
    W -->|photo or PDF| P[Invoice parser]
    I -->|deadline or law| C[Compliance engine]
    I -->|bank SMS| S[SMS parser and<br/>payment matcher]
    I -->|anything else| L[Llama 3.3 70B<br/>with user context]
    C --> K[(Law tables<br/>in Supabase)]
    P --> R[Risk engine]
    S --> D[(Invoices<br/>and vendors)]
    R --> D
    C --> O[WhatsApp reply]
    R --> O
    S --> O
    L --> O
```

A few choices worth knowing:

* **Keywords before the LLM.** Common requests are routed with regex, so they skip a model call. The model only classifies what the rules can't.
* **Money and dates are plain code.** Deadlines, interest and tax loss are calculated in Python. The model never does the maths.
* **Memory survives restarts.** Profile, facts and conversation summaries are stored in Supabase. If it is unreachable, the bot falls back to memory in the process and keeps answering.
* **Webhooks are verified.** Every message is checked against WhatsApp's HMAC SHA256 signature, and the endpoint is rate limited.

## Laws covered

GST, Income Tax and TDS, MSMED and Udyam, EPF and ESI, FSSAI, Shops and Establishment, Legal Metrology, Factories Act, DPDP and Import Export Code.

## Run it locally

You need Python 3.10 or newer.

```bash
git clone https://github.com/jaisinghnegi/karsathi.git
cd karsathi
pip install -r requirements.txt
uvicorn main:app --reload
```

Open `http://localhost:8000/health`. It starts without any keys, using memory in place of a database. To get real answers, create a `.env` file:

| Variable | What it is for |
| :-- | :-- |
| `GROQ_API_KEY` | Chat, invoice reading, SMS parsing |
| `SUPABASE_URL`, `SUPABASE_KEY` | Database |
| `WHATSAPP_TOKEN`, `PHONE_NUMBER_ID` | Sending WhatsApp messages |
| `VERIFY_TOKEN` | Webhook setup with Meta |
| `WHATSAPP_APP_SECRET` | Webhook signature check. Always set this outside local development |

You can chat with the bot without WhatsApp:

```bash
curl -X POST http://localhost:8000/test/chat \
  -H "Content-Type: application/json" \
  -d '{"wa_id": "919999999999", "text": "GST return kab bharna hai?"}'
```

The first message always gets the welcome reply. Send a second one to get an answer.

### Database

1. Create the `users` and `conversations` tables using the SQL in [`docs/plans/2026-04-12-supabase-persistent-memory.md`](docs/plans/2026-04-12-supabase-persistent-memory.md).
2. Run the files in [`db/migrations`](db/migrations) in order, 001 to 012, in the Supabase SQL editor.

The full knowledge graph data is not in this repo. Without it, GST deadlines fall back to a built in list.

### Tests

The tests run real conversations against a live server, so start the app with Supabase and Groq keys first.

```bash
python test_karsathi.py
python test_group9.py
```

## Code map

| File | Job |
| :-- | :-- |
| `main.py` | Webhook, intent routing, conversation, API |
| `compliance_engine.py` | Deadlines and law lookups |
| `risk_engine.py` | Payment countdown, interest, 43B(h) tax loss |
| `form_i_engine.py` | Form I checks and vendor reports |
| `invoice_parser.py`, `pdf_parser.py` | Invoice photos and PDFs |
| `sms_parser.py`, `match_engine.py` | Bank SMS and payment matching |
| `reminders.py` | Daily reminders |
| `database.py` | Supabase access |

## Status

In beta. KarSathi gives general guidance, so check anything important with a chartered accountant before you file.

Built by [Jai Singh Negi](https://github.com/jaisinghnegi) and the KarSathi team.
