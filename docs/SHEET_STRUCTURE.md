# SHEET_STRUCTURE.md

The CRM is one Google Sheet with 7 tabs. Column letters matter: the scenarios address columns by position, so do not insert, delete or reorder columns.

## Creators (columns A to Q)

One row per creator, 20 fictional creators. Emails are plus-addresses of one test inbox.

| Col | Name | Meaning |
|---|---|---|
| A | id | `CR-001` to `CR-020` |
| B | name | Fictional name |
| C | handle | Social handle |
| D | platform | Instagram, TikTok, YouTube Shorts and so on |
| E | email | Test address, never a real creator |
| F | status | See statuses below |
| G | invited_at | Date invited |
| H | accepted_at | Date accepted |
| I | deadline | Post deadline, `YYYY-MM-DD` |
| J | last_reminder_at | Date of the last reminder sent |
| K | reminder_count | Reminders sent so far (0, 1, 2) |
| L | post_url | Link to the submitted post |
| M | ad_score | AI score, 0 to 100 |
| N | feedback_status | See feedback statuses below |
| O | issues | Issues the AI found, separated by ` \| ` |
| P | draft_feedback | Feedback message drafted from the template |
| Q | reply_received | Reply id typed in to simulate a creator reply (empty if none) |

**Statuses (column F):** `invited`, `accepted`, `onboarded`, `posted`, `in_review`, `changes_requested`, `approved`, `missed_deadline`.

**Feedback statuses (column N):**
- `pending approval`: the AI wrote a draft, waiting for me.
- `approved`: I approved the draft, Scenario 3 will send it. (Creators whose ad is already approved also carry `approved`; Scenario 3 only acts when the status is `in_review`.)
- `sent`: the feedback was emailed and a fixed post is awaited.
- `scoring failed - manual review`: the AI step failed or returned an invalid score.

## Campaign (columns A to J, one data row)

| Col | Name | Meaning |
|---|---|---|
| A | brand | Brand name, used in templates |
| B | brief_text | The creative brief the AI scores against |
| C | required_hashtags | Space separated hashtags |
| D | required_disclosure | Disclosure text, for example `#ad` |
| E | weekly_target | Target number of posts live |
| F | deadline | Campaign deadline |
| G | dry_run | `TRUE` logs messages instead of sending them and changes no creator state |
| H | pass_score | Score at or above which an ad is approved (85) |
| I | run_mode | `all`, `approval`, `dashboard` or `alerts`: which branch of Scenario 3 runs |
| J | report_day | Weekday of the weekly report, default `Monday` |

## Templates (columns A to D)

| Col | Name | Meaning |
|---|---|---|
| A | template_key | `invite`, `onboarding`, `reminder_1`, `reminder_2`, `deadline_missed`, `feedback` |
| B | subject | Email subject |
| C | body | Email body |
| D | notes | When the template is used |

Placeholders are written in square brackets and replaced by the scenarios: `[name]`, `[handle]`, `[platform]`, `[brand]`, `[deadline]`, `[required_hashtags]`, `[required_disclosure]`, and for feedback also `[post_url]`, `[ad_score]`, `[issues]`, `[draft_feedback]`.

## Message_Log (columns A to D)

| Col | Name | Meaning |
|---|---|---|
| A | timestamp | When the scenario wrote the line |
| B | creator | `id (name)` |
| C | template_used | Template key, or `fix_check` for a re-score |
| D | result | `SENT to ...`, `DRY_RUN: would send ...`, or a note about a draft or re-score |

## Error_Log (columns A to E)

| Col | Name | Meaning |
|---|---|---|
| A | scenario | Which scenario failed |
| B | module | Module and, where useful, the creator |
| C | error | Error text (blank for most handled errors, see FAILURES.md) |
| D | timestamp | When it failed |
| E | fix_applied | What the error route did, for example "skipped, retries next run" |

## Posts_Feed (columns A to F)

The simulated post feed that stands in for a scraper. Add a row to simulate a new post.

| Col | Name | Meaning |
|---|---|---|
| A | post_id | Unique id such as `PST-004` |
| B | creator_id | Must match an id in `Creators` |
| C | post_url | Link to the post |
| D | caption | Post caption, must not be empty |
| E | posted_at | Posting date |
| F | processed | Empty until handled, then `DONE` |

## Dashboard (columns A to P, header plus one snapshot row)

Row 2 is overwritten on each dashboard run. Column M is a Sheet formula, not written by Make.

| Col | Name | Meaning |
|---|---|---|
| A | updated_at | Time of the snapshot |
| B | total_creators | Number of creators |
| C | invited | Creators with status invited |
| D | accepted | Creators with status accepted |
| E | onboarded | Creators with status onboarded |
| F | in_review | Creators with status in_review |
| G | changes_requested | Creators with status changes_requested |
| H | approved | Creators with status approved |
| I | missed_deadline | Creators with status missed_deadline |
| J | posts_live | Creators who have posted |
| K | weekly_target | Copied from `Campaign` |
| L | pct_posted | Percent of creators who have posted |
| M | avg_ad_score | Formula: average of `Creators` column M |
| N | overdue | Active creators past their deadline |
| O | dry_run | Mode at snapshot time |
| P | posted | Creators with status `posted` |

## Make Data Store (outside the Sheet)

`Creator_Autopilot_State` holds the duplicate-prevention keys. Key patterns:
- `creator|reminder_1`, `creator|reminder_2`: a reminder was sent.
- `creator|missed`: a missed-deadline alert was handled.
- `creator|reply|reply id`: a reply was alerted.
- `post|post_id`: a post was scored.
- `fb|creator|score|post_url`: approved feedback was sent.
- `milestone|N` and `behind|date`: an owner alert was sent.

To rerun a demo from scratch, delete the relevant keys in Make (Data stores) and reset the matching Sheet cells.
