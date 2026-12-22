# Creator Campaign Autopilot

A small, reliable automation system that runs a creator marketing campaign from invitation to approved ad, built entirely on the **Make.com Free plan** with Google Sheets as the CRM. It is a proof of concept for an AI Operations Intern role in creator campaign management.

One fictional brand (LumaDesk), 20 fictional creators, three Make scenarios, one Google Sheet. Everything is fake data, and the system never emails anyone except my own test inbox.

> Demo video: _placeholder, link to be added_

## What it does

- **Keeps creators moving.** Sends the right reminder at the right time (5 days and 2 days before the deadline), flags missed deadlines, and tells me when a creator replies.
- **Reviews ads with AI.** Scores every new post against the campaign brief (brand mention, hashtags, `#ad` disclosure, tone), writes the score and issues into the CRM, and drafts feedback. It never sends that feedback itself.
- **Keeps a human in the loop.** I approve a draft by changing one cell. Only then is the feedback sent, and the fix is tracked: when the creator posts again, the new post is re-scored and the loop closes as approved or still needs changes.
- **Reports.** A dashboard tab, milestone alerts, behind-target alerts and a weekly summary email.

## Architecture

```mermaid
flowchart LR
  subgraph Sheet[Google Sheet CRM]
    C[Creators]
    CP[Campaign: dry_run, targets]
    T[Templates]
    PF[Posts_Feed]
    ML[Message_Log]
    EL[Error_Log]
    D[Dashboard]
  end
  DS[(Make Data Store: dedup and state flags)]

  S1[1. ENGAGEMENT<br/>reminders, reply and missed-deadline alerts, weekly report]
  S2[2. AD PIPELINE<br/>detect post, AI score, draft feedback]
  S3[3. APPROVAL AND REPORTING<br/>send approved feedback, track fix, dashboard, alerts]

  C --> S1
  T --> S1
  S1 --> ML
  S1 --> EL
  S1 <--> DS
  PF --> S2
  T --> S2
  S2 -->|score, issues, draft, pending approval| C
  S2 <--> DS
  C -->|owner sets feedback_status to approved| S3
  PF -->|fixed post| S3
  S3 -->|re-score, close loop| C
  S3 --> D
  S3 <--> DS
  CP -.controls.-> S1
  CP -.controls.-> S2
  CP -.controls.-> S3
```

## How it works

1. **Campaign switch.** The `Campaign` tab holds the brand brief, hashtags, disclosure, weekly target, `dry_run` and a few settings. With `dry_run = TRUE` the scenarios write what they would send to `Message_Log` instead of sending it, and change no creator state.
2. **Shared wording.** Every message pulls its subject and body from the `Templates` tab, so tone stays consistent across scenarios.
3. **No duplicates.** A Make Data Store holds a key for every reminder, alert, scored post and sent feedback. A scenario checks the key before acting and writes it before updating the Sheet.
4. **Errors are visible.** Key modules have an error route that writes to `Error_Log`, emails me, and carries on with the next creator.
5. **Draft, approve, send.** The AI step only ever produces a draft with `feedback_status = pending approval`.

## The three scenarios

| # | Scenario | Trigger | Router branches | Active on Free plan |
|---|---|---|---|---|
| 1 | Engagement | Scheduled (daily recommended) | Reminder sender, reply and missed-deadline alerts, weekly report | Yes |
| 2 | Ad Pipeline | Scheduled or run on demand | Single flow, no router | Yes |
| 3 | Approval and Reporting | Manual "Run once" | Send approved feedback and track the fix, dashboard summary, milestone and behind-target alerts | No (cap is 2 active) |

Details for every branch are in [docs/SCENARIOS.md](docs/SCENARIOS.md).

## Free plan limits I designed around

Checked on my account: 1,000 credits a month, 2 active scenarios, 15 minute minimum schedule interval, 1 data store of 1 MB, 5 minute maximum run time, 7 days of execution history. The Ad Pipeline costs 3 credits even when there is nothing to do, so it is not scheduled every 15 minutes. See [docs/SCALING.md](docs/SCALING.md).

## Setup notes

1. Create a Google Sheet with the tabs and columns in [docs/SHEET_STRUCTURE.md](docs/SHEET_STRUCTURE.md) and fill `Creators` with fake data.
2. In Make, create one data store (the Free plan allows one) and connect Google Sheets, Gmail and an AI provider connection.
3. Import the three files in [`blueprints/`](blueprints). Secrets and IDs are replaced by placeholders such as `<SPREADSHEET_ID>`, `<DATA_STORE_ID>` and `<GMAIL_CONNECTION>`. After import, select your own connections and replace the placeholders. The AI module needs its model and connection chosen again.
4. Keep `dry_run = TRUE` until you have checked `Message_Log`. Alerts to the owner are always emailed.
5. Use "Run once" for tests. Credits are tight: `Campaign.run_mode` (`all`, `approval`, `dashboard`, `alerts`) lets you run one branch of Scenario 3.

## Honest status

Working and tested: all branches in dry run, live sending and state changes, deduplication, the approval and re-score loop, the dashboard, both alerts, and error routes.

Known gaps:
- The error text column in `Error_Log` is blank for handled errors. The reason is in Make's execution history.
- A feed post with an empty caption or an unknown creator is skipped silently ([FAILURES.md](docs/FAILURES.md), entry 11).
- The post feed is a simulated tab, not live Apify scraping. The LLM step uses Make's built-in AI agent rather than an HTTP call to a free-tier API; [docs/SCALING.md](docs/SCALING.md) shows how to swap either.
- The blueprints are sanitized copies written from the scenario definitions I deployed, with the AI module's designer metadata trimmed. Make's own Export Blueprint is the canonical route if you want a byte-exact copy.
- Looker Studio is not connected; the `Dashboard` tab is Looker-ready.
- I could not open my Gmail in this environment, so the email wording was checked in `Message_Log`, not in the inbox.

## Documentation

- [docs/SCENARIOS.md](docs/SCENARIOS.md): trigger, behavior, inputs and outputs, owner and switch-off for every scenario and branch
- [docs/FAILURES.md](docs/FAILURES.md): what broke, how I noticed, what I changed, how I verified
- [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md): 2 to 3 minute walkthrough of one creator from invite to approved ad
- [docs/SHEET_STRUCTURE.md](docs/SHEET_STRUCTURE.md): every tab and column
- [docs/SCALING.md](docs/SCALING.md): splitting on a paid plan and swapping the LLM for local Ollama
