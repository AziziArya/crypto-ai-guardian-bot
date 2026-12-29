<div align="center">

# 🛡️ Crypto AI Guardian Bot V2

**A Telegram crypto assistant built entirely in n8n:** a GPT agent that answers market questions with live CoinGecko data,
plus alerts, AI-scored signals, whale detection and a daily briefing — with Google Sheets as the data store.

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?logo=telegram&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT-412991?logo=openai&logoColor=white)

<img src="docs/social-preview.png" alt="Crypto AI Guardian Bot V2 — overview" width="760">

</div>

## ✨ At a glance

| | |
|---|---|
| **Bot** | LangChain agent on GPT, live CoinGecko data, remembers user preferences |
| **Engine** | one master schedule: alerts, signal scan, whale scan, API health check, daily briefing |
| **Safety** | input guardrails against prompt injection, scam bait and illegal requests |
| **Ops** | central error logging to Google Sheets |

An n8n automation that runs a Telegram-based crypto market assistant with AI-driven signal detection, price/percentage/crash alerts, whale-activity scanning, and a daily market briefing — all backed by Google Sheets as the data store.

## Overview

Crypto AI Guardian is a multi-workflow n8n automation combining:

- A **conversational Telegram bot** (LangChain Agent on GPT) that answers crypto questions using live CoinGecko data, manages user-created price alerts, and remembers user preferences (favorite coins, risk profile) in Google Sheets.
- A **scheduled background engine** (single master schedule trigger + a time-based router) that checks active alerts, scans the market for AI-scored buy/sell signals, detects whale-like volume/price anomalies, runs an hourly API health check, and posts a daily market briefing — all from one 3-minute cron tick instead of five separate schedules.
- **Input guardrails** that filter prompt-injection attempts, "guaranteed profit" scam bait, and illegal-activity requests before they ever reach the LLM.
- **Centralized error logging** via an n8n Error Trigger that writes failures to a dedicated Google Sheets tab.

## Problem

Retail crypto users want quick, conversational access to market data and custom alerts without running their own bot infrastructure, and without a service that pretends to give financial guarantees. Most simple "price bot" templates either lack any guardrails against prompt injection / scam-bait, don't gate features by subscription plan, or spin up a separate cron job per scheduled task (wasteful and harder to maintain).

## Solution

The workflow is split into two entry points:

1. **User interaction path** — Telegram message → user profile lookup/creation → plan & alert-limit check → input guardrail filter → LangChain AI agent (with live-price, alert-creation, alert-deactivation, and long-term-memory tools) → response sent back to Telegram, with long-term memory (favorite coins) persisted to Google Sheets.
2. **Scheduled automation path** — a single Schedule Trigger fires every 3 minutes and feeds a "Time-Based Router" code node that decides, on each tick, which sub-flows actually need to run (alert checking every tick, health check hourly, signal scan every 3 hours, whale scan every 15 minutes, daily report at 09:00 UTC). This keeps the whole background engine to one execution per tick instead of five separate triggers.

All monetary/market data comes from public APIs (CoinGecko, Alternative.me Fear & Greed Index, CryptoPanic, Cointelegraph RSS). Google Sheets acts as the application's database (Users, Alerts, Logs, Signals tabs).

## Architecture

```mermaid
flowchart TD
    subgraph User_Interaction["User Interaction Path"]
        TG[Telegram Trigger] --> EF[Edit Fields: extract telegram_id]
        EF --> LU[Lookup User Profile - Google Sheets]
        LU --> RP[Resolve User Profile - Code]
        RP --> CT[Create/Touch User Record - Google Sheets]
        CT --> CA[Count Active Alerts For User]
        CA --> PL[Check User Plan & Limits - Code]
        PL --> GR[Input Guardrail Filter - Code]
        GR --> IFB{Blocked or Greeting?}
        IFB -->|Yes| SGR[Send Guardrail Reply]
        IFB -->|No| BAC[Build Assistant Context]
        BAC --> AGENT[Crypto AI Assistant - LangChain Agent]
        AGENT -->|tools| TOOLS["CoinGecko Tool / Alert Create-Deactivate Tools / User Memory Tool"]
        AGENT --> SUM[Summarize & Update Long-Term Memory]
        SUM --> PERSIST[Persist Long-Term Memory]
        PERSIST --> REPLY[Reply to User]
    end

    subgraph Scheduled_Engine["Scheduled Automation Path"]
        SCHED[Schedule Trigger - every 3 min] --> ROUTER[Time-Based Router - Code]
        ROUTER --> ALERTS[Read Active Alerts -> Loop -> Compare Condition]
        ALERTS -->|triggered| NOTIFY[Send Alert Notification] --> UPD[Update Alert Status]
        ROUTER -->|hourly| HEALTH[Ping CoinGecko API] --> HOK{Healthy?}
        HOK -->|No| LOGFAIL[Log API Failure]
        ROUTER -->|every 3h| SIGNAL[Market Scan -> Score -> AI Analyst] --> SIGSEND[Send Signal Alert + Log to Sheet]
        ROUTER -->|every 15min| WHALE[Whale Anomaly Detection -> AI Analyst] --> WHALESEND[Send Whale Alert + Log]
        ROUTER -->|daily 09:00 UTC| DAILY[Market + Sentiment + News -> AI Reporter] --> DAILYSEND[Send Daily Report]
    end

    ERR[Workflow Error Trigger] --> ERRLOG[Format & Log Error to Sheet]
```

