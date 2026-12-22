# FAILURES.md

Reliability log for Creator Campaign Autopilot. Every entry uses the same four fields: what broke, how I noticed, what I changed, how I verified the fix. Times are IST (the timezone of the Make account). All emails in these tests went to plus-addresses of my own test inbox, never to anyone else.

Where the evidence lives: Make execution history (retained 7 days on the Free plan), the `Error_Log` and `Message_Log` tabs of the CRM Sheet, and the Data Store `Creator_Autopilot_State`.

Summary: 11 entries. 7 were found and fixed, 2 were deliberate tests that passed without a change, 1 is a known limit I could not fix, and 1 is an open issue with a workaround.

---

## 1. The duplicate check never blocked anything

**What broke.** All three scenarios ask the Data Store whether a record already exists ("have I already sent this reminder, alert or feedback?") and continue only if the answer is false. I referenced the answer as `exists`. The module actually returns `exist`. The reference was empty, an empty value passed the "equals false" filter, and every run behaved as if nothing had ever been sent.

**How I noticed.** I ran the alerts branch of Scenario 3 twice in a row with the campaign behind target. Both runs consumed exactly 11 operations, and the `milestone|25` record had its `updated_at` rewritten even though it already existed from the day before. Two sets of duplicate alert emails arrived. The identical operation count on two consecutive runs is what gave it away, because the second run should have been cheaper.

**What I changed.** Replaced `.exists` with `.exist` in every dedup filter: Scenario 1 (modules 20, 30, 40), Scenario 2 (module 4) and Scenario 3 (modules 12, 31, 46, 49).

**How I verified.** Re-ran Scenario 3 in alerts mode: 7 operations instead of 11, because the two alert emails and the two record writes were correctly skipped. In Scenario 1 I then set a new reply id on a creator: the first run alerted me once (9 operations) and the repeat run did not (7 operations).

---

## 2. A failed counter update caused repeated reminder emails

**What broke.** In the reminder branch, the step that increments `reminder_count` used `add(x; 1)`. In Make's formula language `add()` is an array function, not arithmetic, so the step failed with "'0' is not a valid array". The error handler ended that creator's route (the Ignore directive skips the rest of the route), which meant the dedup record that comes after it was never written. The email had already been sent, so the next run sent it again. Creator CR-004 received the first reminder three times (09:08, 09:11 and 09:19).

**How I noticed.** `Message_Log` showed the same reminder repeated for the same creator, `reminder_count` was still 0 right after a "SENT" line, the Data Store had no `CR-004|reminder_1` key, and `Error_Log` had "26 Update reminder_count" rows. The failing run's error text named the bad `add` call.

**What I changed.** Two changes. First, arithmetic now uses `+` with `parseNumber(...)`. Second, and more important, the dedup record is now written before the counter update, so a failure in the bookkeeping step can no longer cause a second send. The same ordering rule applies to every send, log, record, update sequence.

**How I verified.** After the change CR-004 shows `reminder_count` 1 and `last_reminder_at` set to the day of the send, the dedup key exists, and later runs sent nothing more to CR-004.

---

## 3. The weekly report crashed on a Google API call

**What broke.** The weekly report branch counts messages and failures by reading the `Message_Log` and `Error_Log` tabs through Make's "Make an API call" module. I gave it a path that started with `/v4/...`, which Make had already prefixed. Google answered with an HTML "Page not found" page, and Make surfaced that whole HTML document as the error.

**How I noticed.** The execution history for the Nov 16 04:04 run showed status Error with a wall of HTML and the module name `makeAPICall`.

**What I changed.** Corrected the path to the relative form (`/spreadsheets/<id>/values/<range>`), and added an error handler to both API-call modules so a failure in the report no longer takes the whole scenario down.

**How I verified.** The next run (04:07) finished with status Success. The weekly branch also only runs on the weekday set in `Campaign.report_day`, so I checked it on the configured day.

---

## 4. Invalid formulas and blueprint errors during the build

**What broke.** Two separate mistakes of mine: I used `and(...)` inside a formula (Make has no such function; conditions need nested `if` or filter groups), and one expression had a missing closing backtick.

**How I noticed.** The first was a clear runtime error: "Function 'and' not found". The second was worse: the scenario refused to start with "Scenario validation failed - 1 problem(s) found" and no further detail.

**What I changed.** Replaced `and()` with nested `if()`, fixed the typo, and from then on validated every module configuration before saving a blueprint.

**How I verified.** Both scenarios initialised and ran to Success on the next "Run once". Lesson recorded: an opaque validation error means look for malformed expressions first.

---

## 5. One creator with an invalid email address (deliberate test)

**What broke.** On purpose, I changed CR-010's email to `not-an-email` before a live run, to prove one bad record cannot stop the others.

**How I noticed.** Gmail rejected the send. `Error_Log` got a row, and I received an alert email.

