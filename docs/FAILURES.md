# FAILURES.md

Reliability and incident log for Creator Campaign Autopilot. Every entry documents the issue, detection signal, root cause and change (or expected behavior for deliberate validation tests), and verification result. All timestamps are IST. Test notifications are routed exclusively to an isolated internal test inbox.

Evidence sources: Make execution history, the `Error_Log` and `Message_Log` tabs in the CRM Sheet, and the `Creator_Autopilot_State` Data Store.

## Incident Summary

| # | Area | Status | Summary |
|---|---|---|---|
| 1 | Deduplication | Resolved | Data Store lookup referenced `.exists` instead of `.exist`, bypassing duplicate guards |
| 2 | Reminders | Resolved | Invalid `add()` formula halted route before dedup write, causing repeat sends |
| 3 | Weekly Report | Resolved | Duplicate `/v4/` path prefix caused HTTP 404 HTML response from Google Sheets API |
| 4 | Formulas & Validation | Resolved | Unsupported `and()` function and missing closing backtick blocked execution |
| 5 | Invalid Email Isolation | Passed (Known Limit) | Bad recipient failed cleanly without halting batch; `Error_Log` text column blank |
| 6 | Reminder Cadence | Resolved | Eligible reminders could fire twice on the same day across back to back runs |
| 7 | Polling Efficiency | Resolved | Unscoped runs and frequent idle polling inflated operation volume |
| 8 | AI Scoring | Resolved | Transient scoring failure triggered retry and manual review flag |
| 9 | Reply Tracking | Passed | Distinct reply IDs alert once each; duplicate reply IDs are suppressed |
| 10 | Empty Feed Handling | Passed | Runs with no eligible posts exit cleanly with zero writes |
| 11 | Feed Input Validation | Open (Workaround) | Empty captions or unknown creator IDs are skipped silently and can stall the batch |

Summary: 11 entries total. 7 resolved, 3 validation checks passed without code changes (1 carrying a known logging limit), and 1 open issue with a documented workaround.

---

## 1. Deduplication check failed to block duplicate sends

**Status:** Resolved

**Issue.** All three scenarios query the Data Store to check whether a reminder, alert, or feedback record already exists and continue only when the result is false. The filter referenced `.exists`, whereas the module returns `.exist`. Because `.exists` evaluated as empty and passed the "equals false" check, every run behaved as if no prior record existed.

**Detection.** Running the alerts branch of Scenario 3 twice in a row with the campaign behind target consumed exactly 11 operations on both runs, rewrote `updated_at` on an existing `milestone|25` record, and sent duplicate alert emails. Identical operation counts across consecutive runs indicated the skip filter was not firing.

**Fix.** Replaced `.exists` with `.exist` across all deduplication filters: Scenario 1 (modules 20, 30, 40), Scenario 2 (module 4), and Scenario 3 (modules 12, 31, 46, 49).

**Verification.** Re running Scenario 3 in alerts mode dropped execution cost from 11 operations to 7, skipping both alert emails and both record writes. In Scenario 1, setting a new reply ID triggered a single alert (9 operations), and the immediate repeat run skipped it (7 operations).

---

## 2. Failed counter update triggered duplicate reminder emails

**Status:** Resolved

**Issue.** The reminder branch incremented `reminder_count` using `add(x; 1)`. In Make's formula language, `add()` operates on arrays rather than numbers, raising `'0' is not a valid array`. Because the Ignore error directive ended that creator's route immediately, the downstream deduplication record was never written even though the email had already been sent. Creator `CR-004` received reminder 1 three times (09:08, 09:11, and 09:19).

**Detection.** `Message_Log` recorded repeated reminder 1 entries for `CR-004`, `reminder_count` remained 0 after a `SENT` status, the `CR-004|reminder_1` Data Store key was missing, and `Error_Log` logged `26 Update reminder_count` failures naming the invalid `add` call.