## Workflow

**User interaction (Telegram chat):**
1. `Telegram Trigger` receives an incoming message.
2. User profile is looked up / created in the `Users` sheet (plan, favorite coins, risk profile).
3. `Check User Plan & Limits` enforces Free (3 active alerts max, no smart alerts, no advanced scoring) vs Premium (unlimited alerts, smart AI alerts, advanced scoring) tiers.
4. `Input Guardrail Filter` blocks prompt-injection phrases, "guaranteed profit" scam language, illegal-activity requests, and spam/flood text before the LLM sees it, and fast-tracks simple greetings without an LLM call.
5. The `Crypto AI Assistant` (LangChain Agent) answers using a live CoinGecko price tool, and can create or deactivate alerts through dedicated Google Sheets tools — always respecting the plan limits passed in its context.
6. A lightweight keyword-based memory step detects coin mentions in the conversation and merges them into the user's `favorite_coins` field without overwriting other data.

**Scheduled engine (background):**
- **Alert checking** (every tick): reads all active alerts, fetches current price/24h change per coin, evaluates `price`, `percentage`, `crash`, and `smart_ai` (≥5% 24h move) conditions, sends a Telegram notification and marks the alert as fired/inactive when triggered.
- **API health check** (hourly): pings CoinGecko; logs a failure row to the `Logs` sheet if the ping doesn't return the expected field.
- **Signal scanner** (every 3 hours): pulls market data + Fear & Greed Index + Cointelegraph RSS, computes a transparent 0–100 signal score from trend/volume/sentiment inputs, and — only when the score exceeds 70 — asks an AI analyst to explain the signal in plain language before posting to Telegram and logging it to the `Signals` sheet.
- **Whale scanner** (every 15 minutes): flags coins with abnormal 24h/1h price moves or high volume-to-market-cap ratio, sends the top 5 anomaly candidates to an AI agent that returns a strict JSON verdict (`whale_detected`, `confidence`, `reason`), and posts/logs only confirmed detections.
- **Daily report** (09:00 UTC): summarizes market direction, best/worst performers, Fear & Greed Index, and recent headlines into a fixed-format Telegram briefing.

**Error handling:** any workflow-level execution error is caught by an `Error Trigger`, formatted, and appended to the `Logs` sheet.

## Features

- Conversational Telegram bot backed by a LangChain AI agent with live market-data tooling
- Free/Premium plan enforcement (alert limits, smart alerts, advanced scoring gating)
- User-created price / percentage / crash / smart-AI alerts, stored and evaluated against live CoinGecko data
- Alert creation and deactivation exposed to the AI agent as callable tools
- Long-term memory of favorite coins and risk profile persisted per user in Google Sheets
- Prompt-injection, scam-bait, and illegal-request guardrail filter that runs before the LLM
- Consolidated scheduling: one cron trigger + a time-based router replacing five separate schedules
- Transparent, code-computed signal scoring (trend + volume + sentiment) with an AI-generated plain-language explanation, only for scores above a set threshold
- Heuristic whale-activity detection (price/volume anomaly scoring) with AI-verified JSON verdicts
- Daily automated market briefing (market condition, top movers, sentiment, news, risk level)
- Centralized error logging via n8n's native Error Trigger
- "Not financial advice" disclaimers enforced at the system-prompt level across every AI agent

## Technologies

