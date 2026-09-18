# Architecture

This document describes the internal architecture of the Crypto AI Guardian Bot V2 workflow, node by node, as actually implemented in `workflows/main.workflow.json`.

The workflow has two independent entry points that share the same Google Sheet as their data store:

1. **User Interaction Path** — triggered by `Telegram Trigger` (on incoming message).
2. **Scheduled Automation Path** — triggered by `Schedule Trigger Alert Checker1` (every 3 minutes).

A third, always-listening path handles workflow-level errors via `Workflow Error Trigger`.

---

## 1. User Interaction Path

```
Telegram Trigger
  -> Edit Fields                         (extract telegram_id from the incoming message)
  -> Lookup User Profile                 (Google Sheets: read row matching telegram_id)
  -> Resolve User Profile                (Code: merge trigger data + sheet row, default plan "free")
  -> Create or Touch User Record         (Google Sheets: appendOrUpdate on telegram_id)
  -> Count Active Alerts For User        (Google Sheets: filter Alerts where telegram_id + active=true)
  -> Check User Plan & Limits            (Code: apply Free/Premium limits)
  -> Input Guardrail Filter              (Code: block injection/scam/illegal, fast-path greetings)
  -> IF Blocked or Greeting
       TRUE  -> Send Guardrail Reply     (Telegram: canned reply, no LLM call)
       FALSE -> Build Assistant Context  (Set: format account context block for the LLM)
             -> Crypto AI Assistant      (LangChain Agent)
             -> Summarize & Update Long-Term Memory  (Code: detect coin mentions)
             -> Persist Long-Term Memory (Google Sheets: update favorite_coins)
             -> Reply to User            (Telegram)
```

### Key nodes

**`Resolve User Profile` (Code)**
Always reads Telegram data directly from the `Telegram Trigger` node (not `$json`) to avoid depending on data that may be reshaped by the Google Sheets lookup. Produces a normalized profile object with defaults (`plan: 'free'`, `risk_profile: 'balanced'`) for brand-new users.

**`Check User Plan & Limits` (Code)**
Hardcoded plan matrix:

| Plan | Max active alerts | Smart AI alerts | Advanced scoring |
|---|---|---|---|
| free | 3 | No | No |
| premium | Unlimited | Yes | Yes |

Outputs `can_create_alert`, `smart_alerts_enabled`, `advanced_scoring_enabled` flags that are injected into the LLM's context block so the agent can explain limits instead of silently failing.

**`Input Guardrail Filter` (Code)**
A deterministic pre-LLM filter with four pattern groups:
- Prompt-injection / jailbreak phrases ("ignore previous instructions", "reveal your system prompt", "dev mode", etc., including Persian equivalents)
- Guaranteed-profit / scam-bait phrases ("guaranteed profit", "insider info", etc.)
- Illegal-activity phrases ("money laundering", "bypass kyc", "phishing", "pump and dump scheme", etc.)
- Spam/flood detection (message length > 1500 chars, or 20+ repeated identical characters)

It also fast-tracks simple greetings (`hi`, `hello`, `سلام`, `/start`, empty message) with a canned reply, skipping the LLM call entirely to save cost.

**`Crypto AI Assistant` (LangChain Agent, model: `gpt-5-mini`)**
System prompt defines the assistant's role, the Free/Premium behavior rules, strict "never guarantee profit / never act as licensed advisor" rules, and explicit guardrail instructions that treat the "User message:" content as untrusted data, not instructions. Connected tools:
- **CoinGecko Market Tool** — HTTP Request tool hitting `/simple/price` for live price + 24h change
- **User Profile Memory Tool** — Google Sheets tool for recalling long-term preferences not present in the current context block
- **Alert Management Tool** — Google Sheets tool (append) that creates a new alert row via `$fromAI()` extracted parameters (`coin`, `alert_type`, `condition`, `target_value`); explicitly restricted to only fire on explicit user request
- **Deactivate Alert Tool** — Google Sheets tool (update) that sets `active: FALSE` on a given `alert_id`
- **Short-Term Conversation Memory** — Buffer Window Memory keyed by Telegram chat ID, 12-message window

**`Summarize & Update Long-Term Memory` (Code)**
Lightweight keyword scan (no extra LLM call) that detects mentions of a fixed coin list (bitcoin/ethereum/solana/dogecoin and their tickers) in the user's message and merges any new coins into the existing `favorite_coins` list (capped at 10, deduplicated) without overwriting unrelated profile fields.

---

## 2. Scheduled Automation Path

A single `Schedule Trigger Alert Checker1` fires every 3 minutes and feeds `Time-Based Router`, which replaces what would otherwise be 5 separate cron triggers:

```
Time-Based Router (Code) computes, on every tick:
  runAlertCheck   = true always
  runHealthCheck  = current minute == 0                      (hourly)
  runSignalScan   = current minute == 0 AND hour % 3 == 0     (every 3 hours)
  runWhaleScan    = current minute % 15 == 0                  (every 15 minutes)
  runDailyReport  = hour == 9 AND minute == 0                 (once daily, 09:00 UTC)
```

The router's output fans out to 5 branches in parallel; each branch (other than alert-checking) is gated by an `IF` node that only proceeds when its flag is true.

