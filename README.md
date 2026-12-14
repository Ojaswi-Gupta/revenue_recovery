# RecovrAI — Autonomous Multi-Channel Revenue Recovery Platform

RecovrAI is an autonomous, compliance-aware revenue recovery engine designed to detect failed payments, abandoned checkouts, halted subscriptions, and overdue B2B invoices in real time, diagnose the underlying root cause using a two-tier rule + LLM pipeline, and execute bounded multi-channel recovery workflows across Email, SMS, WhatsApp, Payment Links, and Conversational Voice.

---

## Problem Statement

Online businesses lose significant recurring and transactional revenue to involuntary churn and transient checkout friction—including UPI timeouts, bank declines, insufficient funds, expired cards, and late B2B invoice settlements. Traditional recovery systems suffer from three core engineering gaps:

1. **Undifferentiated Retries**: Generic drip campaigns treat a transient gateway timeout the same way as insufficient funds or an expired card, hurting conversion and increasing customer fatigue.
2. **Compliance & Cost Blindness**: Unbounded outbound messaging risks violating regional telemarketing quiet hours, spamming customers across channels, or wasting expensive voice/human operations on low-value or low-probability cases.
3. **Synchronous Bottlenecks & Fragile Integrations**: Blocking webhook handlers on LLM inference causes payment-gateway timeout retries and duplicate records, while upstream API rate limits or link quotas can halt recovery pipelines mid-flight.

## Solution Overview

RecovrAI solves this with an event-driven, stateful orchestration engine built on **FastAPI**, **async SQLAlchemy**, **Groq / Gemini LLMs**, **Twilio**, and **Razorpay**:

- **Non-Blocking Webhook Ingestion**: Verifies Razorpay `X-Razorpay-Signature` headers, immediately acknowledges webhooks with `HTTP 200`, and processes diagnosis and outreach asynchronously via FastAPI `BackgroundTasks`.
- **Two-Tier Hybrid Diagnosis Engine**: Resolves deterministic failure codes in sub-millisecond latency (Tier 1) and routes ambiguous events to a PII-stripped LLM fallback chain (Groq → Google Gemini → safe deterministic default) in Tier 2.
- **Proven Recovery Performance**: Achieved a **35.5% recovery rate** (**₹2.78 Crore recovered** out of **₹7.84 Crore at risk**) across a **1,266-transaction** simulated failure batch using an escalating recovery cascade:
  - **Hour 0**: Instant HTML Payment Email / Auto-Retry (for transient gateway/UPI/network errors)
  - **Hour +4**: WhatsApp / SMS Direct Payment Link (via Twilio)
  - **Day 3**: Conversational Hinglish AI Voice Call (via Twilio Programmable Voice & WebSockets)
- **Strict Policy & Compliance Guardrails**: Enforces IST quiet hours (`21:00–09:00 IST`), cooldown windows, max contact caps, voice-frequency caps, opt-out lists, and automatic human escalation for high-value (`> ₹50,000`) or low-confidence (`< 0.70`) workflows.
- **Self-Serve Checkout & Promise-to-Pay Portal**: Customers can either settle immediately via Razorpay Checkout / hosted portal (`/pay/{workflow_id}`) or defer payment to a committed Promise-to-Pay date, automatically pausing automated follow-ups until the promised date.

---

## System Architecture

### End-to-End Event & Recovery Pipeline