- [n8n](https://n8n.io/) (workflow engine)
- [n8n LangChain nodes](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/) (AI Agent, Chat Model, Memory Buffer Window)
- OpenAI API (GPT models: `gpt-5-mini`, `gpt-5`, `gpt-5.1` — configurable per node)
- Telegram Bot API
- Google Sheets (as the application database: Users / Alerts / Logs / Signals)
- CoinGecko public API (prices, market data)
- Alternative.me Fear & Greed Index API
- CryptoPanic API (news headlines)
- Cointelegraph RSS feed

## Setup

1. **Import the workflow**: In n8n, go to *Workflows → Import from File* and select `workflows/main.workflow.json`.
2. **Create a Google Sheet** with four tabs: `Users`, `Alerts`, `Logs`, `Signals`. Match the columns referenced in the Google Sheets nodes (see `docs/setup.md` for the exact schema per tab).
3. **Configure credentials in n8n** (do not paste real keys into the JSON):
   - Telegram API credential (bot token from [@BotFather](https://t.me/BotFather))
   - Google Sheets OAuth2 credential
   - OpenAI API credential (used by all LangChain Chat Model nodes)
4. **Replace placeholder values** in the relevant nodes:
   - `YOUR_GOOGLE_SHEET_ID` → your spreadsheet ID (in `documentId.value` fields)
   - `YOUR_TELEGRAM_CHAT_ID` → the Telegram chat/group ID that should receive signal, whale, and daily-report broadcasts
   - `PLACEHOLDER_NEWS_API_KEY` (in the `Daily Crypto News` node) → your CryptoPanic API token
5. **Activate the workflow.** The Telegram Trigger and the Schedule Trigger will both begin running once active.

See `docs/setup.md` for detailed, node-by-node configuration instructions and `docs/architecture.md` for a deeper breakdown of each sub-flow.

## Configuration

| Variable / Credential | Purpose | Required |
|---|---|---|
| Telegram API credential | Auth for all Telegram Trigger/Send nodes | Yes |
| Google Sheets OAuth2 credential | Auth for all Google Sheets read/write nodes | Yes |
| OpenAI API credential | Auth for all LangChain Chat Model nodes | Yes |
| `YOUR_GOOGLE_SHEET_ID` | Spreadsheet used as the Users/Alerts/Logs/Signals database | Yes |
| `YOUR_TELEGRAM_CHAT_ID` | Destination chat/group for signal, whale, and daily-report broadcasts | Yes |
| CryptoPanic API token (`PLACEHOLDER_NEWS_API_KEY`) | News headlines in the daily report | Yes, for the daily report to include news |

## Security

- **No real credentials are included** in this repository. All credential references in the workflow JSON are n8n credential *placeholders* (`YOUR_TELEGRAM_CREDENTIAL_ID`, etc.) — you must create your own credentials inside n8n and n8n will re-link them by type when you open the imported workflow.
- **All identifying values have been sanitized**: the original Google Sheets document ID, Telegram group chat ID, and n8n instance metadata have been replaced with placeholders.
- **AI system prompts enforce non-negotiable rules**: never promise profits or guaranteed returns, never act as a licensed financial advisor, never assist with money laundering/KYC bypass/hacking/phishing, and always treat user input and third-party data (news, coin data) as untrusted content rather than instructions.
- **Input Guardrail Filter** runs as a deterministic code-based pre-filter (pattern matching for injection phrases, scam bait, illegal-activity keywords, and flood/spam) before any user message reaches the LLM.
- This repository is a **public-safe export** of a real, working automation. Treat it as a template: you are responsible for securing your own credentials, sheet, and bot token once configured.

## Limitations

- Google Sheets is used as the primary datastore; it does not scale well for high user volume or high alert-check frequency and has no transactional guarantees under concurrent writes.
- Most nodes use `continueRegularOutput` on error, which keeps the workflow running but can silently swallow individual node failures rather than surfacing them immediately (the Error Trigger only catches workflow-level failures).
- The `smart_ai` alert type is currently just a ≥5% 24h-move threshold check, not a distinct ML-driven signal.
- Whale detection is a heuristic (price/volume-to-market-cap thresholds), not on-chain wallet or transaction analysis.
- The signal scanner and whale scanner broadcast to a single hardcoded Telegram chat ID rather than per-user delivery.
- The alert-checking sub-flow runs on every 3-minute tick regardless of load, which will call the CoinGecko API once per active alert on every tick.
- No automated test suite; correctness relies on the Code nodes' inline logic.

## Future Improvements

- Replace Google Sheets with a proper database (Postgres/Supabase) for the Users/Alerts/Logs/Signals tables as user volume grows.
- Per-user delivery for signal and whale alerts (currently broadcast to one shared chat).
- Batch/rate-limit CoinGecko calls in the alert-checking loop instead of one call per alert per tick.
- Add automated tests around the Code nodes (signal scoring, guardrail filter, alert condition matching).
- Surface individual node failures (not just workflow-level errors) into the `Logs` sheet.

## License

MIT — see [LICENSE](./LICENSE).

---

**Arya Azizi** — AI & ML engineer · [aryahub.ir](https://aryahub.ir) · [GitHub](https://github.com/AziziArya) — if this project is useful to you, a ⭐ helps others find it.
