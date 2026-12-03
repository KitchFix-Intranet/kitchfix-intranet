# Gotchas - KitchFix Ops Hub

> **Purpose:** Hard-won lessons from building this system. Every entry is a real bug or pitfall that has already cost time. Read before debugging anything that smells familiar.
>
> **Last verified:** 2026-08-21
> **How to add to this list:** When you spend more than an hour on a problem and the cause is non-obvious, add the lesson here. Date the entry and describe the symptom + fix.

---

## Incident record

### 2026-09-26 · `slot_code` lives on `sc_invoice_slot_codes`, not on `sc_qbo_service_map`

**Why the first sc-49 migration blocked.** The initial attempt added `slot_code` to `sc_qbo_service_map` with a partial unique index on `(account_key, slot_code)`. Block B's seed UPDATE then set nine rows to `('TXR - AZ', 'MN')` and the index refused, rolling back the whole transaction. No damage - the migration never applied - but it could not apply as written.

**Why this was a modeling error, not a SQL error.** `sc_qbo_service_map` is one row per SERVICE, not per slot. On 2026-09-26 there were 9 active rows for `(TXR - AZ, main)`, 4 for `(CIN - AZ, rehab)`, etc. - 49 rows across 16 distinct `(account_key, invoice_slot)` pairs. `slot_code` is an attribute of the slot, so putting it on a per-service table cannot express the two rules that have to hold:

1. one `invoice_slot` has exactly one `slot_code`
2. one `slot_code` belongs to exactly one `invoice_slot`

Dropping or widening the unique index leaves both rules unenforced; a bad Studio edit could then make the DocNumber depend on row ordering or collide two slots on the same number - the sc-49 problem, one level down.

**Fix (sc-49b).** New table `sc_invoice_slot_codes`, one row per `(account_key, invoice_slot)`:

- PK `(account_key, invoice_slot)` enforces rule 1
- UNIQUE `(account_key, slot_code)` enforces rule 2
- CHECK `slot_code ~ '^[A-Z]{2,3}$'` enforces shape
- `NOT NULL slot_code` - no backfill window; a row exists only once someone assigns a code

**Rule.** Do not re-add `slot_code` to `sc_qbo_service_map`. If a new slot appears, add a row to `sc_invoice_slot_codes` in Studio. `scWeekFinalize.js` refuses the push with `MISSING_SLOT_CODE + N2` if a slot on an invoicing week has no code row.

### 2026-09-26 · `KF000000005` is not ours · SC invoice DocNumbers now deterministic (sc-49)

`KF000000001`..`KF000000004` are SC-generated (sc-48 sequence). **`KF000000005` is not ours.** Sebastian created an invoice manually in the QBO UI on/around 2026-09-25 and QBO auto-filled our next sequence number. It is a real invoice for a different client. It is not a missing SC invoice, and it is why the SC set jumps from 004 directly to the sc-49 format (`KF{accountCode}{YYMMDD}{slotCode}{revision?}`, e.g. `KFTXRAZ260921MN`). Retired sequence: `sc_invoice_number_seq` (left in place with a `COMMENT ON SEQUENCE` marking retirement so audit continues to name a real object).

**Root cause.** Our `sc_invoice_number_seq` and QBO's own next-invoice-number auto-increment share one namespace with no coordination. Every manual QBO invoice created after one of ours silently takes our next number; the next SC push then fails with QBO error `6140 Duplicate Document Number`. Liz's TXR - AZ week-of-9/21 push hit it Saturday.

**The fix (sc-49, Kevin ruling 2026-09-26).** Live DocNumbers derive from the invoice's own identity via `buildInvoiceDocNumber({ accountKey, weekStart, slotCode, revision })` in `src/lib/billing/qboAdapter.js`. Pure function, no counter. Test mode keeps the KFT sequence (Kevin re-runs tests against the same key; a deterministic test number would collide with itself).

**Two format epochs, separable by shape:**

- `^KF\d{9}$` -> legacy sc-48, a **closed set of five**: `KF000000001`..`KF000000005`. Of those, only 001-004 are ours. **005 is Sebastian's manual invoice for a different client.**
- `^KF[A-Z]{4,6}\d{6}[A-Z]{2,3}\d?$` -> sc-49 and after, always ours.

**Auditor guidance.** In a year, do not read the 004 -> `KFTXRAZ260921MN` jump as a lost invoice. Point the auditor at this entry.

**Retry-after-lost-response is now safe.** A deterministic number means POST #2 sends the same DocNumber POST #1 tried; QBO's 6140 fault is our safety net. The 6140 handler in `postInvoiceDraft` queries the invoice under that number and adopts it (writing `status='created'`) only if the CustomerRef matches our `qbo_customer_id`. Different customer -> hard fail with the conflict named.

### 2026-09-17 · Rippling overwrites in place · reading `_latest` and applying it to a past week restates history

**The general rule.** Rippling mutates records in place. When a worker's compensation changes (raise, title change, department move, etc.), Rippling updates the same record ID with the new values and a new `effective_date`. **The prior state is not preserved on their side.** Our nightly snapshots into `rippling_raw_*` are the only place the pre-change values survive - `rippling_raw_compensations` has both the 2026-08-19 pre-raise snapshot AND the 2026-09-08 post-raise snapshot for the same `rippling_id`, but the `_latest` view returns only the most recent one.

Any loader that reads `_latest` and applies the returned rate/dept/title to a PAST week will restate history at the current value. The pattern:

```
loader reads _latest              → one record per rippling_id (current)
loader applies to week W          → uses current rate even if W predates the change
result on the board               → past weeks silently move to today's rate
```

**How it surfaced.** `derive_salary_actuals.mjs --window=fytd` after the Anna Hughes gate merged: TXR - AZ CY 3100.2 went from `$102,306.71` (pre-run) to `$109,038.60` (post-run). Expected `$95,575.93`. e.randall + a.lacy got 2026-09-07 raises; the RAW table has both snapshots (`2026-08-19 @ $66,680` and `2026-09-08 @ $85k / $72.5k`), but `annualInForceForWeek` was consulting only the `_latest` view. Every pre-raise week fell back to `list[0]` — the sole current record — and got restated at $85k/$72.5k. `+$13,463` off finance on CY, without a single line of Rippling data actually being new.

**Blast radius pattern.** For any `--window=fytd` or backfill of any surface, the moment the loader reads `_latest` for a rate/dept/title lookup, the surface gets retroactively "as-of-today" values on every historical row it rewrites. Nightly `--window=trailing8` runs are safer only because they don't reach far enough back to hit the pre-change weeks — until a raise older than 8 weeks accumulates.

**Rule for anyone touching Rippling-derived data:**

1. If a loader picks a value that varies over time (comp rate, department, title, level, manager, work_location), read the **RAW** table, not the `_latest` view.
2. Order by `salary_effective_date` / `title_effective_date` / equivalent; pick the latest whose effective date is `<= week_start`; fall back to earliest for pre-history weeks.
3. If the raw table has no history for a worker (only one snapshot, only current rate), the fallback delivers the current rate to every historical week - **this is a known gap that only closes when a nightly sync captured a prior state**. `worker_dept_history` exists for the department case (manual seed for the same reason); consider whether a similar table is needed for the value in question.
4. `_latest` views are safe for **CURRENT-state** lookups (does this worker exist? what is their current comp?). They are NOT safe for **historical** lookups.