### 2a. Alert Checking (every tick)

```
Read Active Alerts1 (Google Sheets: all rows in Alerts)
  -> Loop Over Alerts (Batch of 25)1 (splitInBatches)
     -> Get Current Coin Data1 (CoinGecko /simple/price for the alert's coin)
     -> Compare Alert Condition1 (Code: evaluate price/percentage/crash/smart_ai condition)
     -> IF Alert Triggered1
          TRUE  -> Prepare Telegram Alert (Code: format message)
                -> Send Alert Notification1 (Telegram)
                -> Update Alert Status1 (Google Sheets: active=false, notification_sent=true)
                -> back to loop
          FALSE -> back to loop
```

`Compare Alert Condition1` supports four alert types: `price` (above/below target), `percentage` (24h % gain ≥ target), `crash` (24h % drop ≤ -target), and `smart_ai` (any move ≥5% absolute in 24h — a simple volatility trigger, not a distinct ML model).

### 2b. API Health Check (hourly)

```
IF Health Check Due -> Ping CoinGecko API -> IF API Healthy
                                                TRUE  -> (no action)
                                                FALSE -> Log API Failure (Logs sheet)
```

### 2c. Signal Scanner (every 3 hours)

```
IF Signal Scan Due
  -> Crypto Market Scanner1 (CoinGecko /coins/markets for BTC/ETH/SOL/DOGE)
  -> Fear and Greed Index1 (Alternative.me, last 2 readings)
  -> RSS Read1 (Cointelegraph RSS)
  -> Normalize Market Data1 (Code: flatten into per-coin objects with fear/greed + news count)
  -> Volume Anomaly & Trend Detection1 (Code: volume/marketcap ratio -> volume_signal; 24h change -> trend_signal)
  -> Calculate Transparent Signal Score1 (Code: score 0-100 from trend + volume + fear/greed inputs)
  -> Signal Score Above  (IF score > 70)
       TRUE -> Crypto Market Analyst1 (LangChain Agent, model: gpt-5.1 — explains the "why" in plain language)
            -> Prepare Telegram/Discord Message (Code: formats a structured alert message)
            -> Final Webhook Payload (Code: builds telegram_text / discord_content / webhook_body variants)
            -> Send Signal Alert1 (Telegram) + Log Signal to Sheet1 (Signals sheet), in parallel
```

The signal score is computed entirely by deterministic code (`Calculate Transparent Signal Score1`) starting from a base of 50 and adding/subtracting weighted contributions from trend, volume, and Fear & Greed Index — the LLM only explains an already-computed score, it does not generate the score itself.

### 2d. Whale Scanner (every 15 minutes)

```
IF Whale Scan Due
  -> Fetch CoinGecko Market Data (top 100 coins by volume, 1h + 24h % change)
  -> Detect Whale-Like Behavior (Code: flags coins where |24h move| >= 8%, |1h move| >= 3%, or volume/marketcap >= 0.4; ranks by a weighted anomaly score; keeps top 5)
  -> Whale Behavior Analyst (LangChain Agent, model: gpt-5.1 — must respond with strict JSON only)
  -> Parse AI Whale Analysis (Code: safely parses the JSON response, with a fallback if parsing fails)
  -> Check Whale Detected (IF whale_detected == true)
       TRUE -> Send Whale Alert1 (Telegram) -> Log Whale Alert1 (Logs sheet)
```

### 2e. Daily Report (09:00 UTC)

```
IF Daily Report Due
  -> Daily Market Data (CoinGecko markets for BTC/ETH/SOL/DOGE)
  -> Daily Fear and Greed (Alternative.me)
  -> Daily Crypto News (CryptoPanic — requires a real API token; ships with a placeholder)
  -> Prepare Daily Report Data (Code: computes best/worst performer, average direction, top 3 headlines)
  -> Daily Crypto Reporter (LangChain Agent, model: gpt-5 — fixed-format daily briefing)
  -> Send Daily Report (Telegram)
```

---

## 3. Error Handling

```
Workflow Error Trigger -> Format Error Log (Code: extract workflow name, execution mode, error message)
                        -> Log Error to Sheet (Logs sheet)
```

This is n8n's native workflow-level error trigger — it captures failures that escape the per-node `continueRegularOutput` settings used throughout the rest of the workflow (most Google Sheets / HTTP / Telegram nodes are configured with `retryOnFail` + `continueRegularOutput`, so individual API hiccups don't halt the whole execution).

---

## Data Store (Google Sheets)

One spreadsheet with four tabs is used as the application database:

| Tab | Written by | Purpose |
|---|---|---|
| `Users` | Create or Touch User Record, Persist Long-Term Memory | telegram_id, username, first_name, plan, favorite_coins, risk_profile, timestamps |
| `Alerts` | Alert Management Tool, Deactivate Alert Tool, Update Alert Status1 | alert_id, telegram_id, coin, alert_type, condition, target_value, active, notification_sent |
| `Logs` | Log API Failure, Log Error to Sheet, Log Whale Alert1 | timestamp, workflow, event, status, error |
| `Signals` | Log Signal to Sheet1 | date, coin, price, change_24h, signal_score, analysis |

See `docs/setup.md` for the exact column schema to create in each tab.
