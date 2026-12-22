# SCALING.md

This document covers two things: how to split this system into separate scenarios for a live business setup, and how to swap the AI step from Make's built in agent to a local Ollama model.

## 1. Splitting into separate scenarios

Right now, several jobs sit inside three scenarios using routers, filters, and a `run_mode` switch. In a live company setup with more creators and faster turnaround needs, each job should be its own scenario.

| Current setup | Production setup | Why split it |
|---|---|---|
| Scenario 1, branch (a) reminders | **Reminders** (daily) | Runs on its own schedule with its own logs |
| Scenario 1, branch (b) missed deadlines and replies | **Alerts** (every 15 minutes, plus a webhook for replies) | Replies show up in minutes instead of waiting for a daily run |
| Scenario 1, branch (c) weekly report using `report_day` | **Weekly Report** (weekly) | Removes the weekday check and extra reads on other days |
| Scenario 2 ad pipeline reading `Posts_Feed` | **Ad Pipeline** (triggered by an Apify webhook when a scrape finishes) | Processes live posts right away with no empty polling runs |
| Scenario 3, branch (a1) send approved feedback | **Approval Sender** (triggered when `feedback_status` changes, or via a Slack/Telegram button) | Sends feedback in seconds without someone opening Make |
| Scenario 3, branch (a2) track the fix | **Fix Tracker** (hourly) | Checks revised posts on its own schedule |
| Scenario 3, branch (b) dashboard | **Dashboard** (hourly) | Keeps numbers current for Looker Studio |
| Scenario 3, branch (c) alerts | **Milestones and Behind Target** (daily) | Simple, isolated daily checks |

Splitting these out removes `run_mode`, `report_day`, and manual runs for approvals. Each job gets its own run history, so one failing task does not clutter or slow down the rest.

### Other changes for larger campaigns

* **Use webhooks instead of polling:** Scheduled checks burn operations even when nothing is new. An empty Ad Pipeline run uses 3 operations, which adds up to about 288 a day if run every 15 minutes. Webhooks only run when new data arrives.
* **Batch Sheet writes:** Google Sheets limits writes per minute per user. With hundreds of creators, batch updates or move the CRM to a database.
* **Clean up old keys:** Data Store keys are small, but they build up over time. Delete keys for finished campaigns.
* **Support multiple campaigns:** Add a `campaign_id` column to each tab and put it at the start of every Data Store key so campaigns never overlap.
* **Capture full error text:** The `Error_Log` error column is blank for handled errors right now. On a bigger setup, capture the actual error message or send alerts to a logging tool.

## 2. Running the AI step on a local model vs. a cloud API

The scoring step currently uses Make's built in AI agent (Scenario 2 module 6 and Scenario 3 module 32) and returns a fixed JSON structure. Downstream steps only read `score`, `issues`, `suggestion`, and the check flags, so you can swap the model without changing the rest of the workflow.

### Trade offs: local model vs. paid cloud API

| Area | Local model (Ollama) | Paid cloud API / built in agent |
|---|---|---|
| **Uptime** | Only works while your server and tunnel are online | Runs 24/7 with provider uptime |
| **Speed** | Slower on standard hardware; needs longer timeouts | Fast responses and handles multiple posts at once |
| **Privacy** | Captions stay on your machine, as long as the tunnel is locked down | Captions are sent to an outside provider under their terms |
| **Upkeep** | You manage updates, hardware, the tunnel, and access tokens | Only need to manage an API key |
| **Output quality** | Smaller local models can slip on strict JSON or scoring | More consistent at following JSON rules |

Use a paid cloud API when you want 24/7 uptime, fast runs, and low maintenance. Use a local model when company rules prevent sending post data to outside vendors and you have a machine that stays on.

### How to wire up local Ollama

#### What you need

1. **Ollama on an always on machine:** Install Ollama and pull a model that follows JSON instructions well (for example, an 8B instruct model with `ollama pull <model>`).
2. **A secured tunnel:** Use Cloudflare Tunnel or ngrok to point HTTPS traffic to `http://localhost:11434`. Put an access token header in front of it so strangers cannot hit your endpoint.
3. **An HTTP module:** Swap the AI agent module for Make's HTTP "Make a request" module.

#### HTTP module settings

* **URL:** `https://<your-tunnel-host>/api/chat`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json` and your access token header
* **Body type:** Raw, JSON
* **Parse response:** Yes
* **Timeout:** Raise it above the default because local models take longer to reply (Make allows up to 300 seconds)

Request body (the `format` block forces Ollama to return matching JSON):

```json
{
  "model": "<your-model>",
  "stream": false,
  "options": { "temperature": 0 },
  "format": {
    "type": "object",
    "properties": {
      "score": { "type": "number" },
      "brand_mention": { "type": "boolean" },
      "hashtags_ok": { "type": "boolean" },
      "disclosure_ok": { "type": "boolean" },
      "tone_ok": { "type": "boolean" },
      "issues": { "type": "string" },
      "suggestion": { "type": "string" }
    },
    "required": ["score", "brand_mention", "hashtags_ok", "disclosure_ok", "tone_ok", "issues", "suggestion"]
  },
  "messages": [
    { "role": "system", "content": "<existing scoring instructions>" },
    { "role": "user", "content": "BRAND: ...\nBRIEF: ...\nREQUIRED HASHTAGS: ...\nREQUIRED DISCLOSURE: ...\nPOST CAPTION:\n..." }
  ]
}
