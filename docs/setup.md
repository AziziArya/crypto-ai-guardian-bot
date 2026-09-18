# Setup Guide

Step-by-step instructions to get `workflows/main.workflow.json` running on your own n8n instance.

## 1. Prerequisites

- A running n8n instance (self-hosted or n8n Cloud), version supporting `@n8n/n8n-nodes-langchain` (Agent, Chat Model, Memory Buffer Window nodes) and Google Sheets node v4.5+.
- A Telegram bot token (create one via [@BotFather](https://t.me/BotFather)).
- A Google account with access to Google Sheets + OAuth2 API enabled.
- An OpenAI API key.
- (Optional, for the daily report's news section) A [CryptoPanic](https://cryptopanic.com/developers/api/) API token.

## 2. Create the Google Sheet

Create one new Google Sheet with **four tabs**, using these exact tab names and columns:

### `Users`
| telegram_id | username | first_name | plan | created_at | last_activity | favorite_coins | risk_profile |
|---|---|---|---|---|---|---|---|

### `Alerts`
| alert_id | telegram_id | coin | alert_type | condition | target_value | created_at | last_checked | triggered_at | active | notification_sent |
|---|---|---|---|---|---|---|---|---|---|---|

### `Logs`
| timestamp | workflow | event | status | error |
|---|---|---|---|---|

### `Signals`
| date | coin | price | change_24h | signal_score | analysis |
|---|---|---|---|---|---|

Copy the spreadsheet's ID from its URL:
`https://docs.google.com/spreadsheets/d/<THIS_PART_IS_YOUR_SHEET_ID>/edit`

## 3. Import the workflow

In n8n: **Workflows → Import from File** → select `workflows/main.workflow.json`.

The import will show every node type is valid but credentials will be unlinked (since the JSON only contains placeholder credential IDs). This is expected.

## 4. Create and attach credentials

In n8n, create three credentials (Settings → Credentials → Add Credential):

1. **Telegram API** — paste your bot token from BotFather.
2. **Google Sheets OAuth2 API** — complete the OAuth flow for your Google account.
3. **OpenAI API** — paste your OpenAI API key.

Then, in the imported workflow, open each node that references a credential (they'll show a warning icon) and select the credential you just created:

- All `n8n-nodes-base.telegram*` nodes → your Telegram credential
- All `n8n-nodes-base.googleSheets*` nodes → your Google Sheets credential
- All `@n8n/n8n-nodes-langchain.lmChatOpenAi` nodes → your OpenAI credential

## 5. Replace placeholder values

Search the imported workflow for these placeholders and replace them:

| Placeholder | Where | Replace with |
|---|---|---|
| `YOUR_GOOGLE_SHEET_ID` | `documentId.value` on every Google Sheets node | Your spreadsheet ID from step 2 |
| `YOUR_TELEGRAM_CHAT_ID` | `chatId` field on `Send Daily Report`, `Send Signal Alert1`, `Send Whale Alert1` | The chat/group ID that should receive broadcast alerts (get this by messaging your bot and checking `message.chat.id` in an execution, or by adding the bot to a group and checking the group's negative chat ID) |
| `PLACEHOLDER_NEWS_API_KEY` | `Daily Crypto News` node, `auth_token` query parameter | Your CryptoPanic API token |

> Note: user-facing alert notifications (`Send Alert Notification1`, `Reply to User`, `Send Guardrail Reply`) already use `{{ $json.telegram_id }}` / the live trigger's chat ID dynamically — you do **not** need to hardcode anything there.

## 6. Choose your LLM models

The workflow references specific OpenAI model names in its Chat Model nodes (`gpt-5-mini` for the assistant, `gpt-5` for the daily reporter, `gpt-5.1` for the signal/whale analysts). Adjust these to whatever models your OpenAI account has access to, in each `lmChatOpenAi` node's `model` parameter.

## 7. Activate

Toggle the workflow to **Active**. This starts:
- The `Telegram Trigger` (webhook-based, listens for messages immediately)
- The `Schedule Trigger Alert Checker1` (cron, every 3 minutes)

## 8. Verify

- Send `/start` or "hi" to your bot — you should get the canned greeting reply without an LLM call.
- Ask a real question ("what's the price of bitcoin?") — you should get an AI response using live CoinGecko data.
- Ask to create an alert ("alert me if BTC drops below 50000") — check the `Alerts` tab for a new row.
- Wait for the next scheduled tick and check n8n's execution log to confirm the Time-Based Router branches are firing on schedule.

## Troubleshooting

- **Google Sheets nodes fail immediately**: double-check `YOUR_GOOGLE_SHEET_ID` was replaced in every node (there are many Google Sheets nodes across both paths).
- **No response from the bot**: confirm the Telegram credential is valid and the bot's webhook is reachable (n8n Cloud handles this automatically; self-hosted instances need a public HTTPS URL).
- **Daily report has no news**: the CryptoPanic token wasn't set — the node will fail gracefully (`continueRegularOutput`) and the report will just omit headlines.
- **AI Agent nodes error out**: verify the OpenAI credential and that the selected model name is available on your account.
