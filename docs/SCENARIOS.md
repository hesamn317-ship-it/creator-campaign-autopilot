# SCENARIOS.md

Each of the three scenarios, and each router branch inside it, is documented with the same five headings. "Owner" is the person responsible for the scenario. Times are IST.

Switching anything off always means the same two steps: toggle the scenario OFF in Make, and set `dry_run` to `TRUE` in the `Campaign` tab. Alerts to the owner (missed deadline, reply, milestone, behind target, errors, weekly report) are not creator messages, so `dry_run` does not suppress them; toggling the scenario OFF does.

Terms used below:
- **Active creator**: status `accepted` or `onboarded` (accepted the campaign, has not posted).
- **days_left**: days from today to the creator's `deadline`, rounded up.
- **Posts live**: creators whose status is `posted`, `in_review`, `changes_requested` or `approved`.

---

## Scenario 1: ENGAGEMENT

Scenario trigger: scheduled. It is on-demand right now to save credits; set it to daily at 09:00 for normal use. It reads the `Campaign` row first, then splits into a daily route (branches a and b) and a weekly route (branch c).

### Branch (a): Reminder sender

#### Trigger
Every run of Scenario 1, for each active creator row.

#### What it does
Sends reminder 1 when `days_left` is 0 to 5 and `reminder_count` is 0. Sends reminder 2 when `days_left` is 0 to 2, `reminder_count` is 1 and `last_reminder_at` is not today, so a creator never gets two reminders on one day. It checks the Data Store key `creator|reminder_n` first and skips if it exists. It fills the placeholders in the `Templates` wording (`reminder_1`, `reminder_2`). In live mode it emails the creator, logs the send, writes the Data Store key, then updates `last_reminder_at` and `reminder_count`. In dry-run mode it only logs "DRY_RUN: would send ..." and changes nothing.

#### Inputs and outputs
Inputs: `Creators` (status, deadline, email, reminder_count, last_reminder_at), `Campaign` (brand, hashtags, disclosure, dry_run), `Templates`, Data Store.
Outputs: Gmail message to the creator's address, `Message_Log` row, `Creators` columns `last_reminder_at` and `reminder_count`, a Data Store key. Failures go to `Error_Log`.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Toggle Scenario 1 OFF, set `Campaign.dry_run` to `TRUE`.

### Branch (b): Reply and missed-deadline alerts

This branch has two routes that run side by side.

#### Trigger
Every run of Scenario 1. Route b1 fires for active creators whose `days_left` is below 0. Route b2 fires for any creator whose `reply_received` cell is not empty (the reply is simulated by typing a reply id into that cell).

#### What it does
Route b1 emails me a missed-deadline alert once per creator (Data Store key `creator|missed`). In live mode it also sends the `deadline_missed` template to the creator, sets the creator's status to `missed_deadline` and logs the message. In dry-run mode it logs what it would send and leaves the status alone.
Route b2 emails me once per distinct reply (Data Store key `creator|reply|reply id`). Typing a new reply id alerts again, repeating the same id does not.

#### Inputs and outputs
Inputs: `Creators` (status, deadline, reply_received, email), `Templates`, `Campaign.dry_run`, Data Store.
Outputs: alert emails to me, creator email (live only), `Creators.status`, `Message_Log` row, Data Store keys.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Toggle Scenario 1 OFF, set `Campaign.dry_run` to `TRUE`.

### Branch (c): Weekly report

#### Trigger
Every run of Scenario 1, but only when today's weekday equals `Campaign.report_day` (default Monday). On any other day the branch stops at its filter and costs nothing.

#### What it does
Reads all creators and the two log tabs, counts messages logged, failures logged, replies, creators by status, response rate (creators past `invited`), on track versus at risk or overdue, and posts live against the weekly target. Emails a short HTML summary to me.

#### Inputs and outputs
Inputs: `Creators`, `Message_Log`, `Error_Log`, `Campaign`.
Outputs: one email to me. If a log tab cannot be read, the error is logged and the report is skipped for that run.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Toggle Scenario 1 OFF, set `Campaign.dry_run` to `TRUE`. To silence only the weekly report, set `report_day` to a value that never matches, such as `Never`.

---

## Scenario 2: AD PIPELINE

Scenario trigger: scheduled or run on demand. It is a single linear flow with no router. It reads the 3 oldest unprocessed rows of `Posts_Feed`, so schedule it daily or run it manually. At 3 credits per idle run, a 15 minute schedule would use about 288 credits a day.

### Whole flow: detect, score, draft

#### Trigger
Each run, for rows in `Posts_Feed` whose `processed` column is not `DONE`.

