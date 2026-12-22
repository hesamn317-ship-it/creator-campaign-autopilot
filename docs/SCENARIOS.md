# SCENARIOS.md

This file documents all three scenarios and every router branch inside them. Each section uses the same five headings: Trigger, What it does, Inputs and outputs, Owner, and How to switch it off. All times are IST.

To stop any scenario completely, do both steps: toggle the scenario OFF in Make and set `dry_run` to `TRUE` in the `Campaign` tab. Owner alerts (missed deadline, reply, milestone, behind target, errors, and weekly report) are internal notifications, so `dry_run` does not block them. Turning the scenario OFF stops them.

Terms used below:
* **Active creator:** Status `accepted` or `onboarded` (accepted the campaign, has not posted yet).
* **days_left:** Days from today to the creator's `deadline`, rounded up.
* **Posts live:** Creators with status `posted`, `in_review`, `changes_requested`, or `approved`.

## Overview

| Scenario | Branch | Trigger | Purpose |
|---|---|---|---|
| 1. Engagement | (a) Reminder sender | Daily (or on demand) | Sends 5 day and 2 day deadline reminders |
| 1. Engagement | (b) Reply and missed deadline alerts | Daily (or on demand) | Flags overdue creators and new replies |
| 1. Engagement | (c) Weekly report | Weekly on `Campaign.report_day` | Emails summary metrics to the campaign owner |
| 2. Ad Pipeline | Single linear flow | Daily or on demand | Detects new posts, scores them with AI, drafts feedback |
| 3. Approval and Reporting | (a1) Send approved feedback | `run_mode`: `all` or `approval` | Sends human approved feedback drafts |
| 3. Approval and Reporting | (a2) Track the fix | `run_mode`: `all` or `approval` | Re scores revised posts and closes the loop |
| 3. Approval and Reporting | (b) Dashboard summary | `run_mode`: `all` or `dashboard` | Writes snapshot row to `Dashboard` tab |
| 3. Approval and Reporting | (c) Milestone and behind target alerts | `run_mode`: `all` or `alerts` | Alerts owner on posting milestones and target gaps |

---

## Scenario 1: ENGAGEMENT

Trigger: Scheduled daily at 09:00 IST (also supports on demand runs). Reads the `Campaign` row first, then splits into a daily route (branches a and b) and a weekly route (branch c).

### Branch (a): Reminder sender

#### Trigger
Every run of Scenario 1, for each active creator row.

#### What it does
* Sends reminder 1 when `days_left` is 0 to 5 and `reminder_count` is 0.
* Sends reminder 2 when `days_left` is 0 to 2, `reminder_count` is 1, and `last_reminder_at` is not today, so a creator never gets two reminders on one day.
* Checks the Data Store key `creator|reminder_n` first and skips if it already exists.
* Fills placeholders from the `Templates` tab (`reminder_1`, `reminder_2`).
* **Live mode:** Emails the creator, logs the send, writes the Data Store key, then updates `last_reminder_at` and `reminder_count`.
* **Dry run mode:** Logs `DRY_RUN: would send ...` and makes no changes.

#### Inputs and outputs
* **Inputs:** `Creators` (status, deadline, email, reminder_count, last_reminder_at), `Campaign` (brand, hashtags, disclosure, dry_run), `Templates`, Data Store.
* **Outputs:** Gmail message to the creator, `Message_Log` row, `Creators` columns `last_reminder_at` and `reminder_count`, Data Store key. Failures log to `Error_Log`.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 1 OFF and set `Campaign.dry_run` to `TRUE`.

### Branch (b): Reply and missed deadline alerts

Two routes run side by side inside this branch.

#### Trigger
Every run of Scenario 1. Route b1 fires for active creators where `days_left` is below 0. Route b2 fires for any creator whose `reply_received` cell is not empty.

#### What it does
* **Route b1 (missed deadline):** Emails the campaign owner once per creator (Data Store key `creator|missed`). In live mode, it also sends the `deadline_missed` template to the creator, sets status to `missed_deadline`, and logs the message. In dry run mode, it logs what it would send and leaves the status unchanged.
* **Route b2 (reply alert):** Emails the campaign owner once per distinct reply ID (Data Store key `creator|reply|reply id`). A new reply ID alerts again; a repeated ID is skipped.

#### Inputs and outputs
* **Inputs:** `Creators` (status, deadline, reply_received, email), `Templates`, `Campaign.dry_run`, Data Store.
* **Outputs:** Alert emails to the campaign owner, creator email (live mode only), `Creators.status`, `Message_Log` row, Data Store keys.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 1 OFF and set `Campaign.dry_run` to `TRUE`.

### Branch (c): Weekly report

#### Trigger
Every run of Scenario 1, only when today's weekday matches `Campaign.report_day` (default Monday). On all other days the branch stops at its filter.

#### What it does
Reads all creators and both log tabs, then counts logged messages, logged failures, replies, creators by status, response rate (creators past `invited`), on track versus at risk or overdue, and posts live against the weekly target. Emails a short HTML summary to the campaign owner.

#### Inputs and outputs
* **Inputs:** `Creators`, `Message_Log`, `Error_Log`, `Campaign`.
* **Outputs:** One summary email to the campaign owner. If a log tab fails to load, the error is logged and the report is skipped for that run.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 1 OFF and set `Campaign.dry_run` to `TRUE`. To disable only the weekly report without stopping Scenario 1, set `report_day` to a value that never matches, such as `Never`.

---

## Scenario 2: AD PIPELINE

