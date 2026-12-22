# SCALING.md

Production scaling blueprint for Creator Campaign Autopilot. This document covers two architectural decisions for live business environments: decoupling the consolidated workflows into independent, event driven services for 24/7 operation, and evaluating self hosted LLM inference against managed cloud APIs.

## 1. Decoupling Into Independent Production Services

The baseline deployment consolidates multiple operational jobs into three scenarios coordinated by routers, filters, and a `run_mode` switch. In a production environment with higher creator volume and strict SLAs, each job should run as an independent scenario with its own schedule, execution history, and error budget.

| Consolidated Baseline | Decoupled Production Service | Operational Advantage |
|---|---|---|
| Scenario 1, branch (a) reminders | **Reminders** (scheduled daily) | Dedicated schedule and isolated run history |
| Scenario 1, branch (b) missed deadline and replies | **Alerts** (scheduled every 15 minutes, plus inbound reply webhook) | Replies surface in minutes instead of waiting for a daily cycle |
| Scenario 1, branch (c) weekly report gated by `report_day` | **Weekly Report** (scheduled weekly) | Eliminates weekday gate checks and unnecessary creator reads on non report days |
| Scenario 2 ad pipeline reading `Posts_Feed` | **Ad Pipeline** (triggered by Apify webhook on scrape completion) | Processes live posts immediately with zero idle polling cost |
| Scenario 3, branch (a1) send approved feedback | **Approval Sender** (triggered by `feedback_status` change, or Slack/Telegram approval action) | Dispatches approved feedback within seconds without manual runs in Make |
| Scenario 3, branch (a2) track revision | **Fix Tracker** (scheduled hourly) | Decouples revision verification from approval dispatch |
| Scenario 3, branch (b) dashboard | **Dashboard** (scheduled hourly) | Keeps reporting views continuously fresh for Looker Studio |
| Scenario 3, branch (c) alerts | **Milestones & Behind Target** (scheduled daily) | Lightweight, isolated daily status monitoring |

Decoupling removes the `run_mode` and `report_day` control switches and eliminates manual trigger steps for approvals. Faults in one job no longer obscure execution logs or delay unrelated workflows.

### Infrastructure Scaling Considerations

* **Event Driven Ingestion:** Polling triggers consume operations even when no new records exist (for example, an idle Ad Pipeline check consumes 3 operations, totaling roughly 288 daily operations on a 15 minute schedule). Moving ingestion and replies to webhooks removes idle overhead.
* **CRM Write Throughput:** Google Sheets enforces per minute write limits per user. When managing hundreds of active creators, batch updates or migrate the CRM layer to a relational database.
* **Data Store Retention:** Deduplication keys are small individually but accumulate across campaigns. Implement a retention job to prune keys for completed campaigns.
* **Multi Campaign Isolation:** Add a `campaign_id` column across all CRM tabs and prefix every Data Store deduplication key with `campaign_id` to prevent cross campaign collisions.
* **Observability and Error Capture:** Capture full runtime error strings inside `Error_Log` or route failure payloads to a centralized monitoring tool so incidents can be triaged without inspecting individual execution histories.

## 2. LLM Infrastructure: Self Hosted Model vs. Managed Cloud API

The scoring step currently runs inside Make's AI agent module (Scenario 2 module 6 and Scenario 3 module 32) using a strict JSON output schema. Because downstream steps depend only on `score`, `issues`, `suggestion`, and the compliance check flags, the inference backend can be swapped without modifying business logic.

### Technical and Commercial Trade Offs

| Dimension | Self Hosted Model (Ollama) | Managed Cloud API / Built In Agent |
|---|---|---|
| **Reliability & Uptime** | Depends on host availability, power, and tunnel health | Managed 24/7 availability with provider SLAs |
| **Latency & Throughput** | Slower inference on modest hardware; requires higher HTTP timeouts | Lower latency and higher concurrent throughput |
| **Data Privacy & Compliance** | Post captions remain inside internal infrastructure, though the exposed tunnel must be secured | Prompts and captions leave the organization boundary and are governed by vendor terms |
| **Maintenance Overhead** | Team manages model pulls, hardware, reverse proxy/tunnel, and access tokens | Zero infrastructure maintenance beyond API credential management |
| **Output Consistency** | Smaller local models are less consistent on strict JSON and nuanced scoring | Stronger instruction following and scoring consistency |

Choose a **managed cloud API** when low latency, minimal ops maintenance, and 24/7 availability are top priorities. Choose a **self hosted model** when strict data residency requirements prohibit sending campaign content to third party LLM vendors and internal infrastructure can be maintained continuously.

### Self Hosted Integration Pattern (Ollama)

#### Required Components

1. **Inference Host:** A dedicated host or internal server running Ollama with an instruction tuned model reliable at structured JSON output (for example, an 8B instruct model pulled via `ollama pull <model>`).
2. **Secured Tunnel:** A reverse proxy or tunnel (such as Cloudflare Tunnel or ngrok) forwarding HTTPS traffic to `http://localhost:11434`. Enforce an access token header check at the proxy or tunnel edge so the endpoint is never publicly open.
3. **HTTP Request Module:** Replace the AI agent module with Make's HTTP "Make a request" module.

#### HTTP Module Configuration

* **URL:** `https://<your-tunnel-host>/api/chat`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json` plus your proxy access token header
* **Body type:** Raw, JSON
* **Parse response:** Yes
* **Timeout:** Raise above default to accommodate local inference times (Make supports up to 300 seconds)

Request payload (the `format` schema enforces structured JSON output):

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