**Fix.** Two changes were applied:
1. Replaced `add(x; 1)` with numeric addition using `+` and `parseNumber(...)`.
2. Reordered execution so the deduplication key is written **before** the counter update, ensuring a bookkeeping failure cannot cause a duplicate send. This sequence (send, log, record dedup key, update state) is enforced across all scenarios.

**Verification.** `CR-004` updated to `reminder_count` 1 with `last_reminder_at` populated, the dedup key persisted in the Data Store, and subsequent runs sent no duplicate reminders.

---

## 3. Weekly report crashed on Google Sheets API call

**Status:** Resolved

**Issue.** The weekly report branch reads `Message_Log` and `Error_Log` via Make's "Make an API call" module to count messages and errors. The configured path began with `/v4/...`, which Make already prefixes automatically. Google returned an HTML 404 page, crashing the module and surfacing the raw HTML as the error message.

**Detection.** Execution history for the Nov 16 04:04 run showed status Error with an HTML 404 body on module `makeAPICall`.

**Fix.** Updated the endpoint to the relative path (`/spreadsheets/<id>/values/<range>`) and attached error handlers to both API call modules so a reporting failure cannot halt the rest of Scenario 1.

**Verification.** The follow up run at 04:07 completed with status Success. The weekly branch executes only on the weekday configured in `Campaign.report_day` and was verified on that day.

---

## 4. Invalid formula syntax and blueprint validation failure

**Status:** Resolved

**Issue.** Two configuration defects occurred during buildout: using an unsupported `and(...)` function inside a formula (Make requires nested `if` expressions or filter groups), and omitting a closing backtick in one expression.

**Detection.** The first raised a clear runtime error (`Function 'and' not found`). The second blocked scenario startup with the opaque message `Scenario validation failed - 1 problem(s) found`.

**Fix.** Replaced `and()` with nested `if()` logic, closed the malformed backtick, and adopted pre save module validation before committing blueprint updates.

**Verification.** Both scenarios passed validation and completed successfully on the next run. Operational note: opaque validation errors typically indicate a malformed expression or unclosed delimiter.

---

## 5. Invalid recipient email isolation (deliberate test)

**Status:** Passed (Known Limit)

**Issue.** `CR-010`'s email was intentionally set to `not-an-email` prior to a live run to verify that a single malformed record cannot disrupt processing for valid creators.

**Detection.** Gmail rejected the send, `Error_Log` captured the failure row, and the campaign owner received an alert email.

**Design Behavior.** No code change was required. The Gmail module routes errors through a handler that logs the event, dispatches an alert, and ignores only the failing bundle. Because no state is written before a successful send, the creator remains eligible for retry.

**Verification.** Across three consecutive runs (09:19, 14:12, and 14:14), `CR-010` failed cleanly and retried each time while all other creators processed normally. Restoring the valid address re enabled delivery on the next run.

**Known Limit.** The `Error_Log` error text column remains blank for handled errors because the handler does not capture the raw error string in this configuration. The row identifies the failing module and creator, while the full reason remains accessible in Make execution history.

---

## 6. Same day duplicate reminder eligibility

**Status:** Resolved

**Issue.** Once a deadline fell within 2 days, a creator who had just received reminder 1 immediately met the eligibility criteria for reminder 2. Back to back runs on the same day could dispatch both reminders within minutes.

**Detection.** During deadline window testing, `reminder_count` jumped from 0 to 2 across consecutive same day runs, confirmed in `Message_Log`.

**Fix.** Added a date guard to the reminder 2 filter requiring `last_reminder_at` not to equal today. Reminder 1 remains unaffected.

**Verification.** In the 14:14 run, `CR-004` (already reminded earlier that day within the 2 day window) was correctly skipped for reminder 2.

---

## 7. Excessive operation volume from unscoped runs and idle polling

**Status:** Resolved

**Issue.** Running full multi branch workflows during targeted updates and polling the Ad Pipeline every 15 minutes generated unnecessary operation overhead when no new data existed.