Trigger: Scheduled daily or run on demand. Single linear flow with no router. Reads the 3 oldest unprocessed rows of `Posts_Feed` per run. (Avoid frequent empty polling on `Posts_Feed`; use webhook ingestion when connected to live scraping.)

### Whole flow: detect, score, draft

#### Trigger
Each run, for rows in `Posts_Feed` where `processed` is not `DONE`.

#### What it does
* Skips rows with an empty caption.
* Checks the Data Store key `post|post_id` so no post is scored twice.
* Looks up the creator and skips any creator with status `changes_requested` (Scenario 3 handles re scoring for those).
* Sends the caption and campaign brief to the AI model, which returns strict JSON: score (0 to 100), brand mention, hashtags, disclosure and tone checks, issues, and a suggestion.
* Validates the score and caps it at 70 if the required disclosure is missing from the caption.
* Writes `post_url`, `ad_score`, `issues`, a draft message from the `feedback` template, and `feedback_status = pending approval` to the creator row.
* Sets creator status to `in_review`, logs the draft, writes the Data Store key, and marks the feed row `DONE`.
* **On AI failure or invalid score:** Flags `feedback_status` as `scoring failed - manual review`, alerts the campaign owner, and leaves the feed row unprocessed so the next run retries it.
* Never sends feedback to creators.

#### Inputs and outputs
* **Inputs:** `Posts_Feed`, `Creators`, `Campaign` (brief, hashtags, disclosure), `Templates`, Data Store, AI provider connection.
* **Outputs:** Updated `Creators` row, `Message_Log` row, Data Store key, `Posts_Feed.processed`. Failures write to `Error_Log` and send an owner alert email.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 2 OFF and set `Campaign.dry_run` to `TRUE`. This scenario never emails creators, so `dry_run` does not stop it; toggling the scenario OFF does.

---

## Scenario 3: APPROVAL AND REPORTING

Trigger: On demand or scheduled. `Campaign.run_mode` controls which branches execute: `all`, `approval`, `dashboard`, or `alerts`.

### Branch (a1): Send approved feedback

#### Trigger
A run with `run_mode` set to `all` or `approval`, for creators with status `in_review` and `feedback_status = approved` (updated manually after reviewing the draft).

#### What it does
* Checks the Data Store key for the creator, score, and post so feedback is only sent once.
* Builds the email subject from the `feedback` template.
* **Live mode:** Emails `draft_feedback` to the creator, sets `feedback_status` to `sent`, updates status to `approved` if the score meets `Campaign.pass_score` (85) or `changes_requested` otherwise, logs the send, and writes the Data Store key.
* **Dry run mode:** Logs `DRY_RUN: would send ...` and makes no changes.

#### Inputs and outputs
* **Inputs:** `Creators`, `Templates`, `Campaign` (dry_run, pass_score), Data Store.
* **Outputs:** Creator email (live mode only), `Creators` status and `feedback_status`, `Message_Log` row, Data Store key.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 3 OFF and set `Campaign.dry_run` to `TRUE`.

### Branch (a2): Track the fix

#### Trigger
The same run as (a1), for creators with status `changes_requested` and `feedback_status = sent`.

#### What it does
* Looks in `Posts_Feed` for a new unprocessed post from that creator.
* If a post with an unscored caption is found, re scores it using the same AI prompt and 70 point disclosure cap as Scenario 2.
* Writes the new post URL, score, issues, and a fresh draft to the creator row.
* If the score reaches `pass_score`, sets status to `approved` and `feedback_status` to `approved`. Otherwise keeps status as `changes_requested` and sets `feedback_status` to `pending approval` for another manual review.
* Logs a `fix_check` entry, writes the Data Store key, and marks the feed row `DONE`. Does not send emails.

#### Inputs and outputs
* **Inputs:** `Creators`, `Posts_Feed`, `Campaign`, `Templates`, Data Store, AI provider connection.
* **Outputs:** Updated `Creators` row, `Message_Log` row, Data Store key, `Posts_Feed.processed`.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 3 OFF and set `Campaign.dry_run` to `TRUE`. Because this branch does not send emails, only toggling the scenario OFF stops it.

### Branch (b): Dashboard summary

#### Trigger
A run with `run_mode` set to `all` or `dashboard`.

#### What it does
Reads all creators and writes one snapshot row (row 2) to the `Dashboard` tab: timestamp, creators by status, posts live, weekly target, percent posted, overdue count, `dry_run` state, and posted count. Average ad score is calculated by a Sheet formula in the same tab. Ready to connect to Looker Studio.

#### Inputs and outputs
* **Inputs:** `Creators`, `Campaign`.
* **Outputs:** `Dashboard` row 2.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 3 OFF and set `Campaign.dry_run` to `TRUE`. This branch only writes to the Sheet, so only toggling the scenario OFF stops it.

### Branch (c): Milestone and behind target alerts

Two routes run inside this branch.

#### Trigger
A run with `run_mode` set to `all` or `alerts`.

#### What it does
* **Route c1 (milestones):** Calculates the percentage of creators who have posted and rounds down to 25, 50, 75, or 100. Emails the campaign owner once per milestone (Data Store key `milestone|N`).
* **Route c2 (behind target):** Emails the campaign owner when posts live fall below `Campaign.weekly_target`, at most once per day (Data Store key `behind|date`).

#### Inputs and outputs
* **Inputs:** `Creators`, `Campaign` (weekly_target, deadline), Data Store.
* **Outputs:** Alert emails to the campaign owner, Data Store keys.

#### Owner
Campaign Owner.

#### How to switch it off
Toggle Scenario 3 OFF and set `Campaign.dry_run` to `TRUE`. These are internal owner alerts, so `dry_run` does not block them; toggling the scenario OFF does.
