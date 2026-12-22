# DEMO_SCRIPT.md

A 2 to 3 minute walkthrough that follows one creator, **Julian Mercer (CR-012)**, from reminder to approved ad. Record the screen with the Sheet and Make side by side. Total cost of the demo is roughly 90 to 130 Make credits, so do it after a monthly reset.

## What the demo does and does not show

Creators accept the campaign outside the system (the `invite` and `onboarding` templates exist in the `Templates` tab, but no scenario sends them in this proof of concept). The demo therefore starts with Julian already accepted.

## Before you record (reset, about 3 minutes)

1. In `Creators`, row 13 (CR-012): status `accepted`, `deadline` 4 days from today, clear `last_reminder_at`, `reminder_count` (set 0), `post_url`, `ad_score`, `feedback_status`, `issues`, `draft_feedback`.
2. In Make, open the data store `Creator_Autopilot_State` and delete any keys that start with `CR-012` or equal `post|PST-012` and `post|PST-013`.
3. Clear Julian's earlier rows in `Posts_Feed` or use new post ids as below.
4. Set `Campaign`: `dry_run` TRUE, `run_mode` `all`, `pass_score` 85.
5. Have your test inbox open in another tab.

## Script

### 0:00 to 0:20. The idea

Show the Sheet tabs. Say: "This is a campaign autopilot built on the Make Free plan. One Google Sheet is the CRM, three Make scenarios do the work, and a safety switch called dry_run decides whether anything is actually sent." Point at `Campaign`: brand LumaDesk, `dry_run` TRUE.

### 0:20 to 0:50. A reminder, safely

Show Julian's row: accepted, deadline in 4 days. Run Scenario 1 once. Show `Message_Log`: a line starting `DRY_RUN: would send` for Julian with the reminder subject, and note the creator row did not change. Say: "In dry run it only logs what it would do."
Set `dry_run` to FALSE and run Scenario 1 again. Show the email arriving in the test inbox, `reminder_count` now 1, and a second run sending nothing. Say: "A data store key stops duplicates."
Set `dry_run` back to TRUE.

### 0:50 to 1:20. The post arrives and the AI reviews it

Add a row to `Posts_Feed`: `PST-012`, `CR-012`, a link, and a caption that mentions LumaDesk but leaves out `#ad`, `processed` empty. Run Scenario 2 once.
Show Julian's row: status `in_review`, score at most 70, issues listing the missing disclosure, a drafted feedback message, `feedback_status` = `pending approval`. Say: "The AI returns strict JSON, I validate it, and a guard caps the score if the disclosure is missing. It only drafts, it never sends."

### 1:20 to 1:50. Human approval

Read the draft aloud. Change `feedback_status` to `approved`. In Make, open Scenario 3 and click "Run once" (it stays inactive because the Free plan allows two active scenarios). Set `run_mode` to `approval` first to save credits.
Show: in dry run the log says it would send. Set `dry_run` to FALSE, run again, and show the email in the inbox. Julian's `feedback_status` is now `sent` and the status `changes_requested`. Set `dry_run` back to TRUE.

### 1:50 to 2:20. The fix is checked

Add `PST-013` to `Posts_Feed` for `CR-012` with a corrected caption: LumaDesk, all three hashtags, `#ad`, natural tone. Run Scenario 3 once more.
Show Julian's row: new score, status `approved` if the score reaches 85, and a `fix_check` line in `Message_Log`. Say: "The loop closes automatically. If the score were still below 85 he would stay in changes requested and a fresh draft would wait for my approval."

### 2:20 to 2:45. Dashboard and the honest part

Set `run_mode` to `dashboard` and run Scenario 3. Show the `Dashboard` tab: creators by status, posts live against the weekly target, average score, overdue creators. Then open `docs/FAILURES.md` and say: "I break-tested it. The most useful find was that my duplicate check was silently doing nothing because I read the wrong field name. That is documented with how I noticed it and how I verified the fix."

## Talking points if there is time

- Everything is fake data and emails only go to plus-addresses of one test inbox.
- Error routes: one bad address fails alone, gets logged and alerted, and the other creators still go out.
- Credit awareness: an idle Ad Pipeline run costs 3 credits, so it runs daily or on demand, not every 15 minutes.