```mermaid
flowchart TD
    RZP["Razorpay Webhooks / Batch Events / Simulator"] --> WH["POST /api/webhooks/razorpay<br/>HMAC Verification + HTTP 200"]
    WH -->|FastAPI BackgroundTasks| ING["RecoveryOrchestrator.ingest_event"]
    ING --> DIAG["Two-Tier DiagnosisEngine"]

    DIAG -->|Tier 1 Match| RULES["Deterministic Rules<br/>Payment, Checkout, Subscription, Invoice"]
    DIAG -->|Tier 2 Fallback, PII Stripped| GROQ["Groq Async LLM"]
    GROQ -->|Fallback on Error/Rate Limit| GEM["Google Gemini API"]
    GEM -->|Safe Fallback| SAFE["Default Email Recovery Rule"]

    RULES --> COMP["ComplianceEngine Gate"]
    GROQ --> COMP
    GEM --> COMP
    SAFE --> COMP

    COMP -->|Amount > ₹50k or Confidence < 0.7| ESC["Escalate to Human Agent"]
    COMP -->|Quiet Hours 21:00-09:00 IST| RESCHED["Reschedule to Next 09:00 IST"]
    COMP -->|Permitted| LINK["Ensure Payment Link<br/>Razorpay Link or /pay Fallback"]

    LINK --> CH{"Channel Dispatcher"}
    CH -->|SMTP| EMAIL["HTML Recovery Email"]
    CH -->|Twilio API| WA["WhatsApp / SMS Link"]
    CH -->|Twilio + Whisper + Edge TTS| VOICE["Hinglish Voice Agent"]
    CH -->|Transient Error| RETRY["Auto-Retry Resolution"]

    EMAIL --> PORTAL["Hosted Checkout / Razorpay Pay<br/>or Promise-to-Pay Portal"]
    WA --> PORTAL
    VOICE --> PROMISE["PromiseTracker<br/>awaiting_promise"]
    PORTAL -->|payment_link.paid / order.paid| REC["Workflow Status: RECOVERED"]

    ING -.-> AUDIT[("Immutable AuditLog & SQLite WAL")]
    COMP -.-> AUDIT
    CH -.-> AUDIT
    REC -.-> AUDIT
```

### Workflow State Machine

Every revenue-at-risk event creates a `RecoveryWorkflow` instance tracked through an explicit state machine:

```mermaid
stateDiagram-v2
    [*] --> detected: Event Ingested
    detected --> diagnosing: Diagnosis Started
    diagnosing --> intervention_planned: Root Cause & Confidence Assigned
    intervention_planned --> executing: Compliance Passed & Outreach Sent
    intervention_planned --> escalated: High Value (> ₹50k) or Low Confidence (< 0.70)
    intervention_planned --> stopped_compliance: Opt-Out / Max Attempts / Lifetime Exceeded
    executing --> awaiting_promise: Customer Logs Promise-to-Pay Date
    awaiting_promise --> executing: Promise Overdue Follow-Up
    awaiting_promise --> recovered: Payment Webhook / Settlement Confirmed
    executing --> recovered: Auto-Retry or Payment Link Paid
    executing --> escalated: Channel Exhaustion
    executing --> failed: Unrecoverable Failure
```

---

## In-Depth System Design

### 1. Asynchronous Webhook & Batch Ingestion
- **Webhook Handler (`api/webhooks.py`)**: Listens on `/api/webhooks/razorpay` for `payment.failed`, `order.paid`, and `payment_link.paid`. When not in demo mode, validates the HMAC signature using `razorpay.Client.utility.verify_webhook_signature`, parses the JSON payload, and enqueues `_handle_payment_failed`, `_handle_order_paid`, or `_handle_payment_link_paid` onto FastAPI `BackgroundTasks` so upstream payment webhooks never hit 5-second gateway timeouts.
- **Batch Processor (`RecoveryOrchestrator.process_batch`)**: Iterates over unprocessed `PaymentEvent`, `CheckoutEvent`, `SubscriptionEvent`, and `InvoiceEvent` rows, processes them through the full pipeline, applies a `2.0s` inter-record throttle to respect free-tier API rate limits, resolves eligible `auto_retry` transient failures, and persists a snapshot row to `recovery_metrics`.

