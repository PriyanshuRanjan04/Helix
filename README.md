# Helix

> **Two-stage automation pipeline that converts real-world call transcripts into versioned, production-ready AI voice agent configurations.**

Helix is an internal toolchain built to accelerate the onboarding of service trade businesses onto **Clara Answers** — an AI-powered inbound voice agent built on [Retell](https://retellai.com). Instead of manually configuring agents account by account, Helix extracts structured business data from call transcripts and auto-generates versioned Retell agent specs — all at zero cost.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Pipeline A — Demo to v1](#pipeline-a--demo-to-v1)
- [Pipeline B — Onboarding to v2](#pipeline-b--onboarding-to-v2)
- [Repository Structure](#repository-structure)
- [Output File Structure](#output-file-structure)
- [Tech Stack](#tech-stack)
- [Setup](#setup)
  - [Prerequisites](#prerequisites)
  - [Environment Variables](#environment-variables)
  - [Docker & n8n](#docker--n8n)
  - [Supabase](#supabase)
  - [Groq API](#groq-api)
- [Running the Pipelines](#running-the-pipelines)
  - [Pipeline A — Single Account](#pipeline-a--single-account)
  - [Pipeline B — Single Account](#pipeline-b--single-account)
  - [Full Batch — All 10 Accounts](#full-batch--all-10-accounts)
- [Dashboard](#dashboard)
- [Known Limitations](#known-limitations)
- [Production Roadmap](#production-roadmap)

---

## Overview

Clara Answers serves inbound callers for service trade businesses — fire protection companies, sprinkler contractors, HVAC providers, and alarm contractors. These businesses handle emergency calls, after-hours routing, and complex dispatch rules. Configuring a Retell voice agent for each one requires distilling all of that business logic into a structured JSON specification.

**Helix automates that entire configuration pipeline end-to-end.**

| | Pipeline A | Pipeline B |
|---|---|---|
| **Input** | Demo call transcript | Onboarding call transcript |
| **Output** | `account_memo_v1.json`, `agent_spec_v1.json` | `account_memo_v2.json`, `agent_spec_v2.json`, `changelog.json` |
| **Purpose** | Preliminary agent configuration | Finalised agent configuration + field-level diff |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          HELIX PIPELINE                         │
└─────────────────────────────────────────────────────────────────┘

  INPUT                  PROCESSING                      OUTPUT
  ─────                  ──────────                      ──────

  demo_transcript.txt
        │
        ▼
  ┌─────────────┐     ┌──────────────────────┐     ┌────────────────────┐
  │  Pipeline A │────▶│  Groq LLM Extraction │────▶│ account_memo_v1    │
  │  (n8n flow) │     │  (LLaMA 3.3-70b)     │     │ agent_spec_v1      │
  └─────────────┘     └──────────────────────┘     └────────────────────┘
                                │
                                ▼
                        ┌──────────────┐
                        │   Supabase   │  ◀── stores versioned memos
                        │  (storage)   │       and agent specs
                        └──────────────┘
                                │
  onboarding_transcript.txt     │
        │                       ▼
        ▼
  ┌─────────────┐     ┌──────────────────────┐     ┌────────────────────┐
  │  Pipeline B │────▶│  Patch + Regenerate  │────▶│ account_memo_v2    │
  │  (n8n flow) │     │  (LLaMA 3.3-70b)     │     │ agent_spec_v2      │
  └─────────────┘     └──────────────────────┘     │ changelog          │
                                                    └────────────────────┘

                                                            │
                                                            ▼
                                                   ┌────────────────┐
                                                   │   Dashboard    │
                                                   │   (React UI)   │
                                                   │  upload │ diff │
                                                   └────────────────┘
```

---

## Pipeline A — Demo to v1

Pipeline A runs after a **demo call** with a prospective Clara Answers customer.

**Steps:**

1. Sales rep uploads the call transcript via the dashboard (or drops it in `/data/demo/`).
2. n8n triggers the Pipeline A workflow.
3. The extraction script (`scripts/extract.py`) sends the transcript to Groq with a structured prompt from `/prompts/extraction_prompt.md`.
4. The LLM returns a structured `account_memo_v1.json` containing:
   - Business name, type, and contact info
   - Business hours (weekday, weekend, holiday)
   - After-hours routing rules
   - Emergency escalation paths
   - Known unknowns — fields explicitly flagged as missing
5. The generation script (`scripts/generate_spec.py`) converts the memo into a `agent_spec_v1.json` — a full Retell-compatible agent configuration with conversation flows.
6. Both files are persisted to Supabase and the local `/outputs/{account_id}/v1/` directory.

---

## Pipeline B — Onboarding to v2

Pipeline B runs after the **formal onboarding call** with a confirmed customer.

**Steps:**

1. Rep uploads the onboarding transcript for the same account.
2. n8n triggers the Pipeline B workflow.
3. The patch script (`scripts/patch_memo.py`) loads the existing `account_memo_v1.json` and sends both the old memo and the new transcript to Groq.
4. The LLM returns an updated `account_memo_v2.json` — only changed fields are overwritten; unknowns are resolved or re-flagged.
5. The generation script regenerates `agent_spec_v2.json` from the updated memo.
6. The diff script (`scripts/diff.py`) compares v1 and v2 memos field by field and produces `changelog.json`, documenting every change with a reason extracted from the transcript.
7. All outputs are versioned to `/outputs/{account_id}/v2/` and to Supabase.

---

## Repository Structure

```
helix/
├── workflows/              # n8n pipeline exports (JSON)
│   ├── pipeline_a.json
│   └── pipeline_b.json
│
├── scripts/                # Core Python processing scripts
│   ├── extract.py          # Transcript → account_memo_v1
│   ├── generate_spec.py    # account_memo → agent_spec
│   ├── patch_memo.py       # v1 memo + new transcript → v2 memo
│   ├── diff.py             # v1 memo vs v2 memo → changelog
│   └── batch.py            # Run all 10 accounts end-to-end
│
├── prompts/                # LLM prompt templates (Markdown)
│   ├── extraction_prompt.md
│   ├── generation_prompt.md
│   ├── patch_prompt.md
│   └── diff_prompt.md
│
├── data/                   # Input transcripts
│   ├── demo/               # 5 demo call transcripts
│   │   ├── account_001_demo.txt
│   │   └── ...
│   └── onboarding/         # 5 onboarding call transcripts
│       ├── account_001_onboarding.txt
│       └── ...
│
├── outputs/                # Generated files per account
│   └── {account_id}/
│       ├── v1/
│       │   ├── account_memo_v1.json
│       │   └── agent_spec_v1.json
│       └── v2/
│           ├── account_memo_v2.json
│           ├── agent_spec_v2.json
│           └── changelog.json
│
├── dashboard/              # React frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
├── .env.example            # Environment variable template
├── docker-compose.yml      # n8n + supporting services
└── README.md
```

---

## Output File Structure

Each account produces five artefacts:

### `account_memo_v1.json` / `account_memo_v2.json`
Structured extraction of business data from the call transcript.

```json
{
  "account_id": "account_001",
  "version": "v1",
  "business_name": "Apex Fire Protection",
  "business_type": "fire_protection",
  "contact": {
    "primary_phone": "555-0100",
    "dispatch_email": "dispatch@apexfire.com"
  },
  "business_hours": {
    "weekdays": "08:00–17:00",
    "saturday": "09:00–13:00",
    "sunday": "closed"
  },
  "after_hours_routing": {
    "emergency": "page_on_call_tech",
    "non_emergency": "voicemail"
  },
  "unknowns": ["holiday_schedule", "spanish_speaking_support"]
}
```

### `agent_spec_v1.json` / `agent_spec_v2.json`
Full Retell-compatible agent configuration with conversation flows, branching logic, and routing rules.

### `changelog.json`
Field-level diff between v1 and v2, with a reason for each change.

```json
{
  "account_id": "account_001",
  "generated_at": "2025-03-05T10:00:00Z",
  "changes": [
    {
      "field": "after_hours_routing.non_emergency",
      "v1": "voicemail",
      "v2": "text_answering_service",
      "reason": "Customer clarified during onboarding call (00:14:32) that they use a live answering service after hours."
    },
    {
      "field": "unknowns",
      "resolved": ["holiday_schedule"],
      "still_unknown": ["spanish_speaking_support"]
    }
  ]
}
```

---

## Tech Stack

| Component | Tool | Tier |
|---|---|---|
| Orchestrator | [n8n](https://n8n.io) (self-hosted via Docker) | Free |
| LLM | [Groq API](https://console.groq.com) — LLaMA 3.3-70b | Free |
| Storage | [Supabase](https://supabase.com) | Free |
| Frontend | React (dashboard) | — |
| Agent Platform | [Retell](https://retellai.com) | Manual import |

> **Zero paid services.** The entire pipeline runs within the free tiers of Groq and Supabase, with n8n self-hosted via Docker.

---

## Setup

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for n8n)
- Python 3.10+
- Node.js 18+ (for the dashboard)
- A [Groq API key](https://console.groq.com)
- A [Supabase](https://supabase.com) project (free tier)

---

### Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

```env
# Groq
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_BUCKET=helix-outputs

# n8n
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=changeme
N8N_PORT=5678

# Paths
DATA_DIR=./data
OUTPUT_DIR=./outputs
```

> **Security:** Never commit your `.env` file. It is listed in `.gitignore`.

---

### Docker & n8n

1. **Start n8n:**

```bash
docker-compose up -d
```

2. **Open the n8n editor** at `http://localhost:5678` and log in with your credentials from `.env`.

3. **Import the pipeline workflows:**
   - Go to **Workflows → Import from File**
   - Import `workflows/pipeline_a.json`
   - Import `workflows/pipeline_b.json`

4. **Set n8n credentials** for Groq and Supabase inside the n8n UI under **Settings → Credentials**.

---

### Supabase

1. Create a new Supabase project.
2. Create a storage bucket named `helix-outputs` (or match your `SUPABASE_BUCKET` env var).
3. Create the following table via the SQL editor:

```sql
create table accounts (
  id           text primary key,
  name         text,
  business_type text,
  memo_v1      jsonb,
  spec_v1      jsonb,
  memo_v2      jsonb,
  spec_v2      jsonb,
  changelog    jsonb,
  created_at   timestamptz default now(),
  updated_at   timestamptz default now()
);
```

---

### Groq API

1. Sign up at [console.groq.com](https://console.groq.com).
2. Create an API key and set it as `GROQ_API_KEY` in your `.env`.
3. No additional setup is required — the free tier supports the required throughput for 10 accounts.

---

## Running the Pipelines

### Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

### Pipeline A — Single Account

Runs extraction and spec generation from a single demo transcript.

```bash
python scripts/extract.py \
  --transcript data/demo/account_001_demo.txt \
  --account-id account_001

python scripts/generate_spec.py \
  --account-id account_001 \
  --version v1
```

Outputs are written to `outputs/account_001/v1/`.

Alternatively, trigger via n8n by activating the **Pipeline A** workflow and sending a POST request:

```bash
curl -X POST http://localhost:5678/webhook/pipeline-a \
  -H "Content-Type: application/json" \
  -d '{"account_id": "account_001", "transcript_path": "data/demo/account_001_demo.txt"}'
```

---

### Pipeline B — Single Account

Runs memo patching, spec regeneration, and changelog generation from an onboarding transcript. **Requires Pipeline A to have run first for the same account.**

```bash
python scripts/patch_memo.py \
  --transcript data/onboarding/account_001_onboarding.txt \
  --account-id account_001

python scripts/generate_spec.py \
  --account-id account_001 \
  --version v2

python scripts/diff.py \
  --account-id account_001
```

Outputs are written to `outputs/account_001/v2/`.

Alternatively, via n8n webhook:

```bash
curl -X POST http://localhost:5678/webhook/pipeline-b \
  -H "Content-Type: application/json" \
  -d '{"account_id": "account_001", "transcript_path": "data/onboarding/account_001_onboarding.txt"}'
```

---

### Full Batch — All 10 Accounts

Runs both pipelines for all 5 demo + 5 onboarding transcript pairs in sequence.

```bash
python scripts/batch.py
```

The batch script:
- Processes accounts in order (`account_001` through `account_005`)
- Runs Pipeline A for each, then Pipeline B
- Is fully **idempotent** — re-running overwrites existing outputs cleanly without error
- Prints a summary table on completion:

```
┌─────────────┬──────────┬──────────┬───────────┐
│ Account     │ Memo v1  │ Spec v1  │ v2 + Diff │
├─────────────┼──────────┼──────────┼───────────┤
│ account_001 │    ✓     │    ✓     │     ✓     │
│ account_002 │    ✓     │    ✓     │     ✓     │
│ account_003 │    ✓     │    ✓     │     ✓     │
│ account_004 │    ✓     │    ✓     │     ✓     │
│ account_005 │    ✓     │    ✓     │     ✓     │
└─────────────┴──────────┴──────────┴───────────┘
5/5 accounts processed successfully.
```

---

## Dashboard

The React dashboard provides a visual interface for the pipeline.

```bash
cd dashboard
npm install
npm run dev
```

Open `http://localhost:3000`.

**Features:**
- Upload demo and onboarding transcripts per account
- View generated account memos and agent specs
- Side-by-side v1 vs v2 diff viewer
- Changelog browser with field-level change details
- Batch processing trigger with live progress indicator
- Summary metrics across all processed accounts

---

## Known Limitations

- **Manual Retell import.** The pipeline produces a valid `agent_spec.json` but does not push it to Retell via API. The spec must be imported manually through the Retell dashboard. This is intentional for the current phase — Retell's write API requires a paid plan.

- **Groq rate limits on free tier.** The free Groq tier has rate limits that may throttle large batches. The batch script includes delays between calls to stay within limits, but processing all 10 accounts may take 10–20 minutes.

- **Transcript quality sensitivity.** Extraction accuracy depends on transcript clarity. Poor-quality transcripts (heavy crosstalk, missing segments, non-standard formatting) may result in more `unknown` fields being flagged.

- **No real-time webhook triggers.** The current n8n setup requires a manual webhook call or dashboard trigger to initiate a pipeline run. There is no automated trigger from a call recording platform.

- **Dashboard is not authenticated.** The React dashboard has no login layer. It is intended for internal use only and should not be exposed to the public internet without adding authentication.

- **Single-tenant.** The pipeline and dashboard are designed for a single operator running Helix locally. Multi-user or multi-tenant support is not implemented.

---

## Production Roadmap

The following improvements are scoped for when production API access is available:

| Feature | Blocker | Notes |
|---|---|---|
| **Direct Retell API push** | Retell paid plan required | Would auto-create/update agents without manual import |
| **Automated transcript ingestion** | Call recording platform webhook | Trigger pipeline automatically when a call recording is ready |
| **Trello task tracking** | Trello API (free, decision pending) | Create a Trello card per account and update it as pipeline stages complete |
| **Authenticated dashboard** | — | Add Auth0 or Supabase Auth to the React frontend |
| **Parallel batch processing** | Groq rate limits on free tier | Process multiple accounts concurrently on paid Groq plan |
| **LLM confidence scoring** | — | Return a confidence score per extracted field, not just a binary known/unknown flag |
| **Webhook-based auto-trigger** | Integration with call platform | End-to-end automation with no manual steps after a call ends |

---

## About Clara Answers

Clara Answers is an AI-powered voice agent designed for service trade businesses. It handles inbound calls, qualifies callers, routes emergencies, captures after-hours messages, and transfers to dispatch — 24/7, without a human answering the phone.

Helix is the internal toolchain that makes onboarding Clara Answers customers fast, consistent, and repeatable.

---

*Built with Groq, n8n, and Supabase — entirely on free tiers.*