**What I changed.** Nothing needed changing. The design already isolates the failure: the Gmail module has an error handler that logs, alerts me and ignores that one bundle, and because the send comes before any state is written, nothing is marked as sent.

**How I verified.** Over three consecutive runs (09:19, 14:12 and 14:14) CR-010 failed each time and was retried each time, while every other creator was processed normally. After I restored the address the retry path is ready to send on the next run.

**Known limit (not fixed).** The `Error_Log` "error" column is blank for these rows. In this setup the error handler could not read the error text, so the row says where and for whom it failed but not why. The reason is visible in Make's execution history. I did not find a working way to capture it in the handler.

---

## 6. Two reminders on the same day

**What broke.** Once a deadline is within 2 days, a creator who has had reminder 1 is immediately eligible for reminder 2, so both could go out on the same day in back-to-back runs.

**How I noticed.** While testing near a deadline, one creator's `reminder_count` jumped from 0 to 2 across consecutive runs on a single day, visible in `Message_Log`.

**What I changed.** Added a condition to the reminder 2 filter: `last_reminder_at` must not be today. Reminder 1 is unaffected.

**How I verified.** In the 14:14 run, CR-004 (already reminded earlier that day, still inside the window) was not sent a second reminder.

---

## 7. Hitting the Free plan credit limit

**What broke.** The Free plan gives 1,000 credits a month. Repeated full test runs used up the month: 961 of 1,000 were gone by Nov 17, and for a while I could not run anything.

**How I noticed.** I checked the organization usage before and after each stage. The credit meter reached 972, which also blocked the next test.

**What I changed.**
- Added `Campaign.run_mode` (`all`, `approval`, `dashboard`, `alerts`) so a test can run one branch of Scenario 3 instead of the whole thing.
- Measured real costs. An idle Ad Pipeline run is 3 operations. A single-branch Scenario 3 run is 7 to 11. A full Engagement run with sends is roughly 60.
- Chose not to put the Ad Pipeline on a 15 minute schedule: 3 operations every 15 minutes is about 288 credits a day, which empties the month in under 4 days. Daily or on-demand is the sensible setting on this plan.
- Tested only after the monthly reset, and used "Run once" instead of schedules.

**How I verified.** After the Nov 17 reset a full day of testing, including live sends and AI scoring, finished at about 217 of 1,000 credits.

---

## 8. AI scoring failure and malformed output

**What broke.** On Nov 17 at 10:09 the AI scoring step in the Ad Pipeline errored on a post.

**How I noticed.** `Error_Log` has the row ("6 AI agent scoring") and I got the alert email.

**What I changed.** The failure path is designed, not accidental: the error handler logs it, alerts me, flags the creator's `feedback_status` as `scoring failed - manual review`, and leaves the feed row unprocessed so the next run retries it. Separately, the model is forced to return a fixed JSON structure, the pipeline checks that the score is a number from 0 to 100 before using it (otherwise the creator is flagged for manual review instead of getting a draft), and a guard caps the score at 70 whenever the required disclosure is missing from the caption, whatever the model said.

**How I verified.** The retried posts were scored on the next run and the three simulated posts all have scores and drafts. I did not manage to force a malformed JSON reply from the model on demand, so the invalid-output branch is covered by the validity check and the flag, not by a captured failing run.

---

## 9. A creator replying twice (deliberate test)

**What broke.** Nothing. The question was whether a second reply would alert me again, and whether a repeat of the same reply would.

**How I noticed.** I set `reply_received` for CR-004 to `reply-001`, then to `reply-002`, and ran Engagement each time.

**What I changed.** Nothing. The dedup key includes the reply id (`creator|reply|id`), so each distinct reply alerts once.

**How I verified.** `reply-001` alerted once. `reply-002` alerted once (9 operations), and running again changed nothing (7 operations).

---

## 10. A scenario with nothing to process

**What broke.** Nothing. The Ad Pipeline sometimes finds no new posts.

**How I noticed.** Ran it with only unprocessable rows in the feed.

**What I changed.** Nothing.

**How I verified.** Status Success in 3 operations, no errors, no writes.

---

## 11. Posts with an empty caption or an unknown creator are skipped silently (open issue)

**What broke.** If a feed row has an empty caption, or names a creator id that is not in the CRM, the pipeline drops it without a trace. The row stays unprocessed and nothing is written to `Error_Log`.

**How I noticed.** I added one of each (`PST-009` for `CR-999`, `PST-010` with a blank caption) and ran the pipeline. Both were ignored and still unprocessed afterwards.

**What I changed.** Nothing in the scenario. For the test I marked those two rows DONE by hand to clear them.

**Why it matters.** The pipeline reads the 3 oldest unprocessed rows per run, so three such rows would block every valid post behind them.

**Workaround and proposed fix.** Until fixed, review the feed for rows that stay unprocessed for more than a run. The fix I would make is a branch that writes "SKIPPED: reason" to the feed row and to `Error_Log`, plus raising the read limit. I chose to document it rather than rebuild the scenario at the end of the project. **Status: open.**