### 2. Two-Tier Hybrid Diagnosis Engine (`services/diagnosis_engine.py`)
- **Tier 1 (Deterministic Rule Engine)**: Evaluates known failure signatures with `confidence = 1.0` and zero external latency:
  - **Payments**: `INSUFFICIENT_FUNDS`, `GATEWAY_ERROR`, `SERVER_ERROR`, `CARD_EXPIRED`, `INTERNATIONAL_CARD_DECLINED`, `BANK_DECLINED`, `UPI_TIMEOUT`, `NETWORK_ERROR`.
  - **Checkouts**: Stage-based rules for `payment`, `confirmation`, `address`, and `cart`.
  - **Subscriptions**: Escalates after `>= 3` failures, sends payment links at `2` failures, and auto-retries on `1` failure.
  - **Invoices**: Graduated intervention across `> 0`, `> 14`, `> 30`, and `> 60` days overdue.
- **Tier 2 (LLM Fallback with PII Stripping)**: For unrecognized error codes or complex contexts, constructs a sanitized payload containing only non-PII attributes (`amount_paise`, `error_code`, `method`, `bank`, `stage_reached`, `failure_count`, `days_overdue`, `customer_name`)—explicitly excluding phone numbers, email addresses, and payment IDs. Queries **Groq** first (`response_format={"type": "json_object"}`), falls back to **Google Gemini** (`google-genai`), and degrades gracefully to a safe default (`send_email`) if all LLM endpoints fail or hit rate limits.

### 3. Compliance & Guardrail Engine (`services/compliance.py`)
Every outbound action must pass `ComplianceEngine.check_can_contact()` and `check_should_escalate()` before dispatch:
- **IST Quiet Hours**: Blocks `sms`, `whatsapp`, and `voice_call` between **21:00 and 09:00 IST** (`Asia/Kolkata` via `pytz`) and automatically pushes `next_action_at` to `09:00 IST` the next morning.
- **Contact Bounds**: Enforces a maximum of **5 contact attempts** per workflow (`max_contact_attempts = 5`), a **7-day workflow lifetime** (`max_workflow_lifetime_days = 7`), a **4-hour cooldown** between consecutive contacts (`cooldown_between_contacts_hours = 4`), and at most **1 voice call per 48 hours**.
- **Opt-Out & Escalation**: Immediately halts workflows for opted-out phone numbers (`stopped_compliance`) and auto-escalates workflows exceeding **₹50,000** (`high_value_threshold_inr`) or falling below **0.70 diagnosis confidence**.

### 4. Multi-Channel Notification & Conversational Hinglish Voice Agent
- **Email (`services/notification.py`)**: Dispatches responsive HTML invoice/recovery emails via Python's `smtplib` over TLS (`587`) with embedded payment portal links.
- **SMS & WhatsApp (`services/notification.py`)**: Integrates with Twilio's REST API (`twilio.rest.Client`) executed safely off the async event loop via `asyncio.to_thread`, generating both automated WhatsApp dispatches and `wa.me` deep links.
- **Voice Agent (`api/voice.py` & `services/voice_agent.py`)**:
  - **Real-Time WebSocket Streaming (`/voice/ws/{workflow_id}`)**: Streams binary audio chunks from the browser, transcribes Hindi/Hinglish speech via **Groq Whisper** (`whisper-large-v3-turbo`), generates empathetic JSON-structured Hinglish replies with intent extraction (`will_pay`, `need_time`, `dispute`, `confused`, `stop`) and `promise_date` parsing, synthesizes neural speech via **Edge TTS** (`hi-IN-SwaraNeural`), and returns base64 audio + metadata.
  - **Twilio Programmable Voice (`/voice/gather-callback`)**: Handles live PSTN phone calls via TwiML `<Gather input="speech" language="hi-IN">` and `<Say voice="Polly.Aditi">`, persists call summaries and customer intents asynchronously, and updates workflow states (`intervention_planned` or `awaiting_promise`).
  - **Text Demo Simulator (`/voice/demo`)**: Allows interactive multi-turn testing of the Hinglish voice logic and TTS playback directly from the Voice Console UI without a microphone.