**The specific fix (Anna's follow-up, 2026-09-17):** `derive_salary_actuals.mjs` now reads `rippling_raw_compensations` (raw table) instead of `rippling_raw_compensations_latest`. `annualInForceForWeek` picks the snapshot with the latest `salary_effective_date <= W`, falls back to earliest. Standing probe `_probe_salary_restatement_effect.mjs` asserts the delta between what the loader wrote and what the raw-table simulation would produce is zero - any future `--window=fytd` regression re-lights this immediately.

### 2026-09-17 · Overview 500 on every range except Next period · FY2026 undefined

**Symptom:** `/api/kpi/overview` returned 500 with `resolve_overview: FY2026 is not defined` on Current year / Last period / Current period for every account. Next period (which has no salary actuals to shape) returned 200. Duration ~10 minutes; hotfix in #1169.

**Root cause:** #1166 (`fin2027 pr-a · kpi/labor year-safety fix`) deleted the top-level `const FY2026 = 2026` in `src/lib/labor/salaryBoard.js` and parameterised `load3100_2Budgets` with a `fiscalYear = 2026` default, but missed another use of the bare identifier at line 116 inside `shapeSalaryRow`. Overview's `buildBoard` calls the shape function on every range with salary actuals, so every affected range 500'd.

**Why nothing caught it:**
- Playwright suite has zero coverage for `/api/kpi/overview` (grep of `tests/*.spec.ts` for `overview`, `resolve_overview`, `salaryBoard`, `shapeSalaryRow`, `salary` = empty).
- Nav matrix (required) stubs every API call and only exercises the service-calendar navigation state machine.
- Preview smoke (required) hits `GET $URL/` and `GET $URL/service-calendar` — literally a two-URL liveness check. It cannot see a 500 on any other route.
- Type check / build is not runtime-safe: `FY2026` is a bare identifier resolved at runtime, not import time. `next build` succeeded.

**Lesson:** the "Nav matrix" name creates a false sense of coverage. Green on it means the SC navigation state machine works with stubbed APIs. It does not mean any other route is even loadable. When adding a smoke check for a load-bearing route, model it on preview-smoke (a real HTTP call against the preview URL) not nav-matrix (stubbed Playwright). A single `curl` against `/api/kpi/overview?account=<known>&range=period:<N>` in preview smoke would have caught this in 3 seconds.

---

## Debugging method

### After the second failed fix, stop reasoning and instrument

The failure mode: a bug gets a plausible diagnosis, a fix ships, the bug survives. A second theory, a second fix, still alive. Each attempt is an argument about what the code *should* do, and each one is checked by reading more code - which is the same tool that produced the wrong answer the first time.

**Fix:** treat the second failed attempt as a hard trigger to instrument. Put `console.log` probes on a throwaway branch and reproduce once. Probe, at minimum:

- entry and exit of the suspect function
- **every early return in it, including guard clauses** - this is usually where the answer is
- inside the `catch` (log the error object), and inside the `finally`
- the top of the effect or handler you expect to fire downstream, plus the line immediately before the work it does

Then find a path that **works** and probe it identically. **Diff the two traces.** The line where they stop matching is the bug. This is faster and more reliable than reading either path in isolation.

Two things this catches that code-reading does not:

- **Code that never ran.** A missing log is as informative as a wrong value. B8's entire trace was one line from the `finally` block - no success branch, no `catch` - which pointed straight at a guard clause that reading the function had not made suspicious.
- **Confirmation UI is not evidence.** A save showed a green "Recorded $3,030.34" while nothing downstream updated. Success messaging is often rendered by a different component, or a different code path, than the one that owns the state. Verify the surface that is *supposed to reflect* the write, not the one that announces it.

Corollary for anything asynchronous: if a network call is expected and none appears, wrap `window.fetch` before reproducing. It records calls that were dispatched and later aborted, which distinguishes "never called" from "called and cancelled" - two completely different bugs.

Incident: SC stale-view-after-save (B8). Three fixes at the cache layer, all wrong; the cache was never broken, the code that triggers it was being skipped. Two console traces resolved it in seconds.

### An operation that reports success regardless of outcome

The recurring shape hunted through the 2026-09-02 → 2026-09-04 arc. A report / log / write / postflight downstream of an operation runs regardless of whether the operation actually succeeded. When the operation silently fails, the signal still says "OK" - because the signal was never derived from the outcome. Nothing operator-visible ever contradicts the pretence, and the failure hides for as long as nobody notices the absence.

**Five instances in two days:**

1. **`[N1 fired]` logging success while the email failed** (2026-09-03). `scWeekFinalize.js:590` logged `log.info("[N1 fired]", { emailResult })` after every finalize regardless of `emailResult`. Underneath, `sendEmailSA` was throwing `invalid_grant` on `support@kitchfix.com` because the mailbox was deactivated; the throw was caught and turned into a `"failed"` string that nobody grepped for. Window: at least 23 days (PR-C shipped 2026-08-11), plausibly longer.

2. **The AP-reminder cron writing its dedupe key before confirming the send** (2026-09-03 audit; in-code since 2026-06-17). `src/app/api/cron/daily/route.js:263-317` writes the notification-log dedupe entry BEFORE the `sendEmailSA` at :303, so the log claimed "reminder sent" even when Gmail failed. Sender was `INVOICE_AP_EMAIL=kitchfix@bill.com`, which the SA cannot impersonate (cross-domain; see below). Window: ~11 weeks of daily silent misses.

3. **Postflight `<>` against a nullable column so it passed on the exact state it existed to catch** (2026-09-03, sc-40 original postflight). `WHERE rdo_email <> 's.lynch@kitchfix.com'` evaluated `NULL <> value` = `NULL`, `WHERE` dropped the row, `COUNT(*)` returned 0, `RAISE EXCEPTION` never fired. Would have shipped un-caught if Kevin hadn't code-reviewed. Window: caught pre-apply, zero minutes in prod.

4. **`.catch(() => {})` on the PAF send** (2026-09-04 audit). Nine sites in `src/app/api/people/route.js` wrap `notify(...)` in `.catch(() => {})`. Any thrown template error, sheets read error, or downstream email failure gets discarded before the HTTP response returns 200. Silent forever unless the recipient notices the missing email. Window: latent, indefinite.

5. **`getNotificationRecipients` returning `[]` on a Sheets read error** (2026-09-03 outage). `catch (e) { return []; }` at `people/route.js:112-115` (pre-Wave-2). Sheets read-quota error → return [] → `notify()` reads it as "no admin recipients configured" → admin pipeline silently skips → PAF email never reaches Kevin + Mariela while Slack fires normally. Fixed by Wave 2 (notify-1 migration + reader repoint, 2026-09-04). Window: latent until the specific 2026-09-03 PAF surfaced it.

**The rank.** Rank failures by how long they could run unobserved, not by severity. An 11-week silent failure on the AP-reminder cron beats a loud crash on something more important because the loud one gets fixed. The five above sort worst-first by unobserved window:

| Rank | Instance | Actual / plausible unobserved window |
|---|---|---|
| 1 | AP-reminder cron dedupe-before-send | ~11 weeks in prod |
| 2 | N1 `[N1 fired]` swallowing invalid_grant | ~3 weeks in prod, up to sender-deactivation-date |
| 3 | `getNotificationRecipients` return-[] | latent; surfaced by one specific PAF's quota error |
| 4 | PAF `.catch(() => {})` | latent, indefinite - only visible on recipient noticing an absence |
| 5 | sc-40 postflight `<>` on nullable | zero minutes in prod (caught in review) |

**The rule.** Before writing a report / render / log / postflight / dashboard tile / dedupe-write that claims success, ask: **"would this signal still say success if the operation silently failed?"** If yes, the signal is architecturally incapable of failing and is not a signal - it is decoration. Fixes, in order of preference:

1. **Derive the report from the outcome.** `render(emailResult === "sent" ? "AP emailed" : "AP email failed")`. Different string on different outcome.
2. **Split the log tier on the outcome.** `if (result.ok) log.info(...) else log.warn(...)`. Same event, different levels, greppable separation. `fireN1` post-2026-09-03 does this: `[N1 fired]` at `info` when both channels sent, `[N1 delivery incomplete]` at `warn` otherwise.
3. **Write dedupe keys AFTER the operation confirms, not before.** `incident-reminders/route.js:150` is the right shape (`throw` on non-sent, then `updateCellSA` the dedupe key). `daily/route.js:263` is the wrong shape and still needs fixing.
4. **Use NULL-aware comparisons in postflights.** `IS DISTINCT FROM` for scalars, `COALESCE(fn(col), 0)` for functions that return NULL on empty (see Postgres section).
5. **Return a discriminated shape, not a placeholder.** `{ ok: true, data }` / `{ ok: false, error }` forces the caller to branch. `return []` on a read error is a placeholder that looks like success.
6. **A `.catch(() => {})` on a fire-and-forget is an assertion that nothing important can fail there.** If that assertion is not true, split the log tier or route through the [shared notify() wrapper](backlog/NOTIFY_WRAPPER.md).

**Where to sweep**:
- Every UI copy string with a verb like "sent", "saved", "created", "confirmed", "recorded" - verify a caller upstream actually did the thing.
- Every `catch { return "failed" }` / `catch { return [] }` / `catch { return {} }` inside a helper that a caller logs at `info` without branching.
- Every `log.info` / `console.log` / status write that runs unconditionally after an async operation.
- Every postflight or verify block. Trace the failure case: if the mutation was blocked, would the postflight fire?
- Every `.catch(() => {})` on a fire-and-forget.
- Every cron whose write-order puts the dedupe write BEFORE the operation's confirmation.

Standing codebase-wide sweep of every `.catch(() => {})` + fire-and-forget parked as [`docs/backlog/SILENT_FAILURE_SWEEP.md`](backlog/SILENT_FAILURE_SWEEP.md).

### A mock that is kinder than reality tests nothing

Three instances in one day (2026-09-16), same shape, all made a real production defect invisible to the test suite:

1. **`.maybeSingle()` returning `rows[0]` instead of erroring on `>1` matches.** Real postgrest returns `{ data: null, error: { code: "PGRST116" } }` when the query matches more than one row. The mock in `src/lib/billing/__tests__/_supa-mock.mjs` (pre-hotfix) returned the first row silently. Production had a query missing `.eq("account_key", accountKey)` on a per-account table; every account's row for that date matched; real DB errored; production code swallowed the error via a destructure that dropped it; the code ran forever without anyone noticing. The test that seeded a single row and asserted the happy path passed cleanly.

2. **`fireN1` tests injecting a fake sender that returns `sent`.** The real `fireN1` internally called `buildRecordCopyPdf` before dispatch. When production produced `invoiceRecords` without a `lineItems` field (a shape drift from `runFinalizeEffects`), the real PDF built an empty document with `pretaxCents=0`, the mismatch guard threw, both email and Slack died. The tests never noticed because they never ran the real `fireN1` end-to-end - they used a fake that returned `{ email: { result: "sent" }, ... }`.

3. **`FinalizeOverlay` render tests via `renderToString` without JSX transform** (attempted 2026-09-15, abandoned). Would have been the same class - a substitute environment that doesn't reproduce the failure mode of the real one.

**The rule.** If the mock is more forgiving than production - swallows an error the real thing raises, returns a value the real thing wouldn't, skips a code path the real thing runs - the test proves nothing about production. Every mock is a claim about production behavior; when the claim is wrong, tests pass on paths that cannot work.

**How to apply.**
- When you write a mock, name explicitly which production behaviors it does NOT reproduce. Comment at the top of the mock file.
- When a mock returns "success" for a query the real thing errors on, tighten the mock to error. That's a one-line fix in most cases and it catches the "tests pass but production fails" class before it can happen twice.
- When a test injects a fake for a downstream call (email sender, PDF builder, Slack post), pair it with at least one test that runs the real function end-to-end against a fixture. The fake is fine for the recipient-resolution-shape tests; it is not fine as the only coverage.
- The three instances above shared a common tell: the test file's fixture hand-crafted the shape the code needs to succeed. If the fixture is more helpful than production, the mock is doing work production won't.

Related: [`docs/backlog/SILENT_FAILURE_SWEEP.md`](backlog/SILENT_FAILURE_SWEEP.md) covers the production side of silent failure. This entry covers the test side.

---

## CI / GitHub Actions

### A step's `if:` gets `success()` prepended unless it names a status function

The rule. GitHub Actions applies a default status check of `success()` to every step's `if:` condition unless the expression **already includes one of the four status check functions**: `success()`, `always()`, `failure()`, or `cancelled()`. So:

```yaml
- name: Derive people
  if: steps.sync.outcome == 'success'
```

is evaluated at runtime as if it read:

```yaml
if: success() && steps.sync.outcome == 'success'
```

Naming a specific step's outcome does NOT decouple the step from earlier failures. The moment any prior non-`continue-on-error` step in the same job fails, `success()` becomes false, and every downstream step whose `if:` does not name a status function collapses to false regardless of what else it says.

**To actually decouple** a step so it runs when an earlier specific step succeeded, independent of anything else in the job:

```yaml
if: always() && steps.sync.outcome == 'success'
```

`always()` overrides the default success check. The compound then requires exactly what its author intended: run when the named step succeeded, regardless of anything else.

**Reference for the docs**: <https://docs.github.com/en/actions/learn-github-actions/expressions#status-check-functions> — *"A default status check of `success()` is applied unless you include one of these functions."*

**Where this bites.** Any workflow that has:

1. An early step whose failure is expected NOT to cascade (a probe, a health check, a warning that only sometimes matters), AND
2. A later step gated on an unrelated earlier step's success (a directory refresh, a report, an artifact upload).

The Aug 27 "decouple People derive from labor probes" ruling changed `if: success()` to `if: steps.sync.outcome == 'success'` in `.github/workflows/rippling-sync.yml`. It read as a decoupling. It shipped as a no-op because the implicit-prepend behavior applied to the new condition too. When probe_grain began failing on 2026-09-08 for a legitimate probe-modeling gap, People derive skipped every night for nine days until Kevin noticed the resulting stale directory on 2026-09-16 - the same six-day-stale class the Aug 27 ruling was meant to prevent.

**When you write a step condition** that references a specific upstream step's `outcome` or `conclusion`, ask: *do I want this step to run if some OTHER earlier step failed?* If yes, include `always() && ...` (or `!cancelled() && ...` if you only want to escape failures, not cancellations). If no, plain `success()` is what you want, and you probably don't need the step-outcome check at all.

**Sweep discipline**. When touching workflow YAML, grep for the pattern:

```bash
awk '/^ *if:/ { c=$0; sub(/^ *if: */, "", c);
                if (c ~ /steps\..*(outcome|conclusion)/ && c !~ /success\(\)|always\(\)|failure\(\)|cancelled\(\)/)
                  print FILENAME ":" NR ": " c }' .github/workflows/*.yml
```

Every hit is either the desired-decouple shape that needs `always() && ...` prepended or a coupled shape that should just use plain `success()` and drop the step-outcome check.

---

## Data & Sheets

### Currency values from Sheets are strings, not numbers

Google Sheets returns currency as `"$20,309.00"` - a string with a `$` and commas. Doing arithmetic on it silently produces `NaN`.

**Fix:** Always run currency values through `parseNum()` from `opsUtils.js` before any math.

```javascript
import { parseNum } from "@/lib/opsUtils";
const total = parseNum(row[7]);  // "$20,309.00" → 20309
```

### `values.append` must anchor to column A

Without an anchor, `values.append` writes to the first empty row of the *first column it finds with data*. If a tab has variable-width rows (e.g., some rows have data through column D, others only through column B), appends end up in the wrong column.

**Fix:** Always pass `range: "tabname!A:A"` regardless of how wide the row you're appending is.

```javascript
await sheets.spreadsheets.values.append({
  spreadsheetId,
  range: "submissions!A:A",  // anchor to A even if row spans A:K
  valueInputOption: "USER_ENTERED",
  resource: { values: [rowData] },
});
```

### Frozen panes must be the LAST batchUpdate request

Setting frozen rows/columns *before* a merge operation in the same `batchUpdate` call causes errors. The Sheets API processes requests in order and merge boundaries can't span freeze lines that were set earlier in the same batch.

**Fix:** Apply `updateSheetProperties` (frozen panes) as the final request in the batch, after all merges.

### A column map is tab-specific - copying a probe between tabs carries a map that no longer means what it says

Incident: PR-A projections spot-check (2026-09-15). I built a probe to compare `sc_daily_projections` for TXR-AZ against the `Projections - 2026` tab of the TXR workbook. The probe was copy-adapted from an earlier probe against the `Actuals - 2026` tab of the same workbook, and the columns constant came with it. The two tabs live in the same file and share cell-letter positions; they do not share meanings:

```
Actuals - 2026:      F=ML Breakfast   H=ML Lunch   J=ML Dinner   L=ML EP-C/P   N=ML EP-B/S   P=MiL Breakfast   R=MiL Lunch   ...
Projections - 2026:  F=ML Breakfast   H=ML Lunch   J=ML Dinner   L=MiL Breakfast   N=MiL Lunch   P=MiL Dinner   R=MiL Continental Breakfast   ...
```

The probe read cell L (which the Projections tab labels `MiL Breakfast`), called it `ML EP-C/P`, saw the DB store the same value under `MiL Breakfast`, and reported a "systematic 2-position shift." The DB was correct. The probe was wrong. The false finding drove a full round of scoping for a projection reseed (PR-B) before independent verification (all four EP service_ids carry zero rows and zero units - a real shift would have deposited values somewhere) exposed the probe error.

**Fix:** a column map is derived from the target tab's row 2 (or wherever the labels live in that specific tab), not from a sibling tab you happen to have a probe for. When copy-adapting a probe between tabs in the same workbook, re-read the header of the destination tab and rebuild the columns constant before running.

**The more useful lesson - suspect the check first when it contradicts something stable.** Projections are set once at the start of the season and do not change. A probe reporting drift against workbook projections should have been read as "the probe is wrong" before "the data is wrong." When a check contradicts state you already know to be stable (frozen forecasts, catalog data, provenance-immutable records), suspect the check before you suspect the state. The prior-probability distribution says the surface you just wrote is likelier to be wrong than the surface that has been quietly sitting there.

Related: the same instinct catches wrong probes against `sc_services`, `sc_service_groups`, prices with `effective_date` in the past, and any table whose contents are settled by a documented one-time load.

---

## Postgres & OPD projection

### Non-atomic projection swap (relationships + surfaces)

The OPD projection's `--apply` (`scripts/content/project-catalog.mjs`) replaces `document_relationships` and `document_surfaces` via **delete-then-insert**, NOT a transaction. The Supabase REST / `supabase-js` client cannot do `BEGIN..COMMIT` or DDL, so there is no way to wrap the two calls in a single Postgres transaction from JS.

If the delete succeeds and the immediately-following insert fails (network blip, schema CHECK violation, etc.), that table is left **empty** until a re-run. The window is sub-second, but it is real.

**Recovery, in order of cheapness:**
1. Re-run `--apply`. The diff recomputes from MDX and re-inserts the same row set.
2. If re-run fails too (e.g. a CHECK constraint snuck in), restore from `.scratch/a4-backup/*-postapply-*.json` (the apply captures pre + post snapshots).

**Future hardening:** move the swap into a Postgres function (RPC) that wraps the delete + insert in a transaction; then it's an `sb.rpc('replace_document_relationships', ...)` call from JS.

### `documents.status` is NOT NULL with no default, which breaks preserve-by-omission

The OPD projection preserves overlay fields (`source_drive_id`, `pinned`, `archived`, `storage_path`) by simply OMITTING them from `mdxToDocRow`'s returned object. PostgREST's `.upsert(rows, { onConflict: "id" })` translates to `INSERT ... ON CONFLICT (id) DO UPDATE SET col=EXCLUDED.col` only for columns in the INSERT list - omitted columns are untouched on UPDATE and fall to their schema default on INSERT.

This pattern BREAKS for `documents.status`: the column is `TEXT NOT NULL` with no schema default (`pr-7-1-opd-schema.sql:44`). Omitting status fails the INSERT immediately with `null value in column status violates not-null constraint`, before ON CONFLICT can run. The same upsert call fails for every row, including existing-doc rows we only wanted to update.

`access_level` is safe to omit by contrast - it has `NOT NULL DEFAULT 'unrestricted'` (`pr-7-11`).

**Fix (used in the OPD Command overlay migration):** conditional include via an `existing` parameter to `mdxToDocRow`:

```javascript
function mdxToDocRow(fm, existing = null) {
  return {
    // ...
    status: existing ? existing.status : fm.status,                    // seed on insert, preserve on update
    access_level: existing ? existing.access_level : (fm.access_level || "unrestricted"),
    // ...
  };
}
```

On UPDATE the overlay value rides through unchanged (`EXCLUDED.status === existing.status` is a no-op). On INSERT, MDX seeds the value.

**Lesson:** before moving any field to preserve-by-omission, check whether it's NOT NULL with no schema default. If yes, either add a default in a migration or use the conditional-include pattern.

### `archive_document` RPC re-archive behavior is unverified

The projection's `computeDiff` skips already-archived docs:

```js
for (const row of live.documents) {
  if (mdxIds.has(row.id)) continue;
  if (row.archived) continue;   // <- already-archived rows skipped here
  docPlan.archive.push({ id: row.id, ... });
}
```

This means re-running `--apply` never re-calls `archive_document` on an already-archived doc, so the RPC's re-archive behavior has never been exercised by the projection. The pr-7-7 contract reads "atomic flip + chunks delete in one transaction"; whether the RPC errors or no-ops on a doc that is already `archived=true` is **not documented and not verified by the projection itself**.

**Current risk: zero** - the diff logic prevents it. **Future risk:** if any future code path bypasses `computeDiff` and calls `archive_document` directly on an already-archived id, test the RPC's behavior first (call it once against a known-archived doc and inspect both the error path and the row state).

### An applied migration is history, not a wish - edits to `CREATE TABLE IF NOT EXISTS` are invisible on re-run

Once a migration has been applied to a database, editing its `CREATE TABLE IF NOT EXISTS` block **silently does nothing on re-run**. The IF NOT EXISTS guard sees the table already exists and skips the whole statement. The file on disk describes a schema that does not exist in the database.

**Realised on 2026-08-04.** `kpi-1-spine.sql` was applied 08-04 with a regex CHECK on `kpi_line_activation.account_key`. A post-apply edit swapped the CHECK for a FK to `accounts(team_key)`. The file and the database disagreed permanently until Kevin caught it. Fix landed as `kpi-1b-activation-fk.sql` - a separate ALTER migration.

**The rule:** once a migration has been applied, **any schema change is a separate ALTER migration** - never an edit to the original `CREATE`. `ALTER` statements are not idempotent by default and CANNOT be safely re-run against a table already in the target shape, so the new migration MUST guard each step (`DROP CONSTRAINT IF EXISTS`, dynamic `pg_constraint` lookup, `IF NOT EXISTS` on the ADD, etc.) so re-apply is a no-op.

**Related trap:** `GRANT` statements have the same problem in reverse. A `GRANT` inside a `CREATE TABLE`-only migration DOES run every re-apply (grants are idempotent), so grants added to an existing migration file DO land. But the reverse (adding grants to an already-applied migration and expecting them to run) does not work if the surrounding CREATE is guarded by IF NOT EXISTS and the whole DO $$ block gets skipped. **When adding grants after apply, put them in the ALTER migration alongside the schema change.**

**Detection:** the probe for a migration must query pg_constraint / pg_class / information_schema and assert the specific constraints and grants it expects, not just table existence. `kpi-1-spine.sql` post-flight only asserted table existence, so the missing FK went undetected until the follow-up probe run.

**Related dangling reference (do NOT fix by editing the applied migration):** `docs/migrations/kpi-1-spine.sql` header cites `docs/KPI_ENGINE_ARCHITECTURE.md` in its "Governing docs" line. That file was never created; the governing content lives in `docs/KPI_DASHBOARD_PLAYBOOK.md`. Because kpi-1 is applied history, do not edit it - the dangle stays as a legible marker of where the reference should have pointed. Any new KPI migration must cite the playbook directly.

### `pg_attribute.attname` is `name`, not `text` - cast before `@>`

Postgres's `pg_attribute.attname` column has type `name` (the internal identifier type), not `text`. `array_agg(attname ORDER BY attnum)` therefore returns `name[]`, and there is no `@>` operator between `name[]` and a `text[]` literal like `ARRAY['a', 'b']`. Applying the SQL fails with a type-resolution error at DDL time, not a subtle wrong result at runtime.

**Realised on 2026-08-04.** `kpi-8a-rippling-raw.sql` had four sites (two pre-flight, two post-flight) doing `array_agg(attname ORDER BY attnum) @> ARRAY['rippling_id', 'content_hash']`. Studio apply raised the type error; fix was `array_agg(attname::text ORDER BY attnum)` at each site. The fixed file is what actually ran; the repo now matches.

**The rule:** when comparing arrays of catalog identifier columns (`attname`, `relname`, `nspname`, `conname`, etc.) against `text[]` literals or another `text[]`, cast to `text` inside the aggregate. Prefer `array_agg(col::text ORDER BY ...)` over relying on implicit conversion; there isn't one for the container types even when the elements would convert.

### `UNIQUE (id, content_hash)` on an append-only audit trail breaks revert cycles

The intent of a content-hashed audit trail is "detect changes vs the current record." A `UNIQUE (id, content_hash)` constraint with `INSERT ... ON CONFLICT DO NOTHING` almost expresses that - but it actually expresses "never seen this exact payload before." The two rules diverge the moment a record cycles back to a prior state.

**Sequence:** record X inserted (hash A). Retro edit changes it to hash B, new row inserts. Revert changes it back to hash A. The third INSERT hits the UNIQUE on `(id, A)` from the first row and is silently dropped by `DO NOTHING`. The audit trail lies: the fetched_at of the reverted-to-A observation is never recorded. Worse, `_latest` ordered by fetched_at DESC returns row-2 (hash B, the mutation that got reverted) forever, because the observation that WOULD have promoted A back was dropped.

Payroll reverts are routine: a mis-keyed punch gets fixed, then the fix gets un-fixed. Any external system with the same "hash-then-store" hygiene has the same trap.

**Fix (PR 8a pattern):** drop the DB-side UNIQUE and dedupe in the app. Before inserting, look up the CURRENT latest hash for that id and compare. Insert only when the new hash differs from the current latest. Two payoffs beyond correctness: (a) the sync script's summary can distinguish genuinely-unchanged from a failed insert (which `ON CONFLICT DO NOTHING` collapses into one silent bucket), and (b) the intent-to-behavior mapping matches what the audit trail actually claims to be.

Post-flight should also assert the UNIQUE is absent (negative-space check), so a well-intentioned future migration re-adding it fails loudly. See `docs/migrations/kpi-8a-rippling-raw.sql` post-flight for the pattern.

### A new table needs an explicit grant - a migration that creates a table nothing can read is a silent no-op

Postgres does not confer any permission on a newly created table beyond the owner. Without `GRANT SELECT` (and INSERT if the table is written from an app), every downstream query fails with `permission denied for table <name>`. A migration that CREATEs a table and forgets the grant looks green on apply (the DDL succeeded) but the table is invisible to `service_role` and every consumer.

**Realised on 2026-08-04.** `kpi-1-spine.sql` created `kpi_lines` and `kpi_line_activation`, applied cleanly. The probe run immediately after reported `permission denied for table kpi_lines`. Fix landed as GRANTs in `kpi-1b-activation-fk.sql` alongside the FK swap.

**The rule:** every `CREATE TABLE` in a migration is paired with `GRANT SELECT[, INSERT[, UPDATE[, DELETE]]] ON <table> TO service_role` in the same migration. Sequences need `GRANT USAGE ON SEQUENCE <table>_id_seq TO service_role`. Views need their own `GRANT SELECT`.

**Negative-space post-flight.** For append-only tables, don't just assert the positive grants - assert the negative. `has_table_privilege('service_role', 'my_table', 'UPDATE')` must return FALSE. A permission you did not grant is exactly the kind of thing a future migration can quietly add; asserting its absence turns "the docs say append-only" into an executable contract. `kpi-8a-rippling-raw.sql` post-flight is the pattern.

### PostgREST caps `.select()` at 1000 silently - always paginate, always order

PostgREST's default row cap is 1000. Ask for more and you get the first 1000 back with **no error, no warning, no header change that most clients surface** - the response looks successful and complete. Every consumer that trusted the return has been silently reading a truncated set.

**Bit us in five places:**
- `ref_accounts` map build - the account resolver was truncated to 1000 rows, so every lookup for an account outside the first page fell through to the default (fixed in commit `12a1f4b`).
- S1h pay-segment scan - the segment enumerator returned the first 1000 pay periods and the derive silently under-counted.
- Multiple in-script probe denominators - probes calling `.select("*", { count: "exact" })` for a total, then `.select()` for the rows, and reporting the small number without noticing the cap.
- `_probe_salary_s2` - same shape.
- `purchasing_billcom_credits_sync.mjs:87` on 2026-09-04 - `.range(0, 9999)` on `billcom_ref_accounts` returned 1000 of 1072 rows. The 72 truncated rows held the `chart_of_account_id → account_number` mappings for 113 FY26 vendor credits. The derive wrote `gl_line_code = null` for all 113; the KPI resolver's `startsWith("3200")` predicate skipped null-gl rows silently; the credits appeared to be "vendors sending credits without classification" for three days before the truncation was diagnosed. Now guarded via `loadWithCapGuard()` in that file - authoritative count-exact head probe followed by paginated load, mismatch fails the run.

**The rule.** Never trust a single `.select()` to return "all rows." Two paired discipline steps:

1. **Paginate every full-set read.** Loop `.range(from, to)` in 1000-row pages until either the returned page is short or `from` exceeds the exact count. `_g7_snapshot.mjs` and `scripts/probes/dump_seen_txns` (Section B) are the reference pattern.

2. **`.order()` BEFORE `.range()`.** Without an explicit ORDER BY, PostgreSQL returns rows in whatever order the executor chose - which can differ page-to-page and retry-to-retry. `.range(0, 999)` followed by `.range(1000, 1999)` without an order can return overlapping or missing rows. Order by the primary key or any stable column; the ordering is what makes the pagination coherent.

The count-exact HEAD probe is the safety belt: `select("*", { count: "exact", head: true })` returns the true row count without payload. Compare it against the sum of your paged responses; a mismatch means the pagination is wrong. Do not skip this check on any probe that reports a total.

### A structural verify proves nothing FLOWS

Five green structural checks preceded a 403 because no grant existed (INV-P8c / Ruling 4, 2026-08-20 - `rippling_report_seen_txns`). Later, six green checks passed while the table sat empty (G6 Phase 2, `billcom_ref_vendors`). "Table exists," "column exists," "constraint present," "grant present," "index present" - every one of those can hold while the pipeline that is supposed to fill the table has silently no-op'd.

**The rule.** Any migration that creates a table needs three checks, not one:

1. **Structural:** the DDL landed (existing pattern from the Postgres grant entry above).
2. **`service_role` grant:** `role_table_grants` probe that asserts SELECT (and INSERT if written from an app) actually resolves for `service_role` on the new table. A negative-space assertion on privileges the table should NOT have (`UPDATE` / `DELETE` on append-only) is a bonus.
3. **Post-sync row-count verify:** run the sync/ingest that populates the table, then assert `count > 0` (or matches a documented expected count). A green structural check on an empty table is the exact failure shape both incidents above shipped.

Related: the "silent-success shape" this class shares with the Sheets-drift + dual-write-gap incidents is that a passing check on the wrong axis reads as validation, and the real axis - "did any actual row flow through this pipeline end to end" - never got tested. Structural is not flow.

### A date rule must assert more than one distinct date before it runs

`txn_date` was the sync date on every row (2026-08-19). A 5-day matching window on `abs(txnA.txn_date - txnB.txn_date) <= 5` matched everything in the fiscal year - the rule collapsed. Ruling 4 auth-pair arbitration got mis-applied on stale dates because the date column had a single value, so the "within 5 days" check was vacuous.

**Realised on 2026-08-20 (INV-P8c).** Fix landed as `assertTxnDateHasMultipleValues` in the derive pre-flight: the assert scans the input set, counts distinct `txn_date` values, and refuses to run the date-dependent rule when the count is 1 (or below a configurable threshold).

**The rule.** Before running any rule whose logic depends on date arithmetic (`same-day`, `within-N-days`, `before/after`, `latest/earliest`), assert that the input has more than one distinct date. A single-date input isn't "matching everything by coincidence" - it's "the date dimension is missing and the rule has no meaning." Fail loudly and force the caller to hydrate the date column before retrying.

The general shape: any window/range comparator that reduces to `true` when the inputs collapse to a single value should assert against that collapse in a pre-flight. `assertTxnDateHasMultipleValues` is the pattern for date; the same shape applies to `assertAmountHasMultipleValues`, `assertVendorHasMultipleValues`, etc., wherever a comparator would degenerate.

### Swallow-into-empty: a query error rendered as "no data"

A read errors on the DB, the caller converts the error into a placeholder-shaped success value, and downstream code cannot distinguish "query returned nothing" from "query blew up and we pretended". User sees "the feature just does not work" - blank cells, missing widgets, empty exports - with no error surface, no red banner, no log entry the operator would notice.

**Two variants, same shape:**

1. **`try { ... } catch { return []; }` or `catch { workerMeta = {} }`.** The catch swallows the error into an empty container. Fixed 2026-08-28 in `resolveWorkerMeta.js` after portfolio labor queries at 700+ workers errored with `400 Bad Request` from URL overflow (the `.in()` pagination sweep) and the existing `if (w.error) return { workerMeta, resolvedNames, usersReachable };` returned an empty workerMeta - so every cell rendered as raw `#rippling_id` instead of a name. Not silent-truncation but the same operator-visible bug shape.

2. **`if (q.error) return { applies: false, reason: "query_error" };`** on a builder function, with the caller (`if (!pp.applies) return null`) rendering nothing. Fixed 2026-08-28 in `buildPriorPeriodComparison` after Kevin's ruling: a DB error on the prior-period read silently vanished the "VS PERIOD n" widget from the labor board with no operator signal. The `reason: "query_error"` field was written and never read - which is worse than not recording it.

Same session, same class: `if (!periodDays.error) { populate periodBounds }` at `route.js:904` and `:1176`. When `sc_day_metadata` errored, the map stayed empty and downstream period-scope math fell back to fiscal defaults. Board numbers looked right and were not. Fixed to `if (periodDays.error) return safeError(...)` matching the rest of the route's error surface.

**Why this class of bug is durable:** the anti-pattern is broader than `try/catch`. `if (q.error) return { stub }` is functionally identical to `catch { return {} }` - both convert an error into a success shape that reads as "no data" downstream. Any sweep for this class must include the `if (q.error) return {stub}` shape, not just literal `catch` blocks. This is the same general form as a probe passing on zero rows, a gate wired to nothing, and a health signal that freezes rather than failing - the surface reads as success while the underlying evidence never arrived.

**The rule.** When a Supabase read helper handles a query error, ask "what does the caller see?" Three acceptable answers:

1. **`throw` on error.** Caller must catch or crash. Shape-enforced surfacing.
2. **Return the error up the stack** (`return { error, scope }`) and have the immediate caller do `if (result.error) return NextResponse.json(safeError(...))`. Standard pattern in `route.js` at every other DB read.
3. **Discriminated return shape** (`{ ok: true, data } | { ok: false, error }`) so the caller has to branch. Structurally safe, would need a codebase-wide convention change.

**Unacceptable:** returning a placeholder-shaped success value on error. `return []`, `return {}`, `return { applies: false }`, `return { byAccount: new Map() }` (without an `error` field the caller is forced to check) - all of these hide the failure as "no data". If the codebase ever adds a caller that doesn't check the optional `error` field, the swallow silently resumes.

**When sweeping for this class**, grep BOTH:
- `catch (` bodies that assign or return empty containers
- `if (.*\.error) return {` patterns that don't include an `error:` field in the returned object

The Sheets `catch { return { headers: [], rows: [] } }` sites (`src/lib/sheets.js`) are a deliberate exception - Sheets errors happen legitimately (retry-able network, quota) and every caller tolerates the empty shape as "not available right now". Not every swallow is a bug; distinguish the ones where empty is a legitimate answer from the ones where empty is a lie.

### Postflight `<>` against a nullable column silently passes on the state it exists to catch

Postgres-specific instance of the broader pattern **"A path that reports success unconditionally cannot surface its own failure"** (Debugging method section). Kept here for the technical detail + `IS DISTINCT FROM` fix.

sc-40 (2026-09-03) shipped a postflight of the form `WHERE rdo_email <> 's.lynch@kitchfix.com'`. If a WHERE-guarded UPDATE didn't fire and the row stayed `rdo_email = NULL`, the postflight evaluated `NULL <> 's.lynch@kitchfix.com'` which returns `NULL`, not `TRUE`. The `WHERE` filter drops NULL-predicate rows, so the failure-check counted zero bad rows and the postflight passed on the exact state it was written to detect. Empty arrays are the same class: `array_length(ARRAY[]::text[], 1)` returns `NULL`, so `array_length(...) <> 3` is also `NULL` and never fires.

**The rule.** Postflights on nullable columns use `IS DISTINCT FROM`, not `<>`. `IS DISTINCT FROM` treats `NULL` as a real value and returns `TRUE` on the mismatch. For array-length predicates, wrap the call: `COALESCE(array_length(col, 1), 0) IS DISTINCT FROM N`. `array_length` on an empty array returns `NULL` regardless of the underlying element type.

**Related instance from a different mechanism**: the 2026-09-02 precision-recon verify block reported "no variance" while pointed at the wrong price row (JAN canonical vs latest-per-service). Not a NULL comparison, but the same "PASS while looking at data that cannot answer the question" shape - both are subcases of the Debugging method pattern above.

**When sweeping for this class**, grep migration files for `<>` inside a `WHERE` clause that references a nullable column (rdo_email, salaried_manager_emails, any recently-added column that hasn't been backfilled). Any `<>` against a column that can be NULL is a candidate for rewrite to `IS DISTINCT FROM`. Same for `=` inside `NOT (...)` expressions - `NOT (col = 'x')` is `NULL` when `col IS NULL`.

---

## Purchasing engine (Rippling + BillCom)

### Rippling custom objects (`_zo` suffix) get retired without notice - prefer stable REST

All three Rippling custom objects this repo depended on have been retired without notice, each returning HTTP 404 `{"detail":"Custom object not found"}` the morning after:

- **`pay_segments`** - retired 2026-10-07 (labor-te-1 cutover; replaced by `/time-entries` directly).
- **`time_entry_zo`** - retired 2026-10-07 (same cutover; shape was always redundant with `/time-entries`).
- **`spend_transaction_line_item_zo`** - retired 2026-10-06; sat red for 27 days in `purchasing-sync.yml` before the 2026-11-02 audit caught it. The current-period card lane now flows through the nightly Rippling scheduled-report email (`purchasing-report-ingest`) with `CARD_REPORT_SOURCE_FLOOR=2026-10-05` as the pre/post boundary.

**The rule.** Prefer stable REST resources (`/time-entries`, `/workers`, `/users`, `/compensations`) over `/custom-objects/<name>/records`. Custom objects are Rippling-internal plumbing - names and shapes change, retirements come with no deprecation window, and the API returns a 404 that reads like "wrong URL" rather than "endpoint was retired, here is the migration path." After the 2026-11-05 retirement of the spend step, no nightly job in this repo walks a custom object.

### Vendor date filters are silently ignored - Rippling drops `date_gte`/`date_lte`, bill.com v3 drops filters on `/bills`

Both external systems the purchasing engine reads from will happily accept a filter query parameter and return the unfiltered result, with no header or error indicating the filter was dropped. This has bitten every ingest path that trusted the API contract.

- **Rippling `/time-entries`** - `?date_gte=...&date_lte=...` are dropped. The endpoint returns the full time-entry history regardless.
- **Rippling `/custom-objects/*/records`** - same shape. Filter params are ignored.
- **bill.com v3 `/bills`** - date filters silently no-op. This is why `src/lib/billcom.js` has a `/bills/filtered` code path that explicitly routes to v2 for anything date-scoped.

**The rule.** Assume a filter parameter does nothing until a row count proves otherwise. Two ways to prove it:

1. Ingest twice with a tight and a loose date window; the row counts must differ by roughly the fraction of history in the tight window.
2. Ingest with an explicitly bogus date range (e.g. 1900-01-01..1900-01-02); the result must be empty. If it isn't, the filter is being dropped.

If neither approach is practical (rate-limited, one-shot cron), fall back to client-side filtering after the pull: pull all history, filter in the app, and record in the ingestor's log that this is happening. Silent trust of a vendor's filter is a recipe for a "we're pulling 6 months of history every 15 minutes" incident.

### bill.com `/vendors` ignores `start=` - cursor-walk via `nextPage` only

`GET /billcom/vendors?start=<n>` is silently ignored - the endpoint returns page 1 regardless of the offset. Pagination is `nextPage`-cursor only: the response body carries a `nextPage` token, and the next request must be `?nextPage=<token>`.

Documented inline in `src/lib/billcom.js` vendorsUrl header. **The rule.** Any bill.com endpoint that returns a `nextPage` in the response uses cursor pagination, not offset. Never assume start= works because it was accepted; walk one page, read the cursor, walk again.

### `rippling_raw_spend_lines` bulk re-lands are normal, not leaks

The table is append-on-content-hash. Rippling's spend feed rewrites the payload on state progression (auth -> settled, GL sync toggles, coder reclassifications), and each new content hash is a new row. A single external_id caps at three versions with distinct hashes each. That is normal state progression, not runaway re-hashing.

Bulk re-lands hit the table on schedule when Rippling's backend reprocesses:

- **2026-08-07**: 20,836 rows landed in one day (normal daily range: 2-136 rows)
- **2026-08-27**: 10,991 rows landed in one day

The first sight of one of these days looks like a leak. It is not. Verify by grouping row counts per day AND per `external_id`. If the per-external_id cap holds at 3 with distinct content hashes, it is a re-land, not a duplication defect.

**The rule.** Before treating a `rippling_raw_spend_lines` row-count spike as a data defect, run:

```sql
SELECT DATE(first_seen_at) AS d, COUNT(*)
FROM   rippling_raw_spend_lines
GROUP  BY 1
ORDER  BY 1;

SELECT external_id, COUNT(*), COUNT(DISTINCT content_hash)
FROM   rippling_raw_spend_lines
GROUP  BY external_id
HAVING COUNT(*) > 3
ORDER  BY 2 DESC LIMIT 20;
```

A spike day with zero rows above the >3 threshold is a bulk re-land. Above threshold is a defect worth chasing. Chased once during the F-11 investigation (2026-09-01) - the base grew 21,578 -> 32,991 in six days and the cold-start-on-a-large-table hypothesis for `rippling_report_only_pending_v1` looked like it would benefit from a materialised view refresh. Growth was legitimate; the argument for the migration was thin. Would have shipped a schema change to fix a data defect that did not exist.

### Shamrock Foods runs a quarterly rebate programme - one credit per account per quarter

Observed during R-71 Stage 2 vendor-credits recon (2026-09-04): every Shamrock Foods account carries a Q<n>REB<vendor-id> reference-number credit per fiscal quarter, plus monthly <MMM><YY>REB<vendor-id> credits between them. These are earned-volume rebates, not delivery-failure credits, and land two-to-four weeks after the quarter closes.

Concrete FY26 examples:
- TXR - AZ: `Q226REB0149552` $-2,250.44 dated 2026-04-14 (Q2 close); `MAR26REB0149552` $-663.86; `FEB26REB0149552` $-587.96.
- CIN - AZ: `Q226REB0146413` $-2,250.44 dated 2026-04-28 (same Q2 programme, different Shamrock division).

**The rule.** Every Shamrock account should show a quarterly rebate landing within a month of quarter-end. **A Shamrock account that fails to show one is a signal**, not silence - either the programme lapsed for that division, our vendor mapping missed it, or bill.com dropped it on the floor. Watch for `Q<n>REB<vendor-id>` and `<MMM><YY>REB<vendor-id>` reference-number patterns in `billcom_raw_vendor_credits_latest` during quarterly close.

Operationally these are different from short-delivery credits: a rebate is earned volume, a short is a delivery failure. If categorising credits by intent, split on the `REB` reference-number pattern.

---

## Time & Dates

### Vercel runs in UTC - date comparisons need normalization

Date comparisons that work locally fail in production because Vercel's UTC offset shifts day boundaries.

**Fix:** Normalize to start-of-day or end-of-day before comparing.

```javascript
const start = new Date(period.startDate);
start.setHours(0, 0, 0, 0);

const end = new Date(period.endDate);
end.setHours(23, 59, 59, 999);

if (eventDate >= start && eventDate <= end) { /* ... */ }
```

This bug shows up as "the period boundary cron sometimes catches things and sometimes doesn't" - classic timezone-edge symptom.

### Date helpers are duplicated across 10+ files

`formatDate`, `fmt`, `parseDate` are redefined in many files. See `CONVENTIONS.md` for the centralization rule (new code adds to `opsUtils.js`; existing duplicates migrate opportunistically).

### KPI fiscal weeks are MONDAY-anchored from FY_START, not Sunday

`FY_START = 2025-12-29` is a Monday. `labor_actuals.week_start` values are Mondays; the sentinel week reads `2026-06-29 (Mon) .. 2026-07-05 (Sun)`. Every KPI week arithmetic - `weekStartsInRange` in `src/app/kpi/labor/lib/periods.js`, the server actuals overlap filter (`week_start <= end AND week_end >= start`), the trend chart, the budget span - steps in 7-day increments from FY_START, so all week_starts land on Mondays by construction.

A prior handoff doc called this "Sunday-anchored" and a stale comment in `periods.js` still says so. Verified 2026-08-14 against the live table (probe: `.eq("account_key","CIN - OH").order("week_start").limit(5)` returned five Mon..Sun weeks) and against `date(2025,12,29).weekday()` = Mon (0). **Rule:** when writing anything about KPI weekdays, verify against a `week_start` sample from `labor_actuals_latest`, not memory.

---

## Email & Notifications

### Em-dashes in email subjects break encoding

Subject lines with `—` (em-dash) produce encoding artifacts in some email clients - the recipient sees `=?UTF-8?...` garbage in the subject.

**Fix:** Use a regular hyphen `-` in email subjects. Em-dashes in body content are fine.

### Slack webhooks need vendor name and actor email

When Vendor Portal Slack notifications were first written, deactivate/reactivate messages didn't include the vendor name or who triggered the change. This is a known polish gap. When adding a Slack notification, always include:
- Who did it (`actor email`)
- What changed (`vendor name`, `account`, etc.)
- Time/context

A Slack message like "vendor deactivated" tells you nothing in 2 days when you're trying to figure out what happened.

### `invalid_grant: Invalid email or User ID` - four causes, one error string

Gmail service-account impersonation via `google.auth.JWT({subject: "<mailbox>"})` returns `invalid_grant: Invalid email or User ID` from Google's OAuth endpoint whenever the impersonation target is invalid for ANY of four reasons. The error text reads like a DWD authorization problem; the actual cause is often something else. `sendEmailSA` (`src/lib/gmail.js:411-450`) swallows the error in `catch` and returns `"failed"` - silent unless the caller checks + surfaces.

**The four failure classes:**

1. **Cross-domain** - the sender is syntactically a valid email but on a domain the SA doesn't own. `kitchfix@bill.com` at `daily/route.js:274` was this class for ~11 weeks (in-code since 2026-06-17, surfaced 2026-09-03).
2. **Deactivated** - the sender is on the SA's domain but the Workspace user is disabled. `support@kitchfix.com` at every SA sender site for ~3 weeks minimum (all rotated to `kitchfix.admin@` in PR #995 on 2026-09-03).
3. **Non-existent** - the sender is syntactically valid but no Workspace user by that name exists. Typos.
4. **Not on DWD allowlist** - SA exists, user exists, but the DWD row doesn't cover the sender email or the required scope (`https://www.googleapis.com/auth/gmail.send`).

**The investigation checklist starts at step 0 because it's the fastest to rule out:**

0. **Does the sender's domain match the SA's Workspace domain?** If not, class 1 - the sender is invalid regardless of everything else. Fix at the caller.
1. Workspace admin → Directory → Users → is the impersonation target active? If deactivated / missing, class 2 or 3. Fix at Workspace admin.
2. Workspace admin → Security → API controls → Domain Wide Delegation → is the SA's numeric `client_id` listed with the required scope? If not, class 4. Fix at Workspace admin. Fetch the client_id via `scripts/probes/_probe_gmail_sa_client_id.mjs`.
3. GCP console → is the SA itself active / not suspended?

Historical instance: after weeks of silent N1 misses, an isolated probe (`scripts/probes/_probe_n1_gmail_sa.mjs`) surfaced the error string. Every operator-side hypothesis first went to DWD; the DWD row was intact. Real cause was `support@kitchfix.com` deactivation (class 2). N1 + N2 + N3.1 + N3.2 + N3.3 all silently failed for weeks; N2 and N3.3 reached Kevin via their redundant Slack channel, N1 + N3.1 + N3.2 produced zero operator signal.

**Sender rotation is not a one-file edit.** As of 2026-09-03 the codebase had six hardcoded / env-fallback sites referencing `support@kitchfix.com` as a sender. Rotating means editing every site or introducing a shared constant. When adding a new `sendEmailSA` call site, prefer a shared constant over a new local declaration.

**Dual-purpose env variables are cross-domain traps.** `INVOICE_AP_EMAIL` was correctly the AP intake RECIPIENT (`gmail.js:12`) and simultaneously used as the SENDER at `daily/route.js:274`. Same env value, different roles; the sender role broke silently. Split as `INVOICE_AP_TO_EMAIL` (recipient) + hardcoded system sender.

**The general lesson.** An error message that names the wrong root cause is a durable failure shape. `invalid_grant` sounds like a grant problem. Same class as `NULL <> value` postflights passing on the state they exist to catch. Cross-reference: [`An operation that reports success regardless of outcome`](#an-operation-that-reports-success-regardless-of-outcome) in the Debugging method section.

---

## AI / Claude API

### Vendor auto-detect works. Invoice numbers, dates, totals do NOT.

Claude OCR is reliable for vendor identification (matching against a known vendor list). It is **unreliable** for extracting structured numeric fields - invoice number, invoice date, totals.

**Rule:** Always require manual entry for invoice number, date, and total. Treat AI extraction of these as a *suggestion to verify*, not a value to trust. Surface the AI confidence visibly.

### AI calls are slow - design for it

A single Claude OCR call can take 5–15 seconds. Don't freeze the UI. Use skeletons, progress states, or background processing patterns. The Railway nightly catalog match runs in 50-item batches for this reason.

---

## React & Components

### Hook declaration order is a runtime-only failure class

A `useMemo` / `useCallback` / `useEffect` dep array that references a `useState` (or any `const`) declared later in the same component throws `ReferenceError: Cannot access '<name>' before initialization` on first render. Deps are evaluated during render in source order, and `const` bindings are in the temporal dead zone until their declaration line executes.

`next build` cannot catch this - client components are compiled at build but not executed. CI stays green if no Playwright spec loads the affected route. Type checks are silent for the same reason: it's a runtime access-before-init, not a static type error.

**Incident:** F3 save-queue (#378, 2026-07-10). `syncingDates` useMemo at ~:695 read `syncingKeys` in its dep array, but `const [syncingKeys, setSyncingKeys] = useState(...)` sat at ~:906. The route (`/service-calendar`) was down across three merges behind the Coming Soon gate before Kevin caught it in browser. Fix in `fix/sc-f3-tdz-hook-order` hoists the F3 state block to the main state section and adds a Playwright spec (`tests/sc-tdz-hotfix.spec.ts`) that intercepts `/api/auth/session` + the SC data actions so the ServiceCalendar body actually executes.

**Rules:**
- New hooks declare above first use. When inserting a hook, scan the component for existing references and place the declaration above all of them.
- Any hotfix touching `ServiceCalendar.js` requires a dev-server browser load as evidence, not just a passing build. State this explicitly in the PR body.
- The runtime-proof spec is now the guard - keep it green whenever this file changes.

### Extracted-function free variables are the same runtime-only class

Same failure family as the TDZ entry above: `next build` cannot catch it, CI stays green if no spec exercises the render path, and both a per-file grep and a type check look clean. The difference is that the reference lives in an EXTRACTED function - a module-level sibling of the component whose props it renders - and the "usage" and the "prop declaration" are in the same file but in different scopes.

Pattern: a prop added to a component and a usage added to a module-level inner function in the same file look complete when you grep. A per-file grep for `syncingDates` shows both the prop and the usage, seemingly wired. Only executing the render depth catches that the inner function's parameter list never received the prop, and the reference at the usage site is a free variable that throws `ReferenceError: <name> is not defined` the moment that render depth executes.

**Incident:** F3 save-queue DayGrid (#378, surfaced 2026-07-10). `PeriodWorkspace.js` added `syncingDates` to its component prop list (:79) and used it inside the DayGrid callsite (:834), but the `DayGrid` module-level sibling function's own destructure at :658 never received it. Every real-day cell crashed on first render of the drill-in. Masked until #382 unmasked it (the earlier TDZ killed the route before any drill was reachable), then surfaced on the first month click after #382 merged. Fix in `fix/sc-daygrid-syncing-thread` adds the prop to DayGrid's destructure + passes it at the parent callsite, and extends the guard spec past first render to include a MonthCard drill click that asserts `.sc-workspace-grid-row` appears with zero `ReferenceError` accumulated.

**Rules:**
- The guard spec must exercise every render depth a change touches. First render was never sufficient - the drill click is now part of the guard.
- When a prop is threaded to a component that renders sibling/extracted functions in the same file, trace it into each extracted function's own parameter list. Per-file grep for the identifier is necessary but not sufficient - the compilation is clean and the crash only appears at render.
- Route intercept stubs that mock a payload MUST include at least one entry that reaches the render path in question. An all-empty / all-ghost stub silently sails past the live bug and the guard spec is a lie. State the "must include a REAL day" requirement in a comment inside the spec so it can't be simplified into uselessness later.

### A warning comment far from the hazard does not protect the hazard

The `PeriodWorkspace.js` -> `DayGrid` sibling-function trap has hit this file **three times** now under different prop names. After PR-A1 (the first hit) landed, a comment was added at `PeriodWorkspace.js:434-437` at the `<DayGrid>` mount site warning that DayGrid is a sibling function and does not close over PeriodWorkspace's state - so any prop must be threaded explicitly. The next hit (#378 / DayGrid `syncingDates`, entry above) walked past that comment. **PR #1026 (2026-09-04) walked past it a third time**, blanking production for ~40 minutes when a `showToast` prop plumbed to a `<WeekFinalizeControl>` inside DayGrid's body threw `ReferenceError: showToast is not defined` on every drill mount.

The comment is 850 lines from the site of the third bug. A code-read that starts at the mount site (line 1297) does not see the warning at line 434 unless the reader chose to read the whole file end-to-end, which nobody does when the diff is +1 line.

**Rules:**
- **Do not rely on a warning comment as a durable guard.** A comment that has to be read to prevent the bug is trivia; only structure prevents the bug. Comments rot, files grow, edits happen far from the anchor.
- **The durable fix is structural, not documentary.** Either (a) hoist `DayGrid` into its own file so its parameter list is the first thing a reader sees when they open the file, or (b) refactor DayGrid to accept an explicit `finalizeContext` prop object that already threads every WeekFinalizeControl-adjacent prop (showToast, showFinalize, onFinalizeWeek, onRevertFinalize, ...) so the failure mode becomes "you forgot to add it to one object" rather than "you forgot which of thirty parameters this component needs." Both survive future edits by readers who never saw the comment.
- **When you land a comment as a fix for a class of bug, treat it as a to-do for the structural fix, not the fix itself.** The comment buys time; the file split or props-object refactor spends it.

### Never define a function component inside another component's render body

```javascript
// WRONG
function Parent({ data }) {
  const Inner = () => <div>{data}</div>;  // new component every render
  return <Inner />;
}
```

This creates a *new* component identity on every render of `Parent`, which causes React to unmount and remount the entire `Inner` subtree every time. Symptoms: state resets, focus jumps, infinite render loops.

**Fix:** Use a single `content` variable with `if/else`, or extract `Inner` to a top-level component.

```javascript
// RIGHT
function Parent({ data }) {
  let content;
  if (data) content = <div>{data}</div>;
  else      content = <div>Empty</div>;
  return content;
}
```

### Two things computing one idea from different inputs will disagree

Four separate bugs, one shape. The pill number and the hero header and the chart didn't match, because each one derived its own value from its own call, and the calls sourced different projections. When one derive picked up a delta the others hadn't, the surface fractured - "the same number" showed up in three places with three values.

**The rule.** If a UI shows the same idea in more than one place - a summary pill, a hero total, a chart tick, a row footer - the idea must be computed once and passed down to every render site. Every additional call site is a new opportunity for the sources to drift out of sync. See `docs/KPI_PURCHASING_MASTER.md §9B` for the enumerated case list and the "single derive, many renders" contract this rule codifies.

Same class as the pay-segment inflation earlier this quarter: two consumers each running the same aggregation with slightly different filters, disagreeing on the total, both technically "correct" against their own filter. The fix in that case was to fold the aggregation into the derive step so the two consumers pulled the same pre-computed row.

The failure mode to watch for: a code review that reads "pill: `useMemo(() => computePill(data))`; hero: `useMemo(() => computeHero(data))`; chart: `useMemo(() => computeChart(data))`" is a strong smell of this class, especially when `computePill` and `computeHero` both reduce to `data.filter(...).reduce(...)` with different filter predicates. Push the reduce up to one call that returns `{ pill, hero, chart }` and consume the fields, not the raw data.

### The SC toast is per-page, not the shared component

`service-calendar/page.js` renders its own `.oh-toast` / `<SubmissionToast>` via a local `showToast(msgOrObj, type)` provider - it does **not** use `src/components/people/Toast.js`. The rich "recorded" variant is an object payload (`{ variant: "recorded", amount, meals, daysEntered, ... }`); plain toasts are still strings and route through the same `showToast`. Each top-level page owns its own toast provider - Ops has its own too, and their DOM containers are separate.

**Fix:** don't reach for the shared component when adding a new toast on SC. Add to `showToast`'s payload contract and render inside `page.js`. Same shape carries `.oh-toast-container` positioning via a modifier class (SC uses `--sc-center` to sit over the calendar; Ops keeps top-anchored).

### A cache-guarded fetch effect needs the cache in its deps

A `useEffect` whose guard reads a cache object but excludes that cache from its dep array reads a **stale closure**. When a sibling effect clears the cache (e.g. on account switch), the guarded effect re-runs with the OLD cache (key still present → skips refetch), then never re-runs when the cache actually clears (not a dep) → blank view.

```javascript
// WRONG
useEffect(() => {
  if (monthCache[monthKey]) return; // reads stale closure
  fetch(...).then(d => setMonthCache(prev => ({...prev, [monthKey]: d})));
  // eslint-disable-next-line react-hooks/exhaustive-deps
}, [selectedAccount, monthKey]);   // monthCache deliberately excluded
```

**Fix:** put the cache in the deps and drop the eslint-disable. The guard self-terminates (empty cache → fetch → populate → guard hits → stop), so no loop. SC account-switch blank, #332.

### A cleanup-only mount-guard `useRef` is silently broken under StrictMode

Pattern:

```javascript
// WRONG - cleanup-only, no mount body
const isMountedRef = useRef(true);
useEffect(() => () => {
  isMountedRef.current = false;
  ...
}, []);
```

`useRef(true)` initializes `.current` once on first render. Under React StrictMode's dev double-mount (mount → cleanup → mount), the cleanup body runs between the two mounts, setting `.current = false`. **Nothing re-arms it on the second mount** because the effect has no mount body. `isMountedRef.current` stays `false` for the entire life of the page in dev, and every `if (isMountedRef.current)` guard downstream silently short-circuits.

Symptom on SC: a save's `handleSave` short-circuited at its mount guard, skipping the toast, the `monthCache` invalidation, and the `reloadKey` bump - so the drill never refreshed after a save. Every other guard in the same file (13 total) had the same silent-drop behavior, including `setSaving(false)` in `finally` (the "stuck at Saving..." from an earlier PR).

**Fix:** always give the effect a mount body that re-arms the flag:

```javascript
// RIGHT
useEffect(() => {
  isMountedRef.current = true;    // re-arm on (re)mount
  return () => {
    isMountedRef.current = false;
    ...cleanup...
  };
}, []);
```

Prod builds are unaffected: StrictMode's double-invoke is dev-only per React docs. But the guard shape is wrong either way - a real unmount/remount in prod (session flip, error boundary reset) hits the same behavior.

**Class:** grep for `useRef(true)` and for `useEffect(() => () => ..., [])` when reviewing a mount-guard pattern. Two catches, same rule. SC B8b, #501.

### `DayEntryV2`'s "Recorded" success screen is not the toast - and it lies

The SC modal renders its own local success screen at `sc-v2-entry-success-*` classes (`DayEntryV2.js:652-673`) when `justSaved === true`. Layout: `<h3>Recorded</h3>` + `fmt$(summary.revenue)` hero + `{summary.meals.toLocaleString()} meals · {formatDate(day.date)}`. Visually it reads like the `<SubmissionToast>` recorded variant. It is not.

`summary.revenue` and `summary.meals` are computed CLIENT-SIDE in the modal from the operator's just-typed values (`getVal(colIndex) * priceAtDate`, `DayEntryV2.js:382-392`). **The success screen renders on `result.success === true` regardless of what happens next in `handleSave`** - even if `handleSave` short-circuits at its mount guard and never fires its toast, invalidates the cache, or bumps `reloadKey`. The values line up with the server because the operator typed them correctly, not because the client verified against server state.

This is the "confirmation UI is not evidence" corollary from *Debugging method* landing live: an operator sees a plausible success confirmation on the modal, closes it, and the tile / week card / rail hero all remain stale. The confirmation was rendered by a component that has no dependency on the state the save was supposed to update.

**Fix:** when a save appears to have succeeded but downstream state doesn't refresh, verify the surface the write is supposed to touch (tile, week card, rail hero), not the success confirmation inside the modal. Same pattern in `DayDetail.js:1078` (v1 modal's `<h3>Recorded</h3>` head). Both are client-computed and both will lie if the state layer silently fails. SC B8b, #501.

---

## Next.js App Router

### A heavy post-save refetch can race client navigation (nav dead right after a save)

Invalidating the **entire** month cache on save (`setMonthCache({})`) forces every cached month to refetch at once - and because the drill-in fetch effects have `monthCache` in their deps (#332), each write-back re-fires them, producing a burst of (often cancelled) `sc-load` requests. During that burst, `router.push` navigation clicks (`‹ Season`, the period/month stepper) are **intermittently lost** - the header renders and the buttons are enabled, but the click races the churn. Symptom: nav is dead *immediately after a save*, then works after a beat.

**Fix (#338):** scope save-invalidation to only the month(s) actually written, so the refetch is 1-2 months, not the whole cache and its cascade.

**Red herring on record:** a `<Suspense>` boundary around the `useSearchParams()` consumer was blamed for this first (#330 added it as "hygiene," #333 removed it). Removing it was fine - it was unnecessary for a fully-`"use client"` + `useSession` (already-dynamic) page - but it did **not** fix the nav. The cause was always the refetch burst above. Don't re-add the boundary expecting it to matter, and don't re-blame it.

### Same-route `router.push` preserves component state

`selectedAccount` on the Service Calendar (and any similar per-page state) survives an intra-route navigation because Next's App Router does **not** unmount the page component when you `router.push` to a same-route URL - it re-runs the effects with the new query but keeps the tree mounted. A drilled-in `?month=2026-08` view can therefore reset to the season overview by simply clearing the query (`router.push('/service-calendar')`); the URL-sync effect lands on the overview and the account persists.

**Fix:** don't lift `selectedAccount` out of the page or add a "restore account after nav" effect. Just clear the query. Wired on the Service TopNav item in #347 - same-route click on `/service-calendar` from a drilled-in view `preventDefault()`s and pushes the bare route.

### A stepper/nav gated on async-loaded data reads as "broken," not "loading"

A drill-in stepper disabled on `!periodRanges` (loaded at the end of an auth → account → `sc-year-summary` chain) looks dead on cold refresh - the header paints before the data lands, so the disabled arrows read as broken.

**Fix:** render a loading affordance (skeleton range/phase + `aria-busy` on the stepper wrapper) while the data is pending, so it reads "loading." SC nav-refresh, #330.

---

## Tooling & File Operations

### `str_replace` requires exact whitespace match

When using `str_replace` to edit code, the `old_str` must match character-for-character including indentation, tabs vs. spaces, and trailing whitespace. A mismatch fails silently or produces a "string not found" error.

**Fix:** Run `grep -n` to find the line, view the exact bytes, then construct `old_str` from that view. Don't reconstruct from memory.

For sweeping token replacements (e.g., renaming a variable across a file), `sed` is more reliable than repeated `str_replace`. Verify with `grep` after.

### Never move files via VS Code drag-and-drop when they have relative imports

Dragging a file in the VS Code explorer triggers automatic import-path updates that frequently miss cases - `../utils` becomes `./utils` cleanly, but cross-folder moves often break.

**Fix:** Use `mv` in the terminal, then `rm -rf .next` before `npm run dev` to clear Next.js's cached module graph.

```bash
mv src/components/old/Thing.js src/components/new/Thing.js
# manually update imports
rm -rf .next
npm run dev
```

### `rm -rf .next && npm run dev` is the rebuild incantation

When something is "stuck" - old code running, hot reload not picking up changes, weird import errors - clear the `.next` cache before suspecting a deeper bug. 80% of "this should work but doesn't" turns out to be stale build cache.

### Positional-arg drift on shared helpers rots silently

When a shared helper is called positionally from many sites, signature drift (caller adds an extra arg, or the helper drops one) does NOT throw. JavaScript silently maps args left-to-right and drops or undefines the extras. When the helper also (a) catches and returns `{success: false}` instead of throwing and (b) callers do `await Promise.all(...)` without inspecting returns, the silence becomes total. The bug lives in production for as long as the underlying state stays observable-only-after-effect.

**Canonical example**: pre-PR-#59, `dashboard/route.js` called `updateCell(token, COLLECTION, "news_interactions", \`C${row}\`, "TRUE")` against a 4-arg `updateCell(accessToken, spreadsheetId, range, value)`. The tab name landed in the `range` slot; the intended `C${row}` landed in the `value` slot; the real value was silently dropped as the unbound 5th arg. Every cell update wrote the intended range string into A1 of the tab. The bug lived in production for ~2 months. Full forensics in `docs/BUSINESS_NOTES.md` under the PR #59 entry.

**Defenses**:
- Prefer named-arg / object-arg calls for helpers with 3+ parameters: `updateCell({ accessToken, spreadsheetId, range, value })` is drift-resistant.
- Helpers that mutate production data must throw on error, not return a status object that callers can ignore.
- During helper consolidation, walk every call site and confirm signature alignment - do not trust grep counts alone.

**Lesson generalized 2026-05-29** during the `docs/folder-audit` cleanup; specific PR #59 incident captured in `BUSINESS_NOTES.md`.

### Dual-context modules cannot use `@/` aliases; `next build` green does not prove a CLI runs

Any module imported by BOTH the Next.js app AND a plain Node CLI (a `scripts/*.mjs` entrypoint) is a **dual-context module**. Next's webpack resolves `@/` via `jsconfig.json`; native Node ESM does not - it treats `@/lib/foo` as a nonexistent npm package and fails at import time with `ERR_MODULE_NOT_FOUND`.

**Symptom**: `npx next build` passes, then the nightly cron dies immediately with `Cannot find package '@/lib' imported from src/lib/.../<module>.js`. The build proves the webpack context only.

**Fix**: In any file reachable from `scripts/*.mjs`, use relative imports with explicit `.js` extensions:

```javascript
// Wrong - dies in Node CLI:
import { DOLLAR_COVERAGE_FLOOR } from "@/lib/kpi/floors";

// Right - works in both contexts:
import { DOLLAR_COVERAGE_FLOOR } from "../kpi/floors.js";
```

**Discipline**: any PR touching a module reachable from `scripts/` must smoke-run the affected CLI (`node --env-file=.env.local scripts/<cli>.mjs --dry-run`), not just `next build`. To sweep the graph, `grep -rn "from ['\"]@/" src/lib/` then cross-check against every `scripts/*.mjs` import chain - reachability is transitive.

**Incident 2026-08-12** (kpi C6.1 → C6.2 hotfix): `src/lib/labor/deriveActuals.js` gained `import { DOLLAR_COVERAGE_FLOOR } from "@/lib/kpi/floors"`. `next build` green, A5 scratch replay green, C6.1 merged. Post-merge attended derive died with `ERR_MODULE_NOT_FOUND` - the CLI import path was never exercised by any pre-merge check. Tonight's 07:00 UTC nightly would have failed silently until someone read the workflow logs. Sweep of the whole graph also surfaced pre-existing broken CLIs (`_audit_sc_api_shape.mjs`, `_probe_p3_*_verify.mjs`, invoice probes) whose dataStore/serviceCalendar.js, dataStore/inventory.js, and invoiceActions.js import chains hit `@/` - documented but not fixed here because those files live in danger zones.

---

## Auth & Permissions

### User OAuth tokens for Drive uploads is a security bug

If you use a user's OAuth token to upload a file to Drive, the upload only works if that user has Drive access to the target folder. In a multi-user system this means invoices uploaded by a chef and invoices uploaded by a director can land in different places, depending on who has what permission.

**Fix:** All Drive uploads use the service account. Always. There is no exception.

```javascript
// WRONG - uses user token
await drive.files.create({ auth: userOAuth, ... });

// RIGHT - uses service account (helper handles auth internally)
await uploadInvoiceImage(serviceAccountClient, ...);
```

### Drive API + shared drives requires `supportsAllDrives: true`

Any `drive.files.*` operation (copy, get, list, update, delete) against a file that lives in a shared drive - e.g., CJK Foods - silently returns `File not found` if `supportsAllDrives: true` is not set in the request options. The API returns 404 even when the calling principal has been shared as Editor or Content manager on both the source and the destination. The error message is identical to "the file genuinely doesn't exist," which is misleading.

This affects: anything using `google.drive()` directly. The Sheets API (`sheets.spreadsheets.*`) is unaffected - it has its own shared-drive handling internal to the call.

**Fix:** Add `supportsAllDrives: true` to every Drive API request.

```javascript
// WRONG - returns File not found on shared-drive files
await drive.files.copy({
  fileId: sheet.id,
  requestBody: { name, parents: [folderId] },
  fields: "id, name",
});

// RIGHT
await drive.files.copy({
  fileId: sheet.id,
  requestBody: { name, parents: [folderId] },
  fields: "id, name",
  supportsAllDrives: true,
});
```

**First seen:** 2026-05-13, building the `/api/cron/backup-sheets` route. Cost: ~30 min of "share dialog must be wrong" diagnosis before realizing the SA already had access and the flag was the issue.

### Historical: `SHEET_IDS.INVENTORY` was `process.env.INVENTORY_SHEET_ID || ""`

**Fixed 2026-05-13.** `SHEET_IDS.INVENTORY` is now a hardcoded literal matching the pattern of HUB, COLLECTION, GAME, GL_CODES, and AI_LINE_ITEMS.

The old pattern (`process.env.INVENTORY_SHEET_ID || ""`) created two issues: (1) running `node -e` to inspect `SHEET_IDS` outside Next.js produced an empty string because Node's `require` doesn't load `.env.local` - misleading anyone debugging; (2) routes that imported `SHEET_IDS.INVENTORY` directly worked in Next.js runtime but silently broke if the env var was missing.

**Fixed in PR #51 (2026-05-18):** `src/lib/inventoryActions.js` now imports `SHEET_IDS.INVENTORY` consistently. The local `const INVENTORY_SHEET_ID = process.env.INVENTORY_SHEET_ID;` shim at L12 was deleted; 94 call sites across the file were converted to `SHEET_IDS.INVENTORY`. Original-state note: prior to PR #51, this file reached the sheet via the env var directly (~80 call sites of inconsistency).

**Lesson worth keeping:** if you find a "weird empty string" while debugging, check whether you're inspecting code inside the framework's runtime context vs. a bare `node -e` shell.

// WRONG - uses user token
await drive.files.create({ auth: userOAuth, ... });

// RIGHT - uses service account (helper handles auth internally)
await uploadInvoiceImage(serviceAccountClient, ...);
```

### Token refresh sometimes returns a new refresh token, sometimes doesn't

Google's OAuth refresh response *may* include a new `refresh_token`, or it may not. The auth code in `src/lib/auth.js` handles this:

```javascript
refreshToken: refreshed.refresh_token ?? token.refreshToken,
```

If a user's session goes weird ("RefreshTokenError"), this is usually the cause. They should sign out and sign back in to re-issue both tokens.

### Conditional `CRON_SECRET` check fails open if the env var is unset

The cron auth pattern in `/api/cron/backup-sheets/route.js:70-75` gates the check on `CRON_SECRET` being defined:

```javascript
if (
  process.env.CRON_SECRET &&
  authHeader !== `Bearer ${process.env.CRON_SECRET}`
) {
  return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
}
```

If `CRON_SECRET` is missing from the environment, the auth check is skipped entirely and the route becomes publicly accessible. Production has the env var set so this is fine in practice, but it's a fail-open pattern that's easy to miss - any future env-var rotation that leaves a gap exposes the cron.

**Fix (for any new cron route):** prefer fail-closed.

```javascript
if (!process.env.CRON_SECRET) {
  return NextResponse.json({ error: "CRON_SECRET not configured" }, { status: 500 });
}
if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
  return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
}
```

**Surfaced:** Stage 0 audit of `backup-sheets`, 2026-05-15. Existing crons left as-is - not worth a defensive change for routes that work in prod today. Apply the fail-closed pattern to new cron routes.

---

## Git & Workflow

### `git checkout -b` failure leaves you on the previous branch - silently

If `git checkout -b newbranch` fails because the branch already exists, git stays on whatever branch you were on (usually `main`). The error scrolls off-screen mid-flow, and subsequent commits land on the wrong branch silently. You then `git push -u origin newbranch` - git happily pushes the *empty* feature branch (which still matches origin/main), while your real work sits orphaned on local main.

**Symptom:** PR opens with zero changes, or with the wrong commits. `git log --oneline --all` shows the feature branch pointing somewhere unexpected.

**Fix:** Always `git status` before `git commit`. The branch name is the first line - a one-second check that catches this and a dozen related footguns.

**Recovery if you've already committed to the wrong branch:**

```bash
# Move local branch pointer to current HEAD (where your commit lives)
git branch -f wrong-branch HEAD

# Reset main back to origin/main
git reset --hard origin/main

# Push the now-correct branch
git push --force-with-lease origin wrong-branch
```

**First seen:** 2026-05-13, mid-Phase-1 push day. Cost: ~10 min of git gymnastics. The lesson is cheap; the bug is annoying.

### Authored-but-uncommitted is not a state

Six PR 8a files were written, tested-in-thought, reported as delivered in the session summary, and lost to a working-tree reset without ever reaching a branch. When the follow-on session opened, `git log --all` on any path matching the promised files returned zero commits and the only surviving artifact was a 10-line stash of a docs edit. Everything else - the migration, the sync script, the helper lib, the workflow - had to be rebuilt from the design notes.

**Realised on 2026-08-04.** The interim between sessions did an implicit reset (branch switch, worktree flip, or IDE-driven checkout - the reflog only shows the outcome). Untracked files in `docs/migrations/`, `scripts/`, and `.github/workflows/` did not survive.

**The rule:** any file worth reporting as done is worth committing to a branch immediately. Draft PR, WIP commit, `git stash push -m` - anything that produces a SHA. Commit incrementally: after each file, not at the end. A WIP commit is cheaper than a lost file. "It is in the working tree" survives nothing that touches HEAD.

**Branch drift is a real failure mode.** During PR 8a's rebuild a parallel commit on `fix/sc-admin-price-lock` (Kevin working in another worktree) flipped this worktree's branch between the branch cut and the first commit; one PR-8a commit landed on the wrong branch before it was noticed. The ad-hoc guard `test "$(git branch --show-current)" = <expected> && git add ... && git commit ...` catches this when you remember to type it, but only then. A standing pre-commit hook was tried and reverted: any hook file lives in the working tree, so a checkout to a branch without the file (`main`, an unrelated feature branch) silently disables the guard - a hook that vanishes when you switch branches is not a guard. If a standing enforcement is wanted, it needs an install location outside the working tree; that is its own decision, not a piece of PR 8a.

### Applied-in-Studio-before-committed leaves production ahead of the repo

sc-39 (2026-09-03), sc-40 (2026-09-03), and sc-41 (2026-09-03) were all pasted into Studio and executed against production from a local file that had never been committed to any branch. `git log --all -- docs/migrations/sc-4?-*.sql` returned zero commits. Anyone cloning `main` in that window got a schema that did not match production and, in sc-41's case, a builder that would throw on the missing column because the code changes were uncommitted too. The migration gate CI workflow (`.github/workflows/migration-gate.yml`) exists to stop merging code before applying the migration - it does NOT stop applying a migration before committing it, which is the failure that hit three times in one session.

**Realised on 2026-09-03.** Kevin's question "what PR carries the sc-40 + sc-41 changes?" surfaced the state - both migrations live in production, neither had a PR, neither had a commit. Same drift pattern as the "Authored-but-uncommitted is not a state" entry above, one class harder to catch: a working file that got EXECUTED against a real system does not leave a git artifact behind.

**The rule.** Once you paste a migration into Studio, before running any other command:
1. `git add docs/migrations/sc-XX-*.sql`
2. `git commit -m "sc-XX: <what the migration does>"` on the current feature branch. WIP commit is fine.
3. Only then paste and execute in Studio.

If you have already applied without committing, the recovery is the same three steps - the untracked file is still on disk, just add it, commit it, push it. The production state is unaffected. The archive is what needs the fix.

**Do NOT wait for "the PR" to include the migration.** The PR is downstream of the commit. A file that was executed against production but exists only in the working tree is one `git reset` or worktree flip away from becoming a phantom migration - real in production, invisible in git, no record of who applied it or why. `git blame` returns nothing for a file that never got committed.

### A status check not in the required-status-checks list blocks nothing

Adding a check via a `.github/workflows/*.yml` file wires the workflow to run. It does NOT enforce the check on merge. Enforcement lives in the branch-protection ruleset (`GET /repos/.../rulesets/<id>`) under `parameters.required_status_checks`. A workflow that runs and fails on every triggering PR while its name is absent from that list is decorative - authors see the red X, merge past it, and the failure teaches nobody anything.

**Bit us on 2026-09-01 -> 2026-09-04.** The `Generated blocks match code` check in the `Design doc drift gate` workflow was wired in PR #940 at 2026-09-01 17:45 UTC. The first CSS change that broke it (65 `.opd-app` tokens landing in `src/app/opd/opd.css`) merged at 19:26 UTC the same day - **100 minutes later**. The gate ran on that PR, failed visibly on the PR page, and merged anyway because `Generated blocks match code` was not in the `main protection` ruleset's `required_status_checks` list. It then failed silently on ~15 more PRs across 71 hours before an unrelated PR (R-71 #1016) prompted a look at the failing check and PR #1018 regenerated the doc.

**The rule.** Adding a status-check workflow is a two-step operation:

1. Land the workflow in `.github/workflows/*.yml` on main.
2. Add the exact check name (as it appears in the PR's checks tab) to the branch-protection ruleset's `required_status_checks` list. In the classic UI: Settings -> Rules -> ruleset -> "Require status checks to pass" -> Add.

A workflow that runs but is not required is not a guard. Kevin's Migration gate pattern demonstrates the correct shape: workflow + required-status-check + owner-only comment-driven flip. Copy the shape when adding any new mandatory pre-merge check.

**Adjacent:** even a required check needs `strict_required_status_checks_policy: false` if the workflow is path-filtered, so PRs that don't trigger the workflow (check absent from the SHA) can still merge. The intranet's `main protection` ruleset already has this set. Verify the setting before making a path-filtered workflow required, or every unrelated PR blocks on a check that never ran.

---

## Testing & CI

### Auth state is environment-scoped - cookies don't cross domains

A `tests/.auth/user.json` generated by signing in at `localhost:3000` will NOT authenticate against `kitchfix-intranet.vercel.app`. NextAuth session cookies have a domain attribute; the browser refuses to send `localhost`-scoped cookies to a `.vercel.app` host. Result: tests visit production, see no session, bounce to `/login`, and fail with "expected pattern: not /sign-?in|\/login|\/api\/auth/i".

**Fix:** Regenerate auth state against the actual target environment.

```bash
rm tests/.auth/user.json
PLAYWRIGHT_BASE_URL=https://kitchfix-intranet.vercel.app npm run test:e2e:setup -- --headed
# manually log in, click Resume in Inspector
```

The `auth.setup.ts` URL regex must also be flexible (matches any `^https?://[^/]+/` rather than hardcoded localhost), which it now is - but worth checking if regenerating future test environments.

**When this bites:** CI was previously green, now suddenly failing on the home dashboard test with login-redirect symptoms. Either the cookies expired (Google's schedule) or someone regenerated against the wrong environment.

## CSS

### A component rendered outside its token scope loses its styling

CSS custom properties are inherited across the DOM tree, not across the source-file tree. A rule that reads `background: var(--sc2-toast-bg)` resolves against the CLOSEST ancestor that defines `--sc2-toast-bg`. If no ancestor defines it, the var falls through to the default (nothing), and the computed style silently reads as `rgba(0, 0, 0, 0)` / `0px` / `none`. No console noise, no warning; the rule "is applied" per DevTools, and does nothing.

**Third hit of this shape this week** (2026-09-08). Same class as the `.scav-f label` bug earlier in the week and the `.sc-monthcomplete-ring svg` motion-cleanup descendant-selector spill: a component that mounts outside its expected scope loses the guarantee its author assumed.

**The toast incident.** `.sc-toast-container` is deliberately mounted at the `.oh-app` shell in `page.js:230` (comment at `toast.css:15` explains why: escape any scrolling overflow so it can be viewport-fixed at bottom-center). The SC v2 design system's `--sc2-*` tokens are defined on `.scv2`, which lives INSIDE `ServiceCalendar` at `.sc-root`. So the toast rendered ABOVE its token scope. Kevin's live-prod DevTools inspection:

```
--sc2-toast-bg is defined on: .scv2
  resolves on .sc-workspace : #101b2d
  resolves on .oh-app       : (undefined)
  resolves on :root         : (undefined)
```

Result: `background rgba(0,0,0,0)`, `padding 0px`, `border-radius 0px`, `box-shadow none`. Toast rendered as bare white text far below the page content. Every class was on the element; every rule was in the stylesheet; every var lookup returned nothing.

**Two fixes; pick with reasoning:**

1. **Add the scope class to the outlier component's container.** `<div className="sc-toast-container scv2">`. Smallest possible diff. Preserves the deliberate scoping decision (v1 SC surfaces like Financial + Ops intentionally don't get v2 tokens). Each future outlier component pays the same one-word cost.
2. **Promote the tokens to `:root`.** Durable if MANY components mount outside `.scv2`. Undoes the intentional design-system boundary — any v1 surface at app level would inherit v2 values by default, which is what the scoping was preventing.

**We picked #1** (2026-09-08 toast fix). The design-system boundary is deliberate architecture, not an accident to route around. Root-promotion also has a large blast radius: promoting all 20 `--sc2-*` tokens the toast uses (colors, sizes, weights, spacing) would leak v2-specific values into every surface at app level.

**How to catch this class before the operator does:**

- **Any component mounted at the app-shell for viewport-fixed positioning needs its style scope carried up with it.** Toast, modals with portals, tooltips, popovers - all render OUTSIDE the parent that defines their tokens.
- **When adding a new fixed-position overlay: at authoring time, DevTools -> Computed on the live element -> check every `--*` referenced in the stylesheet resolves.** If any resolve to nothing, the container is above their scope.
- **A `probe-*` Playwright spec cannot catch this by grepping the DOM classes.** The classes will be correct. The rule that would catch it is `getComputedStyle(el).backgroundColor !== "rgba(0, 0, 0, 0)"` on the toast element — an actual CSS-resolved check, not a class-presence check.

**Cross-references.** Same class of "component leaves its expected scope" as:
- React sibling-function scope trap (this same file, above): `PeriodWorkspace.js` / `DayGrid` — three hits.
- CSS descendant-selector spilling into a nested element: `.sc-monthcomplete-ring svg` (motion cleanup, PR-K) rotated the nested check-icon SVG along with the ring, turning a check into a chevron. Same shape: something that assumes a scope but doesn't check.

### `border-radius` is silently ignored under `border-collapse: collapse`

A `<table>` styled with `border-collapse: collapse` (the default in most component libraries) will silently discard `border-radius` on the table itself, on `thead`, on `tbody`, and on `tr` and `td` corner cells. No warning, no console noise, no DevTools indicator - the rule appears in the computed styles panel with the correct value and does nothing. Corners render square.

**Why.** `border-collapse: collapse` merges adjacent cell borders into a single border shared between two cells. That merged border has no owner and no independent corner geometry, so the browser has nowhere to apply the radius. `border-collapse: separate` (each cell keeps its own borders) is the mode `border-radius` actually works under.

**The three workarounds, in order of preference:**

1. **`border-collapse: separate` + `border-spacing: 0`** on the table. Restores independent cell borders (the space between cells stays zero, so it looks collapsed), and `border-radius` starts working on the outer table and the corner cells. Requires targeting `tr:first-child td:first-child` for top-left, etc., because there's no `table > tbody > border-radius` inheritance.
2. **Wrap the table in a rounded container with `overflow: hidden`**. The container carries the radius; the table stays `border-collapse: collapse`. Cheap and reliable when you only need outer rounding.
3. **`clip-path: inset(0 round <radius>)`** on the table. Works but interacts oddly with box-shadow and can clip focus rings on interactive cells.

**Bit us on 2026-09-04** while polishing an overview table's outer corners - rules were in the stylesheet, DevTools showed the computed value, corners stayed square. Diagnosis took twenty minutes because the "computed style says the rule is applied" reasoning path is the wrong one; the rule was applied and ignored.

### Module prefix collisions are real - `oh-inv-` vs `oh-inv-mgmt-`

Two Ops Hub modules - Inventory (legacy) and Invoice Capture - both use the `oh-inv-` prefix. The newer Inventory Manager uses `oh-inv-mgmt-`. When working in any of these three, double-check which file your CSS is going into and whether your class name collides.

**Fix when adding new prefixes:** Make them clearly distinct (`oh-inv-mgmt-` not just `oh-im-`). Prefix collisions cause hard-to-debug visual bugs because the wrong module's styles win specificity battles.

### Print CSS strips document design unless you preserve color and claim every `@page` margin box

Two failure modes that together produce "print preview looks like raw unstyled data" in the doc-format arc:

1. **`color: #000` in the `@media print` block cascades to every heading** and kills the navy hierarchy. Headings collapse to flat black, the brand voice is gone.
2. **Browsers default to NOT printing background fills.** Callout boxes (the colored ANCHOR / NOTE / CRITICAL blockquotes) lose their fills entirely and survive only as a left border. Tables lose their header background.

**Fix:** never set `color: #000` on the print body - let the screen heading colors carry through. Add `print-color-adjust: exact` (plus the `-webkit-` prefix) to the body, every callout blockquote variant, and table headers:

```css
@media print {
  body {
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
  }
  blockquote.callout-anchor,
  blockquote.callout-note,
  blockquote.callout-critical,
  blockquote.callout-warning,
  th {
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
  }
}
```

**Related: Chrome's print header/footer (date, URL, page number) cannot be reliably killed from CSS.** Claiming all the standard `@page` margin boxes (including `@top-center` with `content: ""`) suppresses the defaults under normal conditions. But if the user toggles "Headers and footers" ON in the print dialog, Chrome injects them regardless of what the stylesheet says. There is no pure-CSS guaranteed kill switch.

**First seen:** 2026-06-17 doc-format arc (STD-001 v1.2 print/PDF pipeline). Cost: a full polish PR to find both rules.

### Tailwind is imported but is NOT the system

`globals.css` imports Tailwind v4 as a utility backstop. The primary styling system is vanilla CSS with prefix-isolated classes. Don't write Tailwind-first components - they break the prefix-isolation guarantee and create a mixed system.

### An undefined CSS token NAME fails silently, exactly like a `var(..., fallback)`

D1 stripped every `var(--x, fallback)` literal so phantom tokens could not hide. An undefined token NAME leaks through the same crack: `.kpi-hero-n { font-size: var(--size-hero) }` when `--size-hero` is not declared resolves to inherited (the body font size) with no console warning. On the KPI hero this rendered as a 16px "money leads" hero next to 24px metric cards - a visible inversion but only if you eyeball the DOM.

**Six phantoms found by mechanical scan in #665** (`--size-hero` -> should be `--size-display`; `--action-primary-fg` -> should be `--action-primary-text`; the entire `--lb-*` family - `--lb-hero`, `--lb-h2`, `--lb-h3`, `--lb-caption` - was consumed by `kpi.css` but never declared in `tokens.css`).

**The guard:** every `var(--x)` used in `src/app/kpi/kpi.css` must have a matching `--x:` definition in `tokens.css`, `kpi.css`, or `globals.css`. Run on every KPI push:

```bash
python3 - <<'EOF'
import re
used = set(re.findall(r'var\(\s*(--[a-zA-Z0-9-]+)', open('src/app/kpi/kpi.css').read()))
defs = set()
for f in ['src/app/tokens.css','src/app/kpi/kpi.css','src/app/globals.css']:
    try: defs |= set(re.findall(r'(--[a-zA-Z0-9-]+)\s*:', open(f).read()))
    except FileNotFoundError: pass
print(sorted(used - defs) or "CLEAN")
EOF
```

Must print `CLEAN`. Related SC scope trap in the same defect class: `.scv2`-scoped tokens (`--sc2-*`) resolve to nothing outside `.scv2`; the H6 hotfix on `kpi-cmd` was that same crack in a different shape.

### CSS custom-property calc() resolves at DECLARATION site, not at USE site

Declaring a scaled token like `--kpi-cmd-h: calc(60px * var(--kf-scale))` at `:root` bakes `calc(60 * 1) = 60` into the value the browser inherits down the tree. Setting `--kf-scale: 0.9` on a descendant does NOT re-resolve the ancestor `--kpi-cmd-h` value; the descendant just sees the same 60 it inherited. The `--kf-scale` variable only reaches the calc when the calc itself is INSIDE the descendant's declaration scope.

The trap: a scale layer at `:root` that "should" reach every subtree via a `.foo { --kf-scale: 0.9 }` rule silently does nothing. Verified via computed styles: `getComputedStyle(wrap).getPropertyValue("--kpi-cmd-h")` returns `calc(60px * 1)` on the wrap even after wrap sets `--kf-scale: 0.9` on itself.

**The fix - SC's `.scv2` pattern.** Publish the scale variable at `:root` as a documented default, but REDECLARE every scaled token INSIDE the scope selector where the scale flips:

```css
:root { --kf-scale: 1; }                      /* house default; documented */
.kpi-app {
  --kf-scale: 0.9;
  --kpi-cmd-h: calc(60px * var(--kf-scale));  /* re-resolves against 0.9 */
  --kpi-ctl-h: calc(34px * var(--kf-scale));
  /* ... every scaled token repeated at this scope ... */
}
```

Now the calcs resolve against the `.kpi-app` scope's `--kf-scale`, and every descendant reads the scaled value.

**Verification pattern.** A quick headless probe (works against any page that loads the module CSS - even an auth-gated one where the CSS is loaded but the shell doesn't hydrate) confirms the wiring:

```js
// inject an inline calc against --kf-scale at the target scope -
// getComputedStyle resolves it against THAT scope's --kf-scale
const el = document.createElement("div");
el.style.cssText = "height: calc(60px * var(--kf-scale))";
target.appendChild(el);
getComputedStyle(el).height  // 54px inside .kpi-app; 60px at :root
```

**First seen:** 2026-08-17 KPI scale layer PR (#686). Cost: caught by the C1 parity harness before merge; would have shipped as "the 0.9 flip does nothing" defect otherwise.

### The Ops Hub screen typeface disagrees with the design system doc

`docs/DESIGN_SYSTEM_REFERENCE.md:316` (Captain's log 2026-05-05) records: *"Inter locked as canonical screen typeface; Mulish demoted to print/PDF only."* Reinforced at line 205: *"Pre-Service Materials (print): Exception - has its own illustration system using Mulish font."* Reinforced again in `src/app/tokens.css:31` inline comment: *"screen body = Inter; Mulish is print/PDF only (Pre-Service Materials pipeline)."*

**Code contradicts the doc.** `src/app/ops/css/ops-shared.css:30` still defines `--oh-font-body: "Mulish", -apple-system, sans-serif;` and applies it at `.oh-app` (`ops-shared.css:47`). Every top-level Ops Hub page wraps its tree in `.oh-app`:

- `src/app/ops/page.js` (the Ops Hub landing)
- `src/app/service-calendar/page.js` (all SC surfaces)
- `src/app/financial/page.js`

That means every surface inside those three pages resolves Mulish for body text unless a nested element explicitly opts back to `var(--sc2-font-ui)` or `var(--font-ui)`. Five ops CSS files reinforce `font-family: var(--oh-font-body)` on their own root scopes (`ops-executive.css`, `ops-inventory.css`, `ops-invoice.css`, `ops-labor.css`, `ops-vendor.css`).

**Only one surface opts back to Inter today**: the SC v2 entry modal via `src/app/service-calendar/v2/entry/dayEntryV2.css:19` (`.sc-v2-entry { font-family: var(--sc2-font-ui); }` where `--sc2-font-ui` = `--font-ui` = Inter). That is a workaround, not a fix - the workspace lockup, weeks list, day tiles, month cards, and everything else on SC still inherits Mulish. Playwright `getComputedStyle` on `.sc-workspace-band-sum` returned `Mulish, -apple-system, sans-serif` on 2026-08-17 (PR-H1 audit).

**Real-fix cost.** Flip `ops-shared.css:30` from `"Mulish"` to `"Inter"` (one line). Any Ops Hub surface intentionally on Mulish would need to opt in explicitly. Unknown risk on the five reinforcing ops files - most likely they inherit the flipped value without incident, but a proper P2 sweep should audit each one before flipping. Tracked as `SR-Mulish-drift` in the design audit ledger.

**Related:** PR-H1 (#689) removed JetBrains Mono from the entry-ledger rail; PR-H2 (#TBD) does the same on the FinalizeOverlay Pre-tax total. Both PRs left the workspace-vs-modal Mulish/Inter split intact because it is broader than either PR's scope.

### The Ops Hub carries two toast primitives - deliberately, for now

The Service Calendar owns one shared toast component at `src/app/service-calendar/toast/Toast.js` (introduced PR-K, 2026-08-18). It is the reference implementation for post-action confirmations across the SC surface: single shape, dark bottom-centre, icon-carried tier, auto-dismiss at 5s with pause-on-hover, Undo replaces Close on reversible actions, progress bar bulk-only.

The Ops Hub and Financial pages continue to use the older `oh-toast` primitive defined at `src/app/ops/css/ops-shared.css:461-463` and consumed by:

- `src/app/ops/page.js:148-149`
- `src/app/financial/page.js:90`

**This is a deliberate inconsistency, not an oversight.** Kevin ruled 2026-08-18: *"the pilots train on the Service Calendar within weeks and neither of those pages is in that path; widening this turns polish into a cross-module refactor with a much larger regression surface."*

**Rule for future work:** when Financial or Ops gets a polish pass and their toasts come into scope, the SC `Toast` component is the reference implementation. Copy the shape, tokens (`--sc2-toast-*` in `src/app/tokens.css:456-459`), and behavior; do not build a third variant.

**Related:** PR-K also retired three older SC-specific confirmation surfaces (`SubmissionToast` / `SaveConfirmation` / cream "No service recorded" block) - those are gone. Only `oh-toast` remains as the second primitive, and only outside SC.

---

### `AppSkeleton` is the app-wide loading primitive; KPI's `SkeletonBoard` is a deliberate exception

The loading-unification arc (PRs #1050 + #1052, 2026-09-08) established one rule:

> **Skeletons make no claim; spinners and empty states both make wrong ones.**

Every page-scoped loading treatment across People, Directory, Playbook, Ops Hub, Financial, and the SC admin surfaces routes through `src/components/loading/AppSkeleton.js` (`variant="portal|list|grid"`). SC's own `src/app/service-calendar/skeleton/SkeletonSurface.js` is the SC drill-workspace variant of the same shimmer discipline. SC's `Ribbon` per-stat shimmer follows the value, not the outer `isLoading` signal - if the value is present, render it; if not, shimmer.

**KPI (`/kpi/labor`, `/kpi/overview`, `/kpi/purchasing`) intentionally keeps its own `SkeletonBoard` primitive.** It matches KPI's card-grid layout with a shimmer-and-ghost pattern (cold load shows skeleton; refetch shows prior board at reduced opacity with a skeleton overlay). The KPI state machine (`loadState = idle | loading | refetching | loaded | error | auth` via `StateBox` variants) has no analogue in AppSkeleton, and being a different primitive is not a defect worth a PR before training.

**Rule for future work:**
- Any NEW page-scoped loading treatment: use `AppSkeleton` or extend its variants. Do not add a new spinner. Do not render "-" / "Loading..." text / a real-looking zero during a load.
- Action-scoped inline spinners (`oh-btn-spinner`, submit-in-flight pills) are OUT of this rule - they are per-action affordances, not page-scoped loading states.
- Cold-hydration seams (`page.js` `.oh-spinner` in SC + Ops) also OUT - they run BEFORE React attaches, so no skeleton primitive can replace them.
- **Do not "unify" KPI's `SkeletonBoard` into AppSkeleton.** Kevin ruled 2026-09-08: *"KPI stays as-is. Its SkeletonBoard works; being a different primitive is not a defect worth a PR before training."* This is a documented exception, not an oversight.

**Related:** the arc landed alongside a code comment on `page.js:186`'s `.oh-spinner` naming it as the one surviving spinner in the SC subtree (pre-hydration seam). Comment names the handoff to SkeletonSurface so a future cleanup does not delete it or add a second spinner elsewhere.

---

## Service Calendar

### SC PDC phases: the "Camp Name" column is the source of truth, not meal-count inference
PDC developmental phases (Spring Training, Extended, ACL/FCL, Instructional, etc.) are RECORDED in a "Camp Name" column in the legacy SC spreadsheets, typed per-day by operators - for 3 of the 5 PDCs (CIN-AZ, TXR-AZ, TBR-FL, all CLEAN). Do NOT infer phases from meal-count step-changes for these accounts; read the recorded column. Two PDCs do NOT record (TBJ-FL uses the column for one-day event flags; STL-FL's "Homestand" column is blank) - those need inference + Kevin confirmation. The full recorded calendars + the alias->canonical vocabulary are in `SC_PDC_PHASES.md`. The naming is per-operator and inconsistent ("ACL" vs "FCL", "Instructs" vs "Camps"), so any phase model needs an alias->canonical map, not a clean enum.

### SC actuals revenue uses a per-account CONTRACTED discount, not the projected/sticker price
Do NOT assume one price per service. Each account's Actuals-tab prices differ from its Projections-tab prices by a contracted discount: CIN-AZ actuals = 70% of projected; TBR-FL MiLB actuals = 75% of projected (the 25% amortization discount, still active in 2026). Major League services are NOT discounted. Any revenue calc that needs to match the P&L or the invoice MUST apply the actuals (discounted) rate to actuals, not the projected rate. Using sticker prices for actuals overstates revenue and reproduces the exact "data doesn't match KPIs" failure of the old KPI tool. Money-model authority: `SC_MONEY_MODEL.md`; per-account detail in `SC_BILLING_MODEL_AUDIT.md`; workbook evidence in `SC_REVENUE_LENSES_MEMO.md`.

### The shifted-input backfill trap
A data-transformation migration that computes new column values from an existing column MUST verify the existing column's SEMANTIC PROVENANCE at run time, not just its column name. sc-8b assumed sc_service_prices 'projected' rows held workbook sticker prices; between the docs' authoring and the migration's run, an out-of-band correction (2026-06-16 Price Review v3) had already moved those rows to the post-SF invoice rate. sc-8b's `projected × 0.70` therefore applied a SECOND SF discount, and every CIN-AZ / TXR-AZ / TBR-FL MiLB day since read 30/20/25% too low on actual_revenue for 15 days before detection. **Rule:** the migration should have opened with `SELECT price FROM sc_service_prices WHERE service_id = 'CIN-AZ-MiLB-Breakfast' AND effective_date = '2026-01-01'` and REFUSED to run unless the value matched the assumed sticker $18.42. Fix landed as `sc-8c`. Timeline: `SC_MONEY_ALIGNMENT_REPORT.md` Part 4.

### Out-of-band Supabase corrections MUST be recorded same-day in the repo
Manual SQL edits made directly against production Supabase (via Studio or CLI) must be captured the same day, either as a proper migration file OR as a dated note in a discoverable place (this doc, or a `docs/migrations/OUT_OF_BAND_CHANGES.md` register). The 2026-06-16 CIN-AZ price correction was correct and intentional, but it was documented only in a passing comment inside `_seed_sc_from_xlsx.mjs:440-450`. Nine days later a well-intentioned migration (sc-8b) ran a computation against the correction's target and produced a subtle 30%-of-revenue understatement that nobody caught for two weeks. **Rule:** if you SQL-edit a table that another process might read or transform, either land it as a migration (with a header explaining the intent) or add a `Captain's log` entry here dated + linked - do not leave the record in a script comment.

### Price editor swallow-bug pattern (resolved 2026-09-02, UI-side; API-side spec'd)
On 2026-06-17 a direct-SQL correction row landed in `sc_service_prices` for TBJ - FL / Other / Media Meals with `price = $16.00` and `notes = "Cost basis correction: actuals tab = $15"` - the number in the note didn't match the number in the price column, and the correction Kevin intended never took effect. The row was fixed 2026-09-02 by UPDATE of the 2026-01-01 canonical row to $15 and DELETE of the 2026-06-16 orphan.

**Three proofs the current admin UI cannot repeat this shape:**

1. `src/app/service-calendar/admin/PriceEditPanel.js:104` computes `priceChanged = newPriceRounded !== null && newPriceRounded !== currentPrice`; line 112 gates `canSave` on `priceChanged` truthy. The Save button stays disabled if you leave the field at the current value while typing a note describing a different value.
2. The retired `ServiceConfig.js` UI (superseded 2026-06-18 by `b3ab907`) never populated the `notes` field on the sc-config-update payload; its route translation at `fb10d13:src/app/api/service-calendar/route.js:413` built `{ type: "price", serviceId, newPrice: Number(c.to) }` only. Any 2026-06-17-era UI write landed with `notes = NULL`.
3. The 2026-06-17 row's `created_at` (`15:59:49.493659+00`) does not fit either UI era; the surrounding intentional cost-basis batch (11 CIN + 9 TXR + 4 TBR rows with "% of full rate" notes) all share a single `created_at` of `2026-06-16 20:02:48.975263+00` - identical to the microsecond, i.e. one INSERT statement executed via Studio / a script. The Media Meals row is the same authoring style.

**The API-side gap is NOT closed.** `sc-config-update` (`src/app/api/service-calendar/route.js:735+`) validates `effectiveDate`, `reason`, `requestedBy` but does NOT: reject `c.to === c.from`, validate `c.from` matches the currently-stored price (no optimistic-lock check), or validate `c.to` is numeric-positive. A hand-crafted POST or a stale browser tab can still write the same shape. See `docs/PROJECT_DASHBOARD.md` backlog entry "sc-config-update server-side validation gap" for the spec.

### CPI / escalation price updates land in PG via the admin backdate flow, never in sheets
The legacy Service Calendar workbooks carry in-cell escalation machinery (`=22.25*(1+$E$362)` in TBJ-FL, `=24.98*1.039` in CIN-KY, `=X * 0.7` on CIN-AZ actuals for the SF% mechanic, etc.). That was correct for the sheet era; PG is canonical now. A new CPI-escalated price is a NEW `sc_service_prices` row with a later `effective_date`, written via the admin price editor (fenced backdate mode landed PR #224). Do NOT copy escalated numbers from sheet cells and paste them into PG - the sheet numbers may already be double-escalated, mid-recalculation, or blocked by a formula error. Read the operative rate from Price Review v3 (or its successor doc) and enter via admin.

### SC flat-fee accounts: revenue is NOT per-meal, and the fee is phase-aware prorated
Flat-fee accounts (STL-FL, the MLB flat-fee accounts) do not compute revenue from headcount x price - their per-meal prices may be $0 by design (STL-FL flipped to $0 on 2026-06-16). STL-FL's $1.4M annual fee is spread PHASE-AWARE across the 13 periods in the P&L: **P1 $45,553 · P2 $171,367 · P3 $407,375 (peak) · P4 $132,755 · P5-P9 $98,915 each (FCL plateau) · P10 $57,267 · P11 $52,061 · P12 $39,047 · P13 $0** (source: `PFS Service Fees 2026.xlsx` Accrual Schedule; verified 2026-07-17; year total $1,400,000 EXACT). The original GOTCHAS phrasing ("P1 $45,553 · P3 $407,375 peak") was CORRECT. An intermediate reversal (pricing-summit CONFLICT_REGISTER A-9 / D-3, filed 2026-07-14) argued GOTCHAS was stale, but that finding was based on a broken R25 transcription in `docs/pricing-summit/PL_2026_APPENDIX.md` that was missing the P1 = $45,553 cell and shifted every downstream period one column to the left; the appendix and downstream cites were corrected 2026-07-17. Drive flat-fee revenue from the fee-schedule / P&L allocation, not from meal math. Detail in `SC_BILLING_MODEL_AUDIT.md` and `sc_fee_schedule`.

### SC role data lives in the `contacts` table, not in code (and not in the empty `users` table)
Intent-aware / role-based logic should read `contacts.role` (free-text job titles - Executive Chef, Sous Chef, CEO, VP Operations, Regional Director East/West, etc.), NOT the hardcoded `SC_ADMIN_EMAILS` list and NOT the `users` table (which exists but is EMPTY). All 8 hardcoded SC_ADMIN emails match their `contacts.role` exactly. `contacts.role` is free-text, so map known strings to a controlled vocabulary. `user_accounts` is 1-account-per-user (no multi-account rows); a director's "home" account is their `user_accounts` row, and role drives whether they land on that account (floor) or the year overview (leadership).

### SC classifier: per-meal zero and homestand zero mean opposite things
Per `docs/SC_MONEY_MODEL.md` and owner ruling 2026-07-09, the `classifyDayStatus` function in `src/lib/dataStore/serviceCalendar.js:~183-216` treats a zero actual count differently depending on account shape - a **deliberate asymmetry**.

- **Per-meal accounts** (CIN-AZ / CIN-KY / TBJ-FL / TBJ-NY / TBR-FL PDC / TXR-AZ): all-zero actuals -> status `"no-service"` (planned off day; the classifier can't distinguish this from a Sunday that was never touched, and by ruling both read as beige/complete). Line 205: `if (s.hasAct && !s.anyNonZeroAct) return "no-service";`.
- **MLB homestand accounts** (CIN-OH / STL-MO / TXR-TX-H/V): all-zero actuals on a GAME day -> status `"entered"` (a zeroed game is a **recorded cancellation** - chef marked the game rained out, and that's operational data worth surfacing as green). Line 199-200: `if (hs.dayType === "GAME") { if (s.hasAct) return "entered"; ... }`.

Both branches were touched by SC-066/077/078 (mark-no-service + entry-aware classifier). The `s.hasAct` check discriminates in both branches; the semantic difference is what a saved zero MEANS on that account shape. Do NOT "harmonize" this - it's the correct model.

### SC uses silent `.catch(() => {})` / `catch {}` in specific tolerable-failure spots - do not extend
The Service Calendar has SEVEN sites intentionally swallowing errors with `.catch(() => {})`, `.catch(() => null)`, or a bare `catch { /* comment */ }`. Enumerated 2026-07-09:

- `src/app/service-calendar/page.js:60` - hero-image fetch (cosmetic; failure is OK).
- `src/app/service-calendar/ServiceCalendar.js:792` - month prefetch inner `.catch(() => null)` mapping per-fetch failures to a sentinel so `Promise.allSettled` can filter them out.
- `src/app/service-calendar/ServiceCalendar.js:806` - month prefetch outer `.catch` (best-effort; the real load fires on click regardless).
- `src/app/service-calendar/ServiceCalendar.js:809` - `catch { /* ignore */ }` around `cancel(idleId)` in the idle-callback cleanup (env-polyfill guard against a missing `cancelIdleCallback`).
- `src/app/service-calendar/ServiceCalendar.js:1029` - bulk-write per-day `catch { /* continue */ }` inside the `handleBulkSave` loop (one day failing shouldn't stop the N-1 others; failure surfaces via the successCount toast copy).
- `src/app/service-calendar/ServiceCalendar.js:1087` - second bulk-write per-day `catch { /* continue */ }` inside `handleBulkConfirm` (same rationale as :1029 for the custom-values path).
- `src/app/service-calendar/admin/AccountEditor.js:124` - admin config fetch on mount (cosmetic in an already-open modal).

These are **exceptions**, not the pattern. When you add a new fetch to SC, do NOT copy this pattern - the default is "surface the error via `showToast(err, 'error')`." The silent sites are the specific carve-outs above; anything new that catches silently needs a comment explaining why.

### SC migrations in `docs/migrations/*.sql` run at MERGE time (not deploy time), and Vercel does not run them for you
When a PR carrying a `docs/migrations/*.sql` file merges to main, Vercel builds + deploys the code that references the new table/view. **The SQL does NOT run automatically.** Kevin runs it manually in Supabase Studio.

**The #367 sc-9 incident (2026-07-09):** #367 landed `sc-9-day-note-entries.sql` (create the notes-ledger table) alongside the code that queries it. The code deployed immediately on merge; the SQL was run hours later. Between merge and `sc-9` apply, every SC month-load hit a 500 querying a missing table.

**Rule:** if your PR touches `docs/migrations/*.sql`, EITHER
- run the SQL in Supabase Studio BEFORE merging (safest); OR
- add a defensive feature flag / try-catch in the code that reads the new table, so the code degrades gracefully until the SQL runs; OR
- coordinate with Kevin so he runs the SQL immediately on merge.

The sc-1 silent-gap incident (2026-06-12) is the classic form of this class of failure - see `docs/MIGRATION_PROJECT_CLOSEOUT.md` §E. The sc-9 case is the same pattern in a smaller blast radius.

### Post-close-out sc- silent-gap history (2026-07-11, 2026-07-12) - the discipline broke around the rule

Two more incidents in the same class landed inside 48h. Both are captured here so the pattern is documented outside individual PR bodies.

- **sc-16 (2026-07-11)**: PR #403 landed the sc-16 reader (`SELECT ... has_homestand_schedule ... FROM accounts`) before the sc-16 migration ran in Studio. Every `accounts` SELECT returned 500 - the column didn't exist yet. Revert (PR #404) then reland (PR #406) after Kevin applied the SQL. **This incident triggered the CLAUDE.md rule "Migration-gated PRs open as DRAFT"** so a future migration-dependent PR cannot merge synchronously without Kevin confirming the SQL is applied.

- **sc-17 (2026-07-12)**: same failure class, but this time THROUGH the draft rule. The sc-17 PR opened as DRAFT correctly, but was flipped to ready-for-review and merged before the SQL had rolled in Studio. The draft state is discipline - flipping it is a one-click action; there's no mechanical check that the SQL is applied before the PR becomes mergeable.

**Migration gate SHIPPED (2026-07-12, PR #416)**: `.github/workflows/migration-gate.yml` emits a `Migration gate` status check on every PR. Job A (`pull_request`) diffs against the merge-base for added `docs/migrations/*.sql` - none -> pass instantly (common case, zero friction); any -> FAIL with a summary listing the files + the canonical confirmation phrase. Job B (`issue_comment`) matches any comment containing `applied in Studio: YES` from `author_association == 'OWNER'`, resolves the PR head SHA, and emits a `Migration gate` check_run as success on that SHA via the Checks API. Per-SHA reset: any subsequent push re-runs the scan on the new head, so a confirmation never outlives the code it confirmed. Once Kevin adds `Migration gate` as a required status check on the `main protection` ruleset, migration-bearing PRs are mechanically unmergeable until the canonical confirmation fires - flip-and-merge is dead as a failure class.

**Lesson**: a rule that depends on a single flip is a rule that will break exactly when it matters. Turn the check into something the CI can enforce.

### SC account-switch abort semantics: six-cache clear + `inFlightControllersRef.abort()` move as a unit
`src/app/service-calendar/ServiceCalendar.js:489-505` clears six caches on account change (`data`, `yearData`, `monthCache`, `periodRanges`, etc.) and calls `inFlightControllersRef.current.abort()` in the same effect. This is the account-switch race defense: without it, a stale in-flight sc-load resolves after the switch and repopulates the new account's month view with the previous account's data. **Rule:** if a future refactor (e.g. the W9 `useScData` hook extraction planned in `SC_REDESIGN_PROGRAM_SCOPE.md`) splits these fetches into a hook, the abort + cache-clear block MUST move as one unit. Splitting them - abort in one place, cache-clear in another - reopens the race. The block is small, high-signal, and documented; do not "clean it up" by scattering it.

### SC `?clientToday=YYYY-MM-DD` is load-bearing for isPast / isLocked anchoring
Both `sc-load` and `sc-year-summary` accept a `?clientToday=YYYY-MM-DD` query param carrying the operator's local calendar date. It anchors the server's `isPast` / `isLocked` classification (route.js:78-94 parses; the loaders consume it via `parseClientToday`). Without it, the server uses its own UTC clock and misclassifies days for operators west of UTC around the midnight boundary. **Rule:** any new SC data-fetch path (a refactor into a hook, a new endpoint, a redesign shell) MUST forward `?clientToday=` on the request. Missing it will not produce a hard error - it produces silent wrong-day classification for a few hours around midnight, which is precisely the class of bug that ships and gets caught by an operator two weeks later.

### SC layout-derived truth is the defect class PR-E was built to fix, and it can survive server-side checks
PR-E (2026-08-14) replaced client-side "count what is rendered" week completeness with server-authoritative `weeksMeta[monday].complete` because reading truth off the visible grid mis-classifies boundary weeks in month view. The E8 paint-gate on the same branch caught the ghost-cell **overlap tag** carrying the same defect: `PeriodWorkspace.js:1189-1211` derived "this month" from the row's leading cell (`anyDate.slice(0, 7)`) instead of the view month, so the Jul 27 - Aug 2 boundary row in Aug month view emitted `"2 days in August"` (the two Aug cells, counted from July's perspective) instead of `"5 days in July"` (the five July ghost cells, from August's perspective). Every server-side check on the branch had passed - the numbers were right, only the label was wrong.

**Rule:** when a client renders a boundary row across two months (or two periods, or two homestands), derive "which side is the CURRENT view" from the view's OWN bounds - a passed prop, an ancestor context, or the URL param - NEVER from a cell's date. Layout-first cells rotate under you the moment the grid boundary moves. Fix landed in the E8 follow-up: added `periodRange` through `<DayGrid>` and computed `viewMonth = periodRange.start.slice(0, 7)`.

**Detection:** paint-level Playwright with a text assertion on the eyebrow chip caught it. A DOM-count test would have missed this - the count was right, only the text was wrong. The E8 spec in `tests/pre-e8/e8-battery.spec.ts` is the reference.

### CSS dead-class analysis MUST verify dynamic producers before deletion
A static `grep` for `className="foo-bar"` will not find `` `foo-bar--${var}` ``, `` `foo-${kind}-baz` ``, or `[data-state="x"]` selectors. This repo uses that dynamic pattern heavily on the SC surface. During W0 of the SC Redesign Program (PR #459), a Q8 dead-CSS audit run on static grep flagged ~124 "dead" classes across 12 files - the number that landed in `SC_REDESIGN_AUDIT.md`. At W1 deletion time (PR #460), producer-grep verification found roughly 90% of those were FALSE POSITIVES: the entire `stateLegend.css` file, the entire `seasonStepper.css` file, the `.sc-daysq--{state}` family, `.sc-daysq-badge--*`, `.sc-daysq-milb-glyph--*`, `.sc-daysq-dn-pill--*`, `.sc-cat--*`, and (catastrophically) `.oh-sc-coming-*` - which IS the LIVE production Coming Soon gate for non-admin users. Deleting that set would have broken every non-SC_ADMIN's SC landing surface. **Rule:** before deleting any "unused" CSS class from this repo, grep for `` `<class-prefix>--${ `` in .js/.jsx (template-literal producers), `[data-*=` selectors, and `class=\"<prefix>` in HTML strings. Only classes with zero producer of any kind are safe. Q8's audit table is a candidates list, NOT a deletion checklist; the W1 correction note in `SC_REDESIGN_AUDIT.md` is the authoritative post-mortem.

### Measure a view the way the route calls it - and know that fixing one join reorders the whole plan
The `rippling_report_only_pending_v1` view (from `purchasing-8-report-precedence.sql`) was measured at ~250ms during phase-two acceptance - as an eight-period aggregate read from an in-code probe reproducing the view logic client-side. The route calls it differently: `WHERE account_key = '<key>' AND purchased_at BETWEEN <start> AND <end>`. Under that filter shape, the SAME view took **12,507 ms** and 500'd on the ALL FYTD portfolio load in production. Every other FYTD load carried 5-7 seconds. The measurement Kevin wanted (which was different from the measurement I ran) was never done, so the 250ms number sat in the PR body as evidence for a query shape that was never tested.

That's half the lesson. The other half surfaced during the fix.

**purchasing-9** added an expression index on `SUBSTRING(external_id, 1, 24)` matching the view's WHERE clause. Post-index EXPLAIN ANALYZE: **still 11,140 ms.** Same plan as pre-index. The planner rejected the index because the view materialised the api-prefix set via a CTE + HashAggregate + Nested Loop Anti Join, never probing per-row against an index.

**purchasing-10** rewrote the view to `NOT EXISTS` so the planner would lift the substring comparison to an Index Scan. It did - 224 index probes at ~7μs each, ~160ms total for the anti-join. Fix worked at the join level. **But the runtime went to 21,164 ms - nearly double the pre-fix time.**

Why: the NOT EXISTS rewrite reordered the plan. In the CTE-based version, the anti-join fired first (`4,954 → 314 rows`), and `label_to_account` (a 14-row DISTINCT ON CTE that Postgres inlined) joined against 314 rows. In the NOT EXISTS version, the planner joined `rl × label_to_account` first, then anti-joined - so `label_to_account` computed 4,954 times instead of 314. A DISTINCT ON + Sort inside a nested loop = ~4ms × 4,954 iterations = ~20 seconds. Fixing the anti-join made a different bottleneck dominant.

The third amend added `WITH label_to_account AS MATERIALIZED` - a Postgres 12+ hint that forces one-shot materialisation. That collapsed the runtime to **172 ms** (73x from the starting 12,507 ms). The whole plan then looked right: CTE computes once (14 rows), outer nested loop against 224 anti-join candidates, index scan closes it.

**Rule:** measure a view the way the route actually calls it - one WHERE clause, one EXPLAIN ANALYZE against production, not an in-code probe of the view's logic. The planner reads the SQL, not the intent.

**Second rule:** a query plan is a whole, not a set of independent parts. Fixing one join reorders the rest. Verify the new plan end-to-end after any structural rewrite - a fix that closes one bottleneck can open another that dominates the total. Row identity + EXPLAIN ANALYZE + wall-time sweep on the shape production runs. Do not merge on "the index is now being used" - merge on "the total execution time is under target and the plan reads clean."

**Fourth instance of the measurement half of this lesson** on this project: PostgREST 1000-row cap (measured one page, extrapolated to all), four-slot chart (measured one range, extrapolated to all), walk at 16.5% (measured one filter value, extrapolated to all), and now this - measured a view in aggregate, extrapolated to filter-shape reads. The pattern: measure ONE context, assume ANOTHER. The plan-reordering lesson is new, but it belongs to the same family: fixing one part in isolation and assuming the rest holds.

### A URL parameter that looks like it works and is silently ignored
`src/app/kpi/purchasing/page.js` read `account`, `start`, and `end` from the URL search params, and nothing else. When `?preset=<kind>` was in the URL with no explicit `start`/`end`, the `preset` parameter was completely ignored, and the code fell back to `defaultStart` / `defaultEnd` - which are the CURRENT PERIOD's dates. So `?preset=fytd` rendered P9 data. `?preset=last_4wk` rendered P9 data. Every preset URL rendered the current period regardless of what the URL asked for.

This was invisible for months for one reason: **the `RangeMenu` picker resolves the preset client-side and calls `router.replace` with `?start=X&end=Y`, not `?preset=X`.** No real user navigating via the picker ever landed on a preset URL. The URL parameter was a leftover pattern that only external agents (bookmarks, hand-crafted URLs, probe sweeps) actually exercised - and the ones that did got the current period silently instead of an error.

The gap surfaced during the R13 -> R14 arc when an S2-mandated dual-URL screenshot sweep captured `?preset=fytd` screenshots that showed P9 data while `?start=<FYTD>&end=<today>` screenshots showed FYTD data. **R14's PR body had 66 screenshots as evidence; half of them were of the wrong range**, and the acceptance battery signed off on all of them.

**Rule:** every URL parameter the page reads has a schema; every parameter it does NOT read should either 404, warn, or be canonicalized on mount (`router.replace` to the shape the page actually understands). Silent fallback to a default is what makes a broken URL look like a working one. The fix landed 2026-08-27 in the same PR that added S2's dual-URL sanity check.

Related: the SSR hydration mismatch on every preset URL (`Hydration failed because the server rendered text didn't match the client`) is a separate defect - `today = new Date()` differs SSR vs CSR - and was NOT resolved by the preset canonicalization. Independent.

### Supabase Studio parses a whole batch before executing it (sc-38 lesson, 2026-09-02)

Studio's SQL editor parses the entire pasted batch before it starts executing statements. A migration that `ADD COLUMN foo` in statement 1 and references `foo` in an `INSERT` or a `DO $$ ... $$` block later in the same paste fails with `column "foo" does not exist` even though the ALTER precedes the INSERT lexically. The parser resolves column references at parse time, not at execution time.

sc-38 hit this: the DO block postflight referenced `export_excluded` in a `WHERE export_excluded = false` predicate. Parser bound the identifier before the ALTER ran; whole batch rejected. Had to apply in three paste-and-run steps: (1) ALTER + constraints, (2) INSERTs, (3) DO block.

**Rule:** any migration that adds a column and then uses that column (in a WHERE, an INSERT payload, another CHECK, or a DO block) must ship as **separate paste-blocks with a checkpoint between**. Header comments should mark each block explicitly (`-- STEP 1: paste + run` / `-- STEP 2: paste + run`) so Kevin doesn't grab the whole file at once. The file itself can still contain the full sequence for readability, but the apply protocol is stepwise.

### `sc_config_changelog` is not a substitute for `sc_service_prices` when computing price windows

The 2026-09-02 precision recon's verify block used `LEAD(effective_date) OVER (PARTITION BY entity_id ORDER BY effective_date)` on `sc_config_changelog` to compute the window each rounded price row was operative for. **The changelog only carries rows the recon changed.** Boundary rows that already sat at 2dp (never rounded → never inserted into the changelog) were invisible to `LEAD`, so windows extended past the real boundary and captured actuals that belonged to a different (untouched) price era.

Concrete cases: (a) CIN - OH has JAN sticker rows at `$25.95422` but a JUN override at `$0` (2dp, not in changelog). Verify block extended JAN's window to end-of-history, attributed all-year actuals to JAN, over-counted by $10.68. (b) TBJ Fun $$$$ Allocated has JAN at 5dp but a JUN row at 2dp; same mechanism, over-counted by $29.32. (c) CIN - AZ MLB Breakfast has a 4th 2dp price row on 2026-06-18; JUN17's window extended past it, captured 224 units that belonged to the JUN18 row, over-counted by $0.85.

**Rule:** window math over price history reads `sc_service_prices` (all rows for the service, regardless of whether they'd be touched by the current operation), not `sc_config_changelog` (change log only). The changelog is an audit trail; it's not the source of truth for effective-dated pricing state.

### Latest-effective-price is not the same question as canonical-January-price

The 2026-09-02 precision recon initially read `SELECT DISTINCT ON (sp.service_id) sp.price FROM sc_service_prices WHERE effective_date <= CURRENT_DATE ORDER BY sp.service_id, sp.effective_date DESC` - the "latest operative price per service" pattern. Kevin's preflight predicate was `WHERE effective_date = '2026-01-01' AND price_kind = 'projected'` - the "canonical January row" pattern. The two answer different questions.

They diverge on the 52 of 105 services that carry **two projected rows** - a January projection rate + a June cost-basis rate (see next entry for the reason). "Latest" returns the June row; "January canonical" returns the January row. Different prices, different revenue-delta impact numbers.

The recon's report reversed the direction of the season-revenue delta on CIN-AZ (predicted `+$274.87`, actual `-$54.60`) and TXR-AZ (predicted `-$87.64`, actual `+$148.75`), and omitted the 4 MLB projections-driven accounts entirely because their operative-latest price is `$0` and got filtered out by the sub-cent predicate. Kevin caught it at preflight time when the row count (71) diverged from the recon's (55).

**Rule:** when writing a recon of a change that targets a specific `effective_date`, match the recon's query predicate to the mutation's predicate. Don't use "latest per service" if the mutation touches a specific date; use the same `WHERE effective_date = ...` filter. Read what the mutation will write, not what the view is currently returning.

### Two-rate price model: January = full projection; June = actuals after service-fee net

`sc_service_prices` carries **two projected rows per service on the CIN-AZ / TXR-AZ / TBR-FL MiLB stack** (52 of 105 services total). This is by design, not drift:

- **`effective_date = '2026-01-01'`, `price_kind = 'projected'`**: the FULL projection rate (Sebastian's sticker rate; what appears on projection reports).
- **`effective_date = '2026-06-16'`, `price_kind = 'projected'`**: the ACTUALS rate with the account-specific service-fee percentage NETTED OUT (CIN-AZ 70%, TXR-AZ 80%, TBR-FL MiLB 75%). This is what invoices bill at.

Both rows are correct. The `sc_daily_revenue` view's LATERAL joins the latest applicable price per date, so pre-Jun-16 actuals bill at the sticker rate and Jun-16-onward actuals bill at the net rate. Historical revenue self-heals through the view.

The MLB projections-driven accounts (CIN-OH, STL-MO, TXR-TX-H, TXR-TX-V) carry a similar two-row pattern but with the June row at `$0` because per-meal actuals-side pricing is not billed on those accounts (they invoice via projected_count × sticker rate; actuals are unused for revenue).

**Do not "fix" the two-row pattern as if it were drift.** Do not delete the June rows to consolidate. The pattern is documented at `SC_MONEY_MODEL.md`; the 2026-06-16 correction batch that created these rows is at `docs/GOTCHAS.md` "Out-of-band Supabase corrections" (2026-06-16 note) and `_seed_sc_from_xlsx.mjs:440-450`. If a future recon reads only one of the two rows and reports a "gap", that's the recon at fault, not the data.

---

## Captain's log

*Add new entries here, dated, with symptom and fix.*

- **2026-05-05** - Initial gotchas captured from working memory: currency parsing, UTC dates, em-dashes, AI reliability ceiling, React inner components, str_replace whitespace, file moves, Drive auth boundary, prefix collisions.
- **2026-05-05** - Date helper note trimmed to a pointer to `CONVENTIONS.md` (the centralization rule lives there; this doc just flags the symptom).

- **2026-05-13** - Auth state from `storageState` is environment-scoped. NextAuth session cookies are domain-locked to the URL where login happened - a `user.json` generated against `localhost:3000` does NOT work when tests target `kitchfix-intranet.vercel.app`. The browser refuses to send cookies cross-domain, NextAuth sees no session, middleware bounces to `/login`. **Fix:** regenerate `tests/.auth/user.json` against the target environment using `PLAYWRIGHT_BASE_URL=https://kitchfix-intranet.vercel.app npm run test:e2e:setup -- --headed`. Cost: 30 minutes of CI failure debugging before realizing cookie domain was the issue. See `docs/TESTING.md` "Refreshing the auth state secret" for the full procedure.
- **2026-05-13** - Three new entries from Phase 1 push day: (1) Drive API + shared drives requires `supportsAllDrives: true` - found while building `/api/cron/backup-sheets`. (2) `SHEET_IDS.INVENTORY` is an empty string footgun - real ID resolves from env var. (3) New "Git & Workflow" section with `git checkout -b` silent-failure recovery - committed to main by accident mid-bump, ~10 min recovery.
- **2026-06-16** - Two entries surfaced during Phase A A4 (OPD projection executor) review: (1) projection swap is non-atomic - relationships + surfaces delete-then-insert can leave a table empty if the delete succeeds and the insert fails (Supabase REST has no `BEGIN..COMMIT`); local JSON backup is the rollback net. (2) `archive_document` re-archive behavior is unverified because the diff skips already-archived rows; not a current risk but worth knowing if future code bypasses the diff.
- **2026-06-16** - Phase A A7: SousAI Drive ingestion retired. A5 swapped `embedDocument` to read from resolved MDX (`extractMdx`) instead of the Drive Docs API; A7 deleted the now-orphaned Drive path (`src/lib/sousai/extract.js` + the Layer-2 dev rig `scripts/sousai-extract-and-chunk.mjs`). The `documents.readonly` and `drive.readonly` SA scopes leave the codebase with that delete. **Intentionally still present:** the `documents.source_drive_id`/`_es` columns and the reader's Drive iframe fallback in `SlideOverReader.js`/`route.js` - they back the reader until their own separate retirement (post-A7 doc-cleanup pass). The broad `drive` scope in `src/lib/sheets.js` and `src/lib/auth.js` is the standing scope-permissiveness finding, unrelated to A7.
- **2026-06-17** - Two entries from the doc-format arc + the OPD Command engine scoping: (1) Print CSS strips document design unless `color: #000` is avoided on the print body and `print-color-adjust: exact` is set on the body + callout variants + table headers; Chrome's print header/footer cannot be reliably killed from CSS when the user has "Headers and footers" toggled on. (2) `documents.status` is NOT NULL with no schema default, which breaks the preserve-by-omission pattern that works for the other overlay fields - fix is conditional include via `mdxToDocRow(fm, existing)` so MDX seeds on insert and the existing PG row preserves on update.
- **2026-06-24** - New Service Calendar section from the SC lens-vision investigation: (1) PDC phases are RECORDED in a "Camp Name" column for 3 of 5 PDCs - read it, do not infer (`SC_PDC_PHASES.md`). (2) Actuals use a per-account contracted discount (CIN-AZ 70%, TBR-FL MiLB 75%), not sticker price - matching the P&L requires applying the discount. (3) Flat-fee accounts (STL-FL, MLB flat-fees) drive revenue from the fee schedule / P&L allocation, not from per-meal math. (4) Role data lives in `contacts.role` (not the empty `users` table, not the hardcoded `SC_ADMIN_EMAILS`); intent-aware landing keys off that column.
- **2026-08-21** - Six entries landed from the purchasing pre-build audit: (1) PostgREST 1000-row cap - paginate + order every full-set read; hit `ref_accounts`, S1h pay-segments, `_probe_salary_s2`, and multiple probes silently. (2) Both Rippling and bill.com v3 silently ignore date filters; assume dropped until row-count proves otherwise; bill.com v2 `/bills/filtered` exists for this reason. (3) bill.com `/vendors` ignores `start=`; cursor-walk via `nextPage` only. (4) A structural verify proves nothing FLOWS - INV-P8c/Ruling 4 and G6 Phase 2 both shipped green structural checks against empty tables; new tables need structural + grant + post-sync row-count checks. (5) A date rule ran on a single-date table (INV-P8c 2026-08-20 `rippling_report_seen_txns` sync-date collapse); date-window rules now assert `assertTxnDateHasMultipleValues` before running. (6) Two things computing one idea from different inputs - pill + hero + chart fractured four times in this quarter; §9B of `KPI_PURCHASING_MASTER` codifies "single derive, many renders."
- **2026-08-28** - **Rippling parent identifiers live in two ID spaces; the join key is embedded, not stored.** `rippling_raw_spend_lines_latest.parent_txn_id` is a 36-char UUID (the `spend_transaction.id` from the Spend Insights API). `rippling_report_seen_txns.parent_txn_id` and `rippling_report_txns_latest.parent_txn_id` are 24-char Mongo hex ObjectIDs (the "Transaction ID" column from the custom-report CSV). **These do not overlap - they are disjoint identifiers for the same charge.** The 24-char hex the derive uses to bridge the two sides is extracted from `rippling_raw_spend_lines_latest.external_id` (the token before `__`), via `parentIdFromExternalId()`. Comparing `rippling_report_seen_txns.parent_txn_id` against `purchasing_actuals.source_bill_id` (which is the 36-char UUID again, populated from `r.parent_txn_id`) shows 0 overlap and looks like a namespace mismatch. **It is not a mismatch.** The 24-char extracted from `external_id` overlaps `rippling_report_seen_txns.parent_txn_id` at ~47% on the current corpus (5,318 / 11,215 API parents), which is where the report-arbitration precedence actually finds its match. If a probe or an assertion appears to prove report-side ID overlap is zero, the probe compared the wrong field - re-run against the extracted parent_hex before concluding anything is broken.
- **2026-08-28** - **Ruling 4's scope is same-API pair detection only.** Ruling 4 groups rows in `parentAgg` by `(merchant, cents)` within `rippling_raw_spend_lines_latest`, sorts by txn_date, and flags adjacent pairs within 5 days. It requires **both members of the pair to exist on the API side.** Report-arbitration precedences 1 and 2 (both-in-report / earlier-in-report) do fire when the pair exists on the API side and the report-seen set has one or both parents - the 3,983-per-night arbitration count in the derive summary is real, not silent-false-default. **What Ruling 4 cannot see:** an auth that lands in the API and a settled entry that lands in the report at the SAME parent_hex, where the API never received a settled companion line. There is nothing to pair. On the 2026-08-28 corpus this shape sat 56 rows deep on the board as pending, quietly, with their settled twins already coded on the report side. **Ruling 6 (`report_coded_at_same_parent`) is the cross-source complement.** It fires per API row whenever `rippling_report_txns_latest` has a non-sentinel category at the same parent_hex - exact key, no site/amount/date fuzz. See `scripts/purchasing_rippling_sync.mjs` around the Ruling 6 seed block for the shape.
- **2026-08-25** - Two entries from the walk-completeness PR: (1) A page cap without a completeness check is a silent truncation waiting to happen - the walk must know whether it finished. Symptom: `purchasing_rippling_sync.walkSpendLines()` exited on `pageNo === MAX_PAGES_HARD` and returned `ok: true` with no signal that the cursor had not been exhausted. This is the fourth instance of the same shape on the project: the PostgREST 1000-row cap (paginated reads), the four-slot chart truncation (fixed range width), and now this. **Rule:** every paginated walk in the sync scripts must (a) track a `cursor_exhausted` flag that flips true only when the endpoint returns no `next_link` or an empty page, and (b) return `ok: false` when the page cap is reached without the cursor exhausting. A run that hits the cap fails loud; the derive that follows never applies against a partial set. See `purchasing_rippling_sync.walkSpendLines`'s completeness block for the pattern. Sweep of the other paginated walks in the sync scripts (`rippling_sync.walkKind` had the check, `purchasing_billcom_sync` chart_of_accounts / ref_vendors / bills did not - flagged in this PR body, deferred to its own PR). (2) INV-P14's finding that `updated_at_gte` is honoured on `spend_transaction_line_item_zo` **does not reproduce**. Direct re-measurement 2026-08-25 (see `scripts/probes/_probe_filter_honoured.mjs` and `_probe_filter_names.mjs`) ran the filter with a far-future value, a 1-day-ago value, and no filter, across ten parameter-name shapes (`updated_at_gte`, `updated_at__gte`, `updated_at[gte]`, `updated_at.gte`, `filter[updated_at][gte]`, `mongo_updated_at_gte`, `system_updated_at_gte`, and three others). Every request returned identical first-page rows dated 2026-08-07. The filter is silently ignored. Compounding this: on 2026-08-07 Rippling bulk-rewrote `updated_at` across every line item to a single value, so even a filter that WERE honoured would be blind to late edits to old transactions. **Rule for /custom-objects/*/records:** treat all filter shapes as silently ignored until a probe proves otherwise on the specific endpoint; the ratio-check-vs-unfiltered-universe pattern is the honest way to verify, and it should sit ADJACENT to any incremental walk that goes in.
- **2026-08-28** - **A probe that fails at import or first query appears as passing in any harness that catches exit codes but not import errors.** Seventh instance of the pattern-law family - the "check that measures the wrong thing while looking correct." Symptom: `_probe_rippling_report_txns_pii_audit.mjs` called an `exec_sql` RPC that had been dropped from the schema in a prior cleanup. Every run threw `PGRST202 Could not find the function public.exec_sql(query)` on first query. Any acceptance battery that recorded "exit != 0 = fail" caught it; any battery that recorded "did it run?" or "does the script parse?" or "is the file present?" reported PASS. Labor's handoff opens with the parallel finding on 33 probe files with broken imports. **Rules:** (1) parse-check is not runtime. `node --check` verifying syntax proves nothing about first-line-of-real-work behaviour. (2) A clean run is not proof the failure path works. If a probe has only ever passed, its failure branch is untested; seed a failure into the probe cheaply where possible and confirm it exits non-zero with a named message. (3) A probe that depends on a schema-side function or role must fail loud when that dependency is missing, not throw a mid-body exception - name it as a named blocker at env preflight and exit with a specific code. (4) Where PostgREST cannot reach system catalogs (pg_roles, pg_stat_activity, information_schema.role_table_grants), the audit belongs Studio-side; the probe should print the SQL to run and name the blocker rather than mid-body-throwing on a dropped RPC. See `_probe_rippling_report_txns_pii_audit.mjs` rewrite 2026-08-28 for the shape.- **2026-09-01** - **`align-items` defaults to `stretch` on grids and flex containers, and it caused three separate defects in `/opd`.** All three looked correct in code and took a live measurement to find. (1) A `position: sticky` rail that would not stick because its parent had zero range - the grid's stretch matched the rail column's height to the (taller) content column, and sticky needs internal scroll range to activate. (2) ~130px of dead space below short module content - the stretched grid pushed the footer to the taller column's bottom, leaving visible whitespace between the pane and the Continue button. (3) A viewport-fit module card whose grid refused to shrink until every scroll container inside carried `min-height: 0` and `height: 100%` AND the grid itself carried `min-height: 0` + `overflow: hidden`. **Rule:** a grid or flex child that must not stretch needs `align-items: start` on the container. When building a viewport-fit surface with internal scroll, every ancestor along the flex chain needs `min-height: 0` and the top-level grid needs `overflow: hidden`; without them the browser gives every child its intrinsic height and the parent grows past the intended cap. Detection was direct measurement, not code review - the flex chain looks right until you probe the DOM.
- **2026-09-01** - **A class in markup with no matching CSS rule fails completely silently.** No error, no warning, no console output. It renders unstyled and looks exactly like a design decision. Three shipped in `opd.css` and survived every review: `.opd-rg` (JSX) vs `.opd-rgrid` (CSS) turned the Record card's 2x2 stat grid into a single column stack above 960px, `.opd-c2` (JSX) vs `.opd-card2` (CSS) meant four secondary cards rendered with no background/border/radius/shadow, and `.opd-rq-fr` (JSX) vs `.opd-rq-firstrun` (CSS) left the "Starts now" label unstyled. Owner caught the first by measuring an unbalanced secondary row - `.opd-srow` at `666.97px 767.02px` with the record card 1434px tall - and traced it back through ancestor computed styles until finding `display: block` on the element that should have been `display: grid`. A live probe over every OPD component then surfaced the other two the same way. The two mobile-breakpoint rules for `.opd-rgrid` and `.opd-rg` cohabited because a rename touched the base rule and the mobile rule kept both names - so the failure looked correct on phones and broken on desktops, the reverse of the usual failure. **Rules:** (1) rename the class in one direction, delete the orphan, never add a second rule for the same element (two names for one grid is what produced the defect). (2) Any pre-merge sweep should grep every `className=` in JSX for `\.opd-<class>` in the stylesheet and flag misses. (3) Watch for the reverse-of-usual signature - a component that renders fine at your smallest tested viewport but wrongly at large - it is often a mobile-only fallback masking a missing desktop rule.
- **2026-09-01** - **`var(--token, fallback)` with an undefined token also fails silently.** Seven phantom tokens shipped in `opd.css` and rendered their fallbacks while looking entirely deliberate in the source: `--action-primary-fg`, `--focus-ring` (a typo of the real `--focus-ring-color`), `--status-amber-bg`, `--status-live`, `--surface-border`, `--surface-inset`, `--surface-inset-strong`, plus `--font-serif` and `--font-num`. **The `--font-serif` one put Georgia on the two largest headings in the module** while looking entirely deliberate in the source - the fallback chain was `"GT Sectra", "Charter", Georgia, serif`, none of the first two are installed, Georgia won, and the module title read as a documentation typography choice rather than a bug. Detection required a live DPR-1 measurement of the computed `font-family` at each heading; the code read as intentional and passed every review. **Rule:** every `var()` reference in this repo should either point at a token defined in `tokens.css`/`globals.css` OR carry an inline literal (`color: #fff`) - not both. A three-argument fallback is a bug channel. Pair with the CSS class-hygiene check above; a token-hygiene lint scanning for `var(--<name>` that doesn't resolve is the right shape.
- **2026-09-01** - **`CREATE OR REPLACE FUNCTION` succeeds regardless of whether the body can run.** Postgres validates the SQL parse and the argument shape, then stores the body verbatim - the executor never sees it until the first real call. Existence-and-grants probes therefore pass green while a runtime error waits for the first request; a `SELECT proname, pronamespace FROM pg_proc WHERE proname = 'foo'` returning one row proves the function is REGISTERED, not that it WORKS. Symptom: an `academy-*` function migration passed its existence probe on staging and shipped, then wrote a NULL column on the first live call because the body referenced a column that had been renamed in a parallel migration. The rewrite passed the probe again. **Rule:** function migrations need a mandatory execution probe that (a) invokes the function against real data, (b) asserts the rows written (not the value returned - a function can return the right value while writing garbage), and (c) reads back the columns the caller depends on. Detection is not the same as validation; the runtime path is the only real check. Related: Studio wraps the editor in a transaction, so a DDL statement and its verify block must be separate submissions - a failing verify rolls back the correct DDL. See the migration house-style guide on this if you are unsure how to split them.
- **2026-10-05** - **Rippling can re-issue pay segments under new identifiers and change the earning-type label on the way through, without touching hours, rate, segment_date or timezone.** The replacement generation lands with a fresh identifier (same `external_id`, new row identity) and presence rotates to it; the dedupe helper collapses the old row cleanly. What the dedupe cannot catch is a semantic flip on the surviving row: the label a segment carries at ingest decides which bucket it accrues to, and a relabel can cross a bucket boundary in either direction. Overtime-to-regular (correct, the 40-hour cap was mislabelled on the earlier generation) and holiday-to-regular (incorrect, the segment is still paid at double base rate and should still accrue as holiday double-time) land through the same mechanism and only diverge once a downstream rule looks at pay rate against the worker's base wage. **The hours_regular > 48 assert cannot detect a holiday-to-regular relabel on its own.** The relabelled hours land at exactly 40.00 for a holiday-week worker on a holiday pay-rate schedule - well under 48 - which is why one such relabel shipped quietly for three days before a weekly/daily grain probe caught the regular-vs-double-time asymmetry. **Rule:** the label-to-bucket decision must live in ONE place and both derives call it (the dedupe class of drift already happened once between them). Keep the decision pay-rate-aware - a bucket upgrade keyed on `estimated_hourly_rate / base_hourly_wage` catches a holiday relabel that the earning-type label alone cannot. **Base-wage lookup footgun:** `payload.hourly_wage` on `rippling_raw_compensations_latest` is a nested object `{ value, currency_type }`, not a scalar. Reading `payload->>'hourly_wage'` returns the JSON text (`{"value":..., "currency_type":"USD"}`) and the downstream numeric cast throws. Reach for `payload->'hourly_wage'->>'value'` instead - single-arrow accessor preserves the nested path. The classifier's "unevaluable" count exists for the same reason an alert needs a wired webhook: a classifier that silently skips a segment because no base wage resolved and reports a clean pass is the same defect class as the alerting step whose webhook was never set - both derives emit the count on every run and both have a ceiling that fails the step.
- **2026-10-09** - **Gate each derive on its input walks, not on the whole sync exit code.** `scripts/rippling_sync.mjs` runs six Rippling walks (time_entries, pay_segments, workers, time_entry_zo, users, compensations) under one step and exits 2 if any walk fails. Gating a downstream derive on `steps.sync.outcome == 'success'` couples it to walks it never reads: on 2026-10-02 the two labor custom-object walks (`pay_segments`, `time_entry_zo`) began 404ing, the sync step failed, and both `Derive people` + `Derive salary actuals` skipped nightly for a week - even though neither reads those walks. The roster froze at the Oct 6 snapshot (Claire Parry still showed ACTIVE in the directory after her Oct 8 termination); salary actuals stopped updating. **Fix:** `rippling_sync.mjs` writes per-walk `*_ok` outputs to `$GITHUB_OUTPUT`, and `.github/workflows/rippling-sync.yml` regates each derive on its actual inputs - `Derive people` on `workers_ok && users_ok`, `Derive salary actuals` on `compensations_ok && workers_ok && users_ok`. `Derive labor actuals` stays gated on the whole sync (`success()`) because it genuinely reads the failing endpoints. The sync still exits 2 so the job still goes red and the Slack alarm fires; decoupling changes which derives run, not whether the failure is surfaced. Same class as the 2026-08-22 six-day gap and the 2026-09-08..09-16 nine-day gap, which decoupled derives from LATER-step failures; this one decouples from SIBLING-walk failures inside the sync step.
- **2026-10-09** - **Site leadership is account-scoped and must not travel on a worker transfer.** `scripts/derive_people.mjs` deliberately OMITS `is_site_leader` from the upsert payload to preserve owner edits. When Stephen Bailey transferred CIN - KY -> TBR - FL still carrying `is_site_leader = true`, the derive updated his `account_key` without touching the flag, so the destination account briefly held two leaders and the unique index `people_one_leader_per_account` aborted the nightly. The fix (`scripts/derive_people.mjs` + `src/lib/people/leadersChangingAccount.js`) runs a targeted `UPDATE people SET is_site_leader = false WHERE worker_id IN (...)` BEFORE the main batch upsert, scoped to workers whose `is_site_leader = true` AND whose new `account_key` is non-null AND differs from the stored value. **Trap avoided:** do NOT add `is_site_leader` to the upsert row objects to "set it to false." The Supabase client builds the `ON CONFLICT DO UPDATE SET` column list from the UNION of keys across the array, so a partial inclusion would null out every other owner-set leader in the table. The owner-preservation contract is "the upsert never writes `is_site_leader`"; the targeted UPDATE is the only place the flag is cleared, and only on demonstrable transfer. See `scripts/tests/leadersChangingAccount.test.mjs` for the pure-helper coverage.
- **2026-09-04** - **Hourly labour attribution is current-department only · R-70 known gap.** `scripts/derive_labor_actuals_daily.mjs` resolves an hourly worker's account from `worker.department_id` as of today, not as of the shift date. The salary loader was fixed via `worker_dept_history` in this PR; hourly is left on the same defect. Rippling's `/time-entries` and `time_entry_computed_pay_segment` carry no per-shift location signal (R-70 recon 2026-09-04): `job_codes_id` encodes role (Cook, FOH, Dishwasher), not site, and every `/job-codes` entry has `work_location_id=null`. The `worker.location.work_location_id` field is current-state only, same defect shape. Impact scope at time of writing: 0 hourly workers span 2+ accounts in FY2026 `labor_actuals` (per zero-cross-account probe). Any hourly worker who transfers mid-year will be misattributed on ALL their FY weeks, biased toward their current site. **Fix path:** same `worker_dept_history` table, wire into `attribute(workerId, workDateISO)` in `deriveActuals.js` and `derive_labor_actuals_daily.mjs`. Deferred until an hourly transfer materialises (or Kevin rules the risk unacceptable).
