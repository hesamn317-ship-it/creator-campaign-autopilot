# SCALING.md

Two questions: how would this change on a paid Make plan, and how would the AI step run on a local model instead of Make's built-in agent.

## 1. Splitting into separate scenarios on a paid plan

The Free plan allows two active scenarios and a 15 minute minimum interval, so the project packs several jobs into three scenarios and uses routers, filters and a `run_mode` switch to keep them apart. With a paid plan those workarounds go away and each job becomes its own scenario.

| Today (Free plan) | On a paid plan | Why it is better |
|---|---|---|
| Scenario 1, branch (a) reminders | **Reminders**, scheduled daily | Own schedule and history |
| Scenario 1, branch (b) missed deadline and replies | **Alerts**, scheduled every 15 minutes, with a webhook for real replies instead of the typed `reply_received` cell | Replies are noticed in minutes, not on the next daily run |
| Scenario 1, branch (c) weekly report, gated by `report_day` | **Weekly report**, scheduled weekly | The weekday filter and the 20 creator read on other days disappear |
| Scenario 2 ad pipeline, reads `Posts_Feed` | **Ad pipeline**, started by an Apify webhook when a scrape finishes (or a scheduled Apify run), then the same scoring flow | Real posts instead of the simulated feed, and no polling cost when nothing is new |
| Scenario 3, branch (a1) send approved feedback | **Approval sender**, started by a change to `feedback_status`, or by a Telegram or Slack approve button | Approval is sent in seconds and the owner never opens Make |
| Scenario 3, branch (a2) track the fix | **Fix tracker**, hourly | Runs independently of approvals |
| Scenario 3, branch (b) dashboard | **Dashboard**, hourly | Always fresh for Looker Studio |
| Scenario 3, branch (c) alerts | **Milestones and behind-target**, daily | Cheap and isolated |

What this removes: the `run_mode` and `report_day` settings, the manual "Run once" for approvals, and the need to keep one scenario inactive. Each scenario gets its own error budget and execution history, so one failing job no longer hides in a shared log.

What I would also change at scale, regardless of plan:
- **Credits.** Every scheduled run costs at least the reads at the top. The Ad Pipeline costs 3 credits when idle, so a 15 minute schedule is about 288 credits a day. Trigger by event (webhook) rather than by polling.
- **Sheet API limits.** Google Sheets limits writes per minute per user. For hundreds of creators, batch writes or move the CRM to a database.
- **Data Store size.** The Free plan data store is 1 MB. Dedup keys are small, but they accumulate: prune keys for finished campaigns.
- **More than one campaign.** Add a `campaign_id` column to every tab and prefix the Data Store keys with it.
- **Error text.** The `Error_Log` error column is blank for handled errors in this build; on a larger system I would capture the error text properly or send errors to a monitoring tool.

## 2. Swapping the LLM step for a local Ollama model

Today the scoring step is Make's built-in AI agent module with a fixed JSON output structure, used in Scenario 2 (module 6) and Scenario 3 (module 32). The same step can call a model on your own machine through an HTTP request. The rest of the scenario does not change, because it only reads five values from the result: `score`, `issues`, `suggestion` and the three check flags.

### Pieces you need

1. **Ollama running locally** with a model that follows JSON instructions well, for example an 8B instruct model. Pull it with `ollama pull <model>`.
2. **A tunnel** so Make's cloud can reach your machine: for example a Cloudflare Tunnel or ngrok pointing at `http://localhost:11434`. Put an access token in front of it (a header check at the tunnel or a small reverse proxy). Without that, anyone with the URL can use your model.
3. **An HTTP "Make a request" module** replacing the AI agent module.

### The HTTP module

- URL: `https://<your-tunnel-host>/api/chat`
- Method: POST
- Headers: `Content-Type: application/json` and your access token header
- Body type: Raw, JSON
- Parse response: yes
- Timeout: raise it above the default, because local models can take longer than the default wait (Make allows up to 300 seconds; the Free plan stops a scenario run at 5 minutes in total)

Request body (the `format` field makes Ollama return JSON that matches the structure):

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
    { "role": "system", "content": "<the same scoring instructions used today>" },
    { "role": "user", "content": "BRAND: ...\nBRIEF: ...\nREQUIRED HASHTAGS: ...\nREQUIRED DISCLOSURE: ...\nPOST CAPTION:\n..." }
  ]
}
```

The reply carries the answer as a JSON string in `message.content`. Add one "Parse JSON" step after the HTTP module, then point the existing validation (`final_score`, `valid`, `issues`, `suggestion`) at the parsed fields instead of `jsonResponse`. Everything downstream, including the cap at 70 when the disclosure is missing and the "scoring failed, manual review" path, keeps working.

### Things to watch

- **Availability.** The laptop and the tunnel must be on. The existing error route handles an unreachable model the same way as any AI failure: it logs, alerts, flags the creator for manual review and retries on the next run.
- **Latency and quality.** A small local model is slower and less consistent than a hosted one. Keep the temperature at 0, keep the validity check, and compare a few scores against the hosted model before trusting it.
- **Privacy.** A local model keeps captions on your machine, but the tunnel is an internet-facing door, so protect it.
- **Hosted alternative through HTTP.** The same HTTP module can call any hosted API that offers a free tier. Free tiers and their limits change, so check the provider's current terms before relying on one.