### 5. Self-Serve Checkout & Promise-to-Pay Tracker (`services/promise_tracker.py`)
- Customers visiting `/pay/{workflow_id}` can settle immediately via **Razorpay Checkout** (`checkout.razorpay.com/v1/checkout.js`) or simulated settlement, or choose **"I need more time"** to submit a commitment date via `/api/promise/{workflow_id}`.
- `PromiseTracker` transitions the workflow to `awaiting_promise`, pauses automated escalation until `promise_date + 12h`, and flags unfulfilled past-due promises (`check_overdue_promises`) for follow-up.

---

## Key Metrics & Business Intelligence

RecovrAI computes and exposes real-time financial and operational metrics via the Dashboard, Batch Report (`/report`), JSON summary API (`/api/metrics/summary`), and CSV exports:

- **Financial Impact**:
  - `Total Revenue at Risk` (aggregate failed/abandoned/overdue INR value)
  - `Total Recovered` (captured post-intervention INR value)
  - `Recovery Rate %` (`35.5%` achieved across a `1,266`-transaction simulated test batch: `₹2.78 Crore` recovered out of `₹7.84 Crore` at risk)
  - `Mean Time to Recovery (MTTR)` in minutes
- **Event-Type Breakdown**: Recovery counts, INR amounts, and conversion rates segmented across `payment_failed`, `checkout_abandoned`, `subscription_failed`, and `invoice_overdue`.
- **Channel ROI & Conversion**: Tracks outreach volume vs. recovery success rate per channel (`email`, `sms`, `whatsapp`, `voice_call`, `payment_link`, `human_escalation`) rendered dynamically via **Chart.js**.
- **Compliance & Promise Metrics**: Tracks `escalated_count`, `stopped_compliance_count`, `promises_made`, `promises_fulfilled`, and `promise_fulfillment_rate`.

---

## Database Schema & Persistence

Persistence is built on **SQLAlchemy 2.0 Async** (`sqlalchemy[asyncio]`) and **aiosqlite** with SQLite configured for concurrent background tasks and web requests (`PRAGMA journal_mode=WAL`, `PRAGMA busy_timeout=30000`, `PRAGMA foreign_keys=ON`), upgradeable to PostgreSQL via `DATABASE_URL`:

| Table | Model | Purpose |
|---|---|---|
| `payment_events` | `PaymentEvent` | Failed payment webhooks & batch records (error codes, method, bank, amount in paise) |
| `checkout_events` | `CheckoutEvent` | Abandoned checkout sessions (stage reached, cart value, device, time spent) |
| `subscription_events` | `SubscriptionEvent` | Recurring billing failures (`failure_count`, plan details, failure reason) |
| `invoice_events` | `InvoiceEvent` | Overdue B2B invoices (`days_overdue`, `amount_paid`, `company_name`) |
| `recovery_workflows` | `RecoveryWorkflow` | Core state machine, diagnosis output, channel state, payment link, and promise tracking |
| `recovery_actions` | `RecoveryAction` | Individual outreach attempts, payloads, Twilio SIDs, call duration, and AI call summaries |
| `audit_logs` | `AuditLog` | Immutable compliance ledger recording every system, AI, compliance, and operator action |
| `recovery_metrics` | `RecoveryMetric` | Point-in-time batch snapshots for historical Batch Recovery Reports |

---

## Tech Stack & Libraries

