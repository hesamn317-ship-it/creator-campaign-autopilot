# SHEET_STRUCTURE.md

The CRM is a single Google Sheet with 7 tabs. Column letters matter because the Make scenarios reference columns by position. Do not insert, delete, or reorder columns.

## Creators (columns A to Q)

One row per creator. The bundled sheet includes 20 sample creator rows routed to an internal test inbox for safe validation.

| Col | Name | Meaning |
|---|---|---|
| A | id | Unique creator ID (for example `CR-001` to `CR-020`) |
| B | name | Creator name |
| C | handle | Social handle |
| D | platform | Instagram, TikTok, YouTube Shorts, and similar |
| E | email | Creator email address (test address in sample data) |
| F | status | Current workflow status (see list below) |
| G | invited_at | Date invited |
| H | accepted_at | Date accepted |
| I | deadline | Post deadline (`YYYY-MM-DD`) |
| J | last_reminder_at | Date of the last reminder sent |
| K | reminder_count | Reminders sent so far (0, 1, 2) |
| L | post_url | Link to the submitted post |
| M | ad_score | AI score from 0 to 100 |
| N | feedback_status | Current approval state (see list below) |
| O | issues | Issues flagged by AI, separated by ` \| ` |
| P | draft_feedback | Feedback message built from the template |
| Q | reply_received | Latest reply ID (empty if none; can be entered manually in testing or filled by a reply webhook) |

**Statuses (column F):** `invited`, `accepted`, `onboarded`, `posted`, `in_review`, `changes_requested`, `approved`, `missed_deadline`.

**Feedback statuses (column N):**
* `pending approval`: The AI wrote a draft and is waiting for the campaign owner.
* `approved`: The campaign owner approved the draft and Scenario 3 will send it. (Creators whose ad is already approved also carry `approved`; Scenario 3 only sends when status is `in_review`.)
* `sent`: Feedback was emailed and a revised post is pending.
* `scoring failed - manual review`: The AI step failed or returned an invalid score.

## Campaign (columns A to J, one data row)

| Col | Name | Meaning |
|---|---|---|
| A | brand | Brand name used in templates |
| B | brief_text | Creative brief the AI scores posts against |
| C | required_hashtags | Space separated required hashtags |
| D | required_disclosure | Required disclosure text, for example `#ad` |
| E | weekly_target | Target number of posts live |
| F | deadline | Campaign deadline |
| G | dry_run | `TRUE` logs outbound messages instead of sending them and leaves creator rows unchanged |
| H | pass_score | Minimum score required to approve an ad (85) |
| I | run_mode | `all`, `approval`, `dashboard`, or `alerts`: selects which branch of Scenario 3 runs |
| J | report_day | Weekday for the weekly report (default `Monday`) |

## Templates (columns A to D)

| Col | Name | Meaning |
|---|---|---|
| A | template_key | `invite`, `onboarding`, `reminder_1`, `reminder_2`, `deadline_missed`, `feedback` |
| B | subject | Email subject |
| C | body | Email body |
| D | notes | When the template is used |

Placeholders use square brackets and are replaced by the scenarios: `[name]`, `[handle]`, `[platform]`, `[brand]`, `[deadline]`, `[required_hashtags]`, `[required_disclosure]`, and for feedback also `[post_url]`, `[ad_score]`, `[issues]`, `[draft_feedback]`.

## Message_Log (columns A to D)

| Col | Name | Meaning |
|---|---|---|
| A | timestamp | Time the scenario wrote the row |
| B | creator | `id (name)` |
| C | template_used | Template key, or `fix_check` for a re score |
| D | result | `SENT to ...`, `DRY_RUN: would send ...`, or a draft/re score note |

## Error_Log (columns A to E)

| Col | Name | Meaning |
|---|---|---|
| A | scenario | Scenario where the error happened |
| B | module | Module name and, when relevant, the creator |
| C | error | Error text (blank for most handled errors; see `FAILURES.md`) |
| D | timestamp | Time the error happened |
| E | fix_applied | Action taken by the error route, for example "skipped, retries next run" |

## Posts_Feed (columns A to F)

Staging tab for incoming creator posts. Add a row to test a new post, or populate it from a scraper integration.

| Col | Name | Meaning |
|---|---|---|
| A | post_id | Unique ID such as `PST-004` |
| B | creator_id | Must match an ID in `Creators` |
| C | post_url | Link to the post |
| D | caption | Post caption (must not be empty) |
| E | posted_at | Posting date |
| F | processed | Empty until handled, then `DONE` |

## Dashboard (columns A to P, header plus one snapshot row)

Row 2 is overwritten on each dashboard run. Column M is a Sheet formula and is not written by Make.

| Col | Name | Meaning |
|---|---|---|
| A | updated_at | Time of the snapshot |
| B | total_creators | Total number of creators |
| C | invited | Creators with status `invited` |
| D | accepted | Creators with status `accepted` |
| E | onboarded | Creators with status `onboarded` |
| F | in_review | Creators with status `in_review` |
| G | changes_requested | Creators with status `changes_requested` |
| H | approved | Creators with status `approved` |
| I | missed_deadline | Creators with status `missed_deadline` |
| J | posts_live | Creators who have posted |
| K | weekly_target | Copied from `Campaign` |
| L | pct_posted | Percent of creators who have posted |
| M | avg_ad_score | Formula: average of `Creators` column M |
| N | overdue | Active creators past their deadline |
| O | dry_run | `dry_run` state at snapshot time |
| P | posted | Creators with status `posted` |

## Make Data Store (outside the Sheet)

`Creator_Autopilot_State` stores duplicate prevention keys outside the Sheet:
* `creator|reminder_1`, `creator|reminder_2`: reminder sent.
* `creator|missed`: missed deadline alert handled.
* `creator|reply|reply id`: reply alert sent.
* `post|post_id`: post scored.
* `fb|creator|score|post_url`: approved feedback sent.
* `milestone|N` and `behind|date`: owner alert sent.

To reset state for a clean test run, delete the relevant keys in Make (Data stores) and reset the matching Sheet cells.
