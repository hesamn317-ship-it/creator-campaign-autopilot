# Creator Campaign Autopilot

A 24/7 automation system that runs creator marketing campaigns from initial invite to approved ad, using Make.com and a Google Sheet as the CRM.

The repo includes a sample dataset (LumaDesk, 20 sample creators) and a `dry_run` switch so you can test the full workflow without emailing anyone or changing creator rows.

> Demo video: Link to be added
> Sample CRM Sheet (view only): <[paste the link here](https://docs.google.com/spreadsheets/d/1i2iW3PdxbtjiopoP-lzPWcoCfIgKlshIcU3S9ei1sBs/edit?usp=sharing)>

## What it does

* **Keeps creators moving:** Sends reminders 5 days and 2 days before the deadline, flags missed deadlines, and alerts the campaign owner when a creator replies.
* **Reviews ads with AI:** Scores each new post against the campaign brief (brand mention, hashtags, `#ad` disclosure, tone), logs the score and issues in the Sheet, and drafts feedback. It never sends feedback on its own.
* **Keeps a human in the loop:** Feedback is only sent after the owner marks `feedback_status` as `approved`. When the creator posts again, the new post is re scored and marked approved or needing changes.
* **Reports progress:** Updates a `Dashboard` tab, sends milestone and behind target alerts, and emails a weekly summary.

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

  S1[1. ENGAGEMENT<br/>reminders, reply and missed deadline alerts, weekly report]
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
  S3 -->|re score, close loop| C
  S3 --> D
  S3 <--> DS
  CP -.controls.-> S1
  CP -.controls.-> S2
  CP -.controls.-> S3