| Layer | Technologies & Libraries |
|---|---|
| **Backend & API** | Python 3.11+, **FastAPI** (`0.115.12`), **Uvicorn** (`0.34.3`), **WebSockets** (`15.0.1`), **python-multipart** (`0.0.20`), **Jinja2** (`3.1.6`), **aiofiles** (`24.1.0`) |
| **Database & ORM** | **SQLAlchemy Async** (`2.0.41`), **aiosqlite** (`0.21.0`), SQLite (WAL mode) |
| **AI & Speech** | **Groq SDK** (`0.25.0`, LLM + Whisper STT), **Google GenAI SDK** (`1.18.0`, Gemini fallback), **OpenAI SDK** (`1.82.0`), **Edge TTS** (`7.2.8`), **webrtcvad-wheels** (`2.0.14`) |
| **Payments & Messaging** | **Razorpay Python SDK** (`1.4.2`), **Razorpay Checkout JS**, **Twilio SDK** (`>=9.0.0`, SMS, WhatsApp, Programmable Voice TwiML), Python `smtplib` (TLS SMTP), **HTTPX** (`0.28.1`) |
| **Configuration & Utilities** | **Pydantic** (`2.11.4`), **pydantic-settings** (`2.9.1`), **python-dotenv** (`1.1.0`), **pytz** (`2024.2`), **python-dateutil** (`2.9.0`), **rich** (`14.0.0`) |
| **Frontend & Visualization** | **Tailwind CSS** (CDN), **HTMX** (`2.0.4`), **Chart.js**, Vanilla JS (`dashboard.js`, `voice_client.js`) |
| **Testing** | **pytest** (`8.4.1`), **pytest-asyncio** (`1.0.0`) |

---

## API & Application Routes

### UI & Operational Dashboards
- `GET /` — Executive overview dashboard (KPI cards, Channel ROI bar chart, workflows table, action controls)
- `GET /workflows` — Recovery workflows management view & ROI chart
- `GET /workflow/{workflow_id}` — Detailed workflow timeline, diagnosis metadata, action history, and manual channel triggers
- `GET /audit` — Immutable compliance and decision audit trail
- `GET /voice/console` — Interactive Hinglish Voice Agent testing console (WebSocket & text simulator)
- `GET /report` — Historical Batch Recovery Reports table
- `GET /pay/{workflow_id}` — Customer-facing hosted checkout & Promise-to-Pay portal

### Webhooks, Orchestration & Actions
- `POST /api/webhooks/razorpay` — Asynchronous Razorpay webhook receiver (`payment.failed`, `order.paid`, `payment_link.paid`)
- `POST /api/webhooks/simulate` — Webhook payload simulator for end-to-end testing
- `POST /api/seed` — Seeds 105 realistic synthetic Indian payment, checkout, subscription, and invoice failure events
- `POST /api/batch` — Runs batch diagnosis, compliance checks, and recovery orchestration on unprocessed events
- `POST /api/pay/{workflow_id}` & `POST /api/simulate-recovery/{workflow_id}` — Marks workflows as recovered
- `POST /api/promise/{workflow_id}` — Records a customer Promise-to-Pay date
- `POST /api/workflow/{workflow_id}/send-email` | `/send-sms` | `/send-whatsapp` | `/call` | `/escalate` | `/stop` — Operator manual intervention controls
- `POST /api/opt-out/{phone}` — Registers customer communication opt-out
- `POST /api/test_real_link` & `POST /api/test_all_channels` — End-to-end Razorpay link + Email/WhatsApp/Voice dispatch test endpoints

### Voice, Metrics & Health
- `WS /voice/ws/{workflow_id}` — Real-time bidirectional audio streaming endpoint for the Hinglish voice agent
- `POST /voice/demo` — Text-based multi-turn voice agent simulator endpoint
- `POST /voice/gather-callback` — Twilio Programmable Voice speech `<Gather>` webhook
- `GET /api/metrics/summary` — Structured JSON metrics overview (`overview`, `by_status`, `by_event_type`)
- `GET /api/metrics/export/csv` & `GET /api/metrics/audit/export/csv` — Streaming CSV exports for workflows and audit logs
- `GET /health` — Service health and configuration mode check

---

## Project Structure