**Detection.** Organization usage monitoring measured baseline operation consumption per execution: 3 operations for an idle Ad Pipeline run, 7 to 11 operations for a single branch Scenario 3 run, and approximately 60 operations for a full Engagement run with outbound sends. Polling the Ad Pipeline every 15 minutes consumes roughly 288 operations per day even when the feed is empty.

**Fix.**
1. Added `Campaign.run_mode` (`all`, `approval`, `dashboard`, `alerts`) to Scenario 3 so individual branches can execute or be tested independently.
2. Disabled 15 minute polling on the Ad Pipeline in favor of daily scheduled or on demand execution until live webhook ingestion is introduced.

**Verification.** Scoped execution and adjusted cadence reduced unnecessary operation burn while maintaining full end to end validation across live sends and AI scoring.

---

## 8. AI scoring failure and output validation

**Status:** Resolved

**Issue.** On Nov 17 at 10:09, the AI scoring step in the Ad Pipeline returned an error on a post.

**Detection.** `Error_Log` recorded row `6 AI agent scoring` and an alert email was dispatched to the campaign owner.

**Design Behavior.** The error handler logs the failure, alerts the owner, sets `feedback_status` to `scoring failed - manual review`, and leaves the feed row unprocessed for automatic retry on the next run. To prevent malformed responses from entering the CRM, the prompt enforces a fixed JSON schema, validates that the score is numeric between 0 and 100 (falling back to manual review otherwise), and applies a hard cap of 70 whenever the required `#ad` disclosure is missing from the caption.

**Verification.** Retried posts scored cleanly on the subsequent run, producing scores and drafted feedback for all three sample posts. Note: malformed JSON output could not be reproduced on demand from the model, so that fallback path is enforced by schema and range validation logic rather than a captured failing run.

---

## 9. Multiple distinct replies from one creator (deliberate test)

**Status:** Passed

**Issue.** Validation test to confirm whether a second distinct reply from the same creator triggers a new alert while a repeated reply ID is suppressed.

**Detection.** `reply_received` on `CR-004` was updated to `reply-001` and then `reply-002`, with Engagement executed after each change.

**Design Behavior.** No code change required. The deduplication key incorporates the reply identifier (`creator|reply|id`), isolating alerts per unique reply.

**Verification.** `reply-001` triggered one alert. `reply-002` triggered one alert (9 operations), and a repeat run produced zero alerts (7 operations).

---

## 10. Empty feed run handling (deliberate test)

**Status:** Passed

**Issue.** Validation test to verify clean termination when the Ad Pipeline runs with no eligible new posts.

**Detection.** Executed Scenario 2 against a feed containing only unprocessable rows.

**Design Behavior.** No code change required. The pipeline exits cleanly without error or unintended writes.

**Verification.** Completed with status Success in 3 operations, zero errors, and zero CRM mutations.

---

## 11. Silent skip for empty captions and unknown creator IDs

**Status:** Open (Workaround Active)

**Issue.** When a `Posts_Feed` row has an empty caption or references a creator ID absent from the CRM, the Ad Pipeline drops it silently. The row remains unprocessed with no entry written to `Error_Log`.

**Detection.** Injecting two invalid test rows (`PST-009` referencing unknown creator `CR-999`, and `PST-010` with an empty caption) and running Scenario 2 left both rows unprocessed and unlogged.

**Operational Impact.** Because the pipeline reads the 3 oldest unprocessed rows per run, three malformed rows at the front of the queue will block all valid posts behind them (head of line blocking).

**Current Workaround.** Periodically inspect `Posts_Feed` for rows remaining unprocessed beyond one run cycle and mark invalid entries `DONE` manually to clear the queue.

**Proposed Remediation.** Add a validation branch that writes `SKIPPED: <reason>` to the feed row and logs the rejection to `Error_Log`, and increase the per run read limit.