#### What it does
Skips rows with an empty caption. Checks the Data Store key `post|post_id` so a post is never scored twice. Looks up the creator. Skips creators whose status is `changes_requested`, because Scenario 3 re-scores those. Sends the caption and the campaign brief to the AI model, which must return strict JSON: score 0 to 100, brand mention, hashtags, disclosure and tone checks, issues and a suggestion. The scenario validates the score, and caps it at 70 if the required disclosure is missing from the caption. It then writes `post_url`, `ad_score`, `issues`, a draft feedback message built from the `feedback` template and `feedback_status = pending approval` onto the creator, sets the status to `in_review`, logs the draft, writes the Data Store key and marks the feed row `DONE`. If the AI call fails or returns an invalid score, the creator is flagged `scoring failed - manual review`, I am alerted and the feed row stays unprocessed so the next run retries it. It never sends feedback.

#### Inputs and outputs
Inputs: `Posts_Feed`, `Creators`, `Campaign` (brief, hashtags, disclosure), `Templates`, Data Store, AI provider connection.
Outputs: updated `Creators` row, `Message_Log` row, Data Store key, `Posts_Feed.processed`. Failures go to `Error_Log` and an alert email.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Toggle Scenario 2 OFF, set `Campaign.dry_run` to `TRUE`. This scenario never emails creators, so `dry_run` does not change its behavior; toggling it OFF is what stops it.

---

## Scenario 3: APPROVAL AND REPORTING

Scenario trigger: manual. Only 2 scenarios can be active on the Free plan, so this one stays inactive and is started with "Run once". `Campaign.run_mode` chooses what a run does: `all`, `approval`, `dashboard` or `alerts`.

### Branch (a1): Send approved feedback

#### Trigger
A run with `run_mode` of `all` or `approval`, for creators with status `in_review` and `feedback_status = approved` (I set that cell by hand after reading the draft).

#### What it does
Checks the Data Store key for this creator, score and post so feedback is sent once. Builds the subject from the `feedback` template. In live mode it emails the `draft_feedback` text to the creator, sets `feedback_status` to `sent`, sets the status to `approved` if the score is at least `Campaign.pass_score` (85) or `changes_requested` otherwise, logs it and writes the Data Store key. In dry-run mode it only logs "DRY_RUN: would send ..." and changes nothing.

#### Inputs and outputs
Inputs: `Creators`, `Templates`, `Campaign` (dry_run, pass_score), Data Store.
Outputs: creator email (live only), `Creators` status and `feedback_status`, `Message_Log` row, Data Store key.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Leave Scenario 3 OFF (its normal state) and set `Campaign.dry_run` to `TRUE`.

### Branch (a2): Track the fix

#### Trigger
The same run as (a1), for creators with status `changes_requested` and `feedback_status = sent`.

#### What it does
Looks in `Posts_Feed` for a new unprocessed post by that creator. If there is one with a caption that has not been scored, it re-scores it with the same AI prompt and guard as Scenario 2, writes the new post link, score, issues and a fresh draft, and closes the loop: status `approved` and `feedback_status = approved` when the score reaches `pass_score`, otherwise status stays `changes_requested` and `feedback_status` becomes `pending approval` for another round of my approval. It logs a `fix_check` line, writes the Data Store key and marks the feed row `DONE`. It does not send anything.

#### Inputs and outputs
Inputs: `Creators`, `Posts_Feed`, `Campaign`, `Templates`, Data Store, AI provider connection.
Outputs: updated `Creators` row, `Message_Log` row, Data Store key, `Posts_Feed.processed`.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Leave Scenario 3 OFF and set `Campaign.dry_run` to `TRUE`. This branch does not send messages, so only the scenario toggle stops it.

### Branch (b): Dashboard summary

#### Trigger
A run with `run_mode` of `all` or `dashboard`.

#### What it does
Reads all creators and writes one snapshot row (row 2) to the `Dashboard` tab: time, creators by status, posts live, weekly target, percent posted, overdue count, dry_run state and posted count. The average ad score is a Sheet formula in the same tab, so it is always current. The tab is ready to connect to Looker Studio.

#### Inputs and outputs
Inputs: `Creators`, `Campaign`.
Outputs: `Dashboard` row 2.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Leave Scenario 3 OFF and set `Campaign.dry_run` to `TRUE`. The dashboard only writes to the Sheet, so only the scenario toggle stops it.

### Branch (c): Milestone and behind-target alerts

This branch has two routes.

#### Trigger
A run with `run_mode` of `all` or `alerts`.

#### What it does
Route c1 works out the percent of creators who have posted and rounds it down to 25, 50, 75 or 100. It emails me once per milestone (Data Store key `milestone|N`). Route c2 emails me when posts live are below `Campaign.weekly_target`, at most once per day (Data Store key `behind|date`).

#### Inputs and outputs
Inputs: `Creators`, `Campaign` (weekly_target, deadline), Data Store.
Outputs: alert emails to me, Data Store keys.

#### Owner
Hossein (project owner).

#### How to switch it off (toggle the scenario OFF and set dry_run to true)
Leave Scenario 3 OFF and set `Campaign.dry_run` to `TRUE`. These are owner alerts, so `dry_run` does not silence them; the scenario toggle does.