```text
recovrai/
├── main.py                      # FastAPI app factory, lifespan hooks, router registration
├── config.py                    # Pydantic Settings, policy constants, enums, model config
├── requirements.txt             # Pinned Python dependencies
├── .env.example                 # Environment variable template
├── api/
│   ├── dashboard.py             # Dashboard SSR pages, HTMX partials, checkout & manual triggers
│   ├── metrics.py               # JSON summary & streaming CSV export endpoints
│   ├── voice.py                 # Voice console, WebSocket audio handler, Twilio TwiML callback
│   └── webhooks.py              # Razorpay HMAC verification, BackgroundTasks handlers, simulator
├── models/
│   ├── database.py              # Async SQLAlchemy engine, SQLite WAL pragmas, session dependency
│   ├── events.py                # PaymentEvent, CheckoutEvent, SubscriptionEvent, InvoiceEvent
│   ├── recovery.py              # RecoveryWorkflow, RecoveryAction, AuditLog
│   └── metrics.py               # RecoveryMetric batch snapshots
├── services/
│   ├── recovery_orchestrator.py # Core lifecycle state machine & batch processor
│   ├── diagnosis_engine.py      # Tier 1 rules + Tier 2 Groq/Gemini PII-stripped diagnosis
│   ├── compliance.py            # IST quiet hours, attempt caps, cooldowns, escalation rules
│   ├── notification.py          # SMTP HTML email, Twilio SMS/WhatsApp, Twilio Voice dispatcher
│   ├── promise_tracker.py       # Promise-to-Pay recording & overdue follow-up detection
│   ├── razorpay_client.py       # Razorpay SDK wrapper with demo-mode fallback & HMAC verify
│   └── voice_agent.py           # Whisper STT, Hinglish LLM conversation loop, Edge TTS
├── seed/
│   └── synthetic_data.py        # Realistic Indian merchant & customer failure data generator
├── templates/                   # Jinja2 + Tailwind + HTMX + Chart.js HTML templates
├── static/                      # Custom CSS and client JS (dashboard.js, voice_client.js)
└── tests/
    ├── test_batch_metrics.py
    ├── test_compliance.py
    ├── test_diagnosis.py
    └── test_recovery.py
```

---

## How to Run Locally

1. **Install dependencies**:
   ```bash
   pip install -r recovrai/requirements.txt
   ```

2. **Configure environment variables**:
   Copy `recovrai/.env.example` to `recovrai/.env` and populate your API keys (Razorpay Test keys, Groq, Google Gemini, Twilio, SMTP).
   > **Note**: If API keys are omitted, RecovrAI automatically runs in **Demo Mode**, using mock payment links and console-logged dispatches so all workflows can still be tested locally.

3. **Start the server**:
   ```bash
   python -m recovrai.main
   ```
   The dashboard will be available at `http://localhost:8000` (or set `PORT=8001` in `.env` / environment).

4. **Expose local webhooks (optional, for live Razorpay & Twilio callbacks)**:
   ```bash
   ngrok http 8000
   ```
   Set `APP_BASE_URL` in `recovrai/.env` to your `ngrok` HTTPS URL and register `<APP_BASE_URL>/api/webhooks/razorpay` in your Razorpay Dashboard webhook settings (`payment.failed`, `order.paid`, `payment_link.paid`).

5. **Run the automated test suite**:
   ```bash
   pytest recovrai/tests
   ```

---

## Engineering Resilience: Failure Recovery & API Quota Handling

- **Upstream Payment Link Quota Exhaustion**: During high-volume end-to-end testing, Razorpay's Test-Mode Payment Link API enforces a strict 30-link account limit, returning `400 Bad Request` once exceeded. Rather than allowing exceptions to abort recovery workflows, `RecoveryOrchestrator._ensure_payment_link()` catches API errors (and defaults batch runs to `create_on_razorpay=False`), dynamically provisioning the self-hosted checkout portal (`/pay/{workflow_id}`) so customers still receive working payment and Promise-to-Pay links without interrupting the recovery cascade.
- **Multi-Provider AI & Rate-Limit Resilience**: When high batch volume exhausts free-tier LLM RPM/RPD quotas or an upstream model is deprecated, `DiagnosisEngine._llm_diagnose()` cleanly catches exceptions across the **Groq → Gemini** chain and falls back to a deterministic `send_email` recovery strategy—ensuring zero dropped transactions or server crashes.
