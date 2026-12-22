# Creator Campaign Autopilot

An end to end, 24/7 automation system that manages creator marketing campaigns from initial invitation through AI assisted ad review, human approval, revision tracking, and executive reporting. Orchestrated with **Make.com** and a centralized **Google Sheets CRM**.

The repository ships with a sanitized reference dataset (**LumaDesk**, 20 sample creators) and a built in `dry_run` safety switch so teams can validate the full workflow without sending external emails or mutating creator records.

> **Demo walkthrough:** Link to be added

## Operational Impact

* **Automated Creator Follow Up:** Sends timed reminders (5 days and 2 days prior to deadline), flags missed deadlines, and alerts the campaign owner when a creator replies.
* **AI Assisted Content QA:** Evaluates every new post against the campaign brief (brand mention, required hashtags, `#ad` disclosure, and tone), logs scores and compliance issues to the CRM, and drafts revision feedback. It never sends unapproved feedback externally.
* **Human in the Loop Approval:** Outbound feedback requires explicit approval via a single CRM status update (`feedback_status = approved`). Subsequent posts are automatically re-scored to close the revision loop as approved or requiring further edits.
* **Continuous Reporting & Alerts:** Maintains a Looker ready `Dashboard` tab, fires milestone and behind target alerts, and delivers a weekly summary email.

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
  DS[(Make Data Store: dedup & state flags)]

  S1[1. ENGAGEMENT<br/>reminders, reply & missed deadline alerts, weekly report]
  S2[2. AD PIPELINE<br/>detect post, AI score, draft feedback]
  S3[3. APPROVAL & REPORTING<br/>send approved feedback, track fix, dashboard, alerts]

  C --> S1
  T --> S1
  S1 --> ML
  S1 --> EL
  S1 <--> DS
  PF --> S2
  T --> S2
  S2 -->|score, issues, draft, pending approval| C
  S2 <--> DS
  C -->|campaign owner sets feedback_status to approved| S3
  PF -->|revised post| S3
  S3 -->|re score, close loop| C
  S3 --> D
  S3 <--> DS
  CP -.controls.-> S1
  CP -.controls.-> S2
  CP -.controls.-> S3
