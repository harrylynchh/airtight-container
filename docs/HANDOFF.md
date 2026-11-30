# HANDOFF — live session-transition state

> **What this is:** the single rolling document any agent reads before starting work. Update at the end of every working session — overwrite stale state in place, don't accumulate timestamped sections. Keep under one page.

---

## TL;DR — 2026-11-30: everything is merged AND deployed; repo is clean

**Prod = `main`.** On 2026-11-30, merging #32, #35 and #36 triggered three deploys and all of them passed (test + deploy). The containers were recreated at 16:28 UTC, which was the first real deploy since 2026-07-15, and again for #36. No open PRs. The only branches are `main` and `docs/handoff-2026-11-30`, plus Dependabot's. No stashes.

**What shipped this session:**
- **#32 `fix(ci)`** bootstraps the CI test DB from `server/db/ci-baseline.sql`, a schema-only dump as of migration 0024: `node migrate.js` → `psql -f ci-baseline.sql` → `migrate.ts --baseline-on-empty 0024`. A baseline is needed because migration `0000` ALTERs v1 tables that no migration creates. The workflow now also runs `test` on PRs, and `deploy` is gated to `push`. Merging it is what finally shipped the **#31 audit sweep** (20 fixes; see git log / PR #31). That includes the **P&L change**: `revenue` now excludes the trucking pass-through (`report-resolvers/pnl.ts`), so the "Sales Revenue" headline reads lower than old P&L PDFs. The owner shipped it knowingly.
- **#35 `fix(intake)`**: operator report (11/24). Adding **TDRU 015139-6** on `/intake` showed only "Something went wrong". Prod logs showed a `409 duplicate_available_unit`: the box was already in inventory as id 1087 (intake on 11/12, audited). The dup-guard from #27 worked; `Intake.tsx` had thrown away the response body. Duplicate codes now map to translated EN/ES messages, with a translated generic fallback. The likely root of the report is a **prefix typo**: searching "TRDU" instead of "TDRU" finds nothing. Inventory search is a substring match and only covers the active tab.
- **#36 `chore(deps)`**: combined the four Dependabot GitHub Actions bumps (#29, #30, #33, #34, now closed): checkout 7.0.1, login-action 4.6.0, build-push-action 7.4.0, setup-node 7.1.0.
- **Cleanup:** deleted 11 merged branches, local and remote. That includes the June security/logging stack (`feat/logging-foundation`, `auth-hardening`, `input-validation`, `infra-hardening`), which had merged long ago even though the old HANDOFF called it "local only". Dropped two junk stashes.

**Still not done (carried over from 2026-09-03):**
- `https://www.airtightshippingcontainer.com` serves the app but is **not** in the Google Maps key's HTTP-referrer allowlist, so address autofill is broken on `www.`. Fix: add `https://www.airtightshippingcontainer.com/*` to the key restrictions and/or 301 www→apex in `nginx.frontend.conf`. (Diagnostic: a referrer block names itself, `API_KEY_HTTP_REFERRER_BLOCKED`; a bare `PERMISSION_DENIED` means the API is unauthorized/billing.)
- `server/lib/pdf.ts` never selects `ship_to_*`, so an invoice-level ship-to shows in the web UI but not on the PDF.
- `createdInvoice` in `CreateInvoice.tsx` is in-memory only, so a browser reload mid-error mints a new invoice number. Fix by adding it to `draftSnapshot`.
- HTTP-level tests for the `/company` endpoints in `release.js`/`pickup.js` are blocked by a vitest resolution quirk (`middleware/validate.js` is `.ts`-only); a DB-level test stands in.
- Security deferrals (broad `validateBody` wiring, report `resolved_data` minimization, container `read_only`/healthchecks, base-image digest pinning): see [docs/SECURITY_PLAN.md](SECURITY_PLAN.md).
- `better-auth` is held at 1.6.10: the advisory is for the unused device-auth flow, and a bump pulls in zod-4 and breaks `npm ci`. Revisit together with a zod-4 upgrade. The remaining Dependabot alerts are dev tooling only (esbuild has no fix yet).

**Operator follow-ups (not code):** tell Michelle the box is `TDRU`, not `TRDU`. From 2026-07-15: 4 CONTAINER MAN unit numbers (`CBHU 428666-1`, `HDMU 472231-7`, `KKFU 133342-6`, `MRKU 006042-5`) were never added through intake and can't be shown out until they are.

---


## Deferred / open decisions

- **Quote email → @airtightstorage inbox** — Proofpoint same-domain anti-spoof quarantines mail `From: @airtightstorage.com` relayed via Resend; **not a code bug** (sending is healthy, customers + Gmail BCC receive). Fix is a mail-config change (allowlist Resend in Proofpoint, or send from a different domain). Owner-owned; full writeup in auto-memory `quote_email_proofpoint_diagnosis.md`.
- **Single-page footer pinning** — since #18's block-for-print pagination, the doc footer ("Thank you…") trails the content instead of pinning to the page bottom on short one-page PDFs. Awaiting owner preference.
- **t3.small (2 GB) instance bump** — shelved unless backend RSS climbs again (post-#15 `mem_limit: 600m`).

---

## Operator to-do (outstanding)

42 S&H units pre-enrolled in `AUDIT-5-29-26` waiting for manual `/intake` (auto-match will lock to the release on the right unit number):

| Category | Units |
| --- | --- |
| sh_dd (3) | XYZU 220000-9, XYZU 220003-5, XYZU 220017-0 |
| flexbox (15) | FAMU 8270 90/91/92/94 + 102 + 149/157/160/161/165/166/175 + FAMU 891888-6 + FXLU 892476-9 + CICU 202837-0 |
| ts_free (10) | TSQU 000000-0 · TRDU 657039-2 · TRDU 666203-5 · UNSU 001361-6/003768-6/004759-7/006245-7/006625-7/009181-4/020983-0 |
| ts_flat_rate (14) | 1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16 |

Each goes through Intake → audit screen → assign customer + billing mode (`flat_monthly` $325/mo for the 14 TS flat-rate, `non_billable` for the 11 TS free, `in_out_daily` for the rest).

Also: invoice **#202605015** (RFCU 217783-4) is still active with `status='awaiting'` — confirm with the customer; the box left the yard 2026-05-27.

---

## Still deferred (not built)

- **S&H invoice editing** — cron-generated invoices are read-only. No PATCH/DELETE for lines, no UI affordance. Escape hatches today: regenerate after fixing the source box, or hand-edit SQL. **Build a proper editor when this becomes routine** (PATCH `/api/v2/sh-invoice/:id/lines/:lineId`, `ShInvoiceDetail` gains edit mode mirroring sales `InvoiceEditor` with the limited S&H line shape).
- **Site-wide trash-icon adoption** beyond invoice + quote (InventoryEditor still has × glyph).
- **Spacing sweep** across remaining CreateInvoice / InventoryEditor.
- **Modal-backdrop "discard?"** integration on editor modals.
- **Quote promote: explicit per-line→container mapping UI** (positional default shipped).
- **New-code unit tests** for `/sold` PATCH + promote with delivery payload (S&H checkout covered).
- **Junk-row sweep** — 3 historical TEST rows + 1 blank-unit row still in outbound. Audit cleanup covered TESTINVOICE (id 173) on prod via a one-liner DELETE.

---

## Open threads

- **Twilio A2P 10DLC** — resubmitted 2026-05-29 with sole-prop wording (`<<LEGAL_NAME>>` placeholder in `twilio.txt`). Outbound stepper hides Driver SMS via `GET /api/v2/report/config/sms` until creds are added. When approved: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_MESSAGING_SERVICE_SID=MGde4ad37ed70fb2bd1bd9330c009ced23` in EC2 `~/airtight-container/.env`.
- **AirPrint `/reports/:id/print` E2E** — operator iPad still recovering from activation-lock. iPhone smoke (2026-05-25) proved iOS → Mango → Star works. Hardware: Star TSP654II + GL.iNet Mango + UniFi U6-Mesh (printer IP `192.168.8.221`).
- **Bolo section** — deferred.
- **Phase 8 (QuickBooks)** — deferred.
- **Spanish translation review** — first-pass machine output is live in yard flows + Outbound. Native review deferred.

---

## Audit reconciliation (2026-05-29)

Operator-led physical audit drove a destructive cleanup against the prod snapshot:
- Restored prod dump locally → applied migrations 0016 → 0021 → ran the reconcile.
- Unit-number normalization: 667 rows formatted to canonical `LLLL ######-#`. Phone normalization: 153 client phones formatted to `XXX-XXX-XXXX`.
- Step 1 (5 fuzzy renames) · Step 2 (3 dedups, 1 audit-as-sale kept-outbound RFCU 217783-4) · Step 3 (14 audited-as-S&H deletes + 1 UNSU 001361-6 follow-up).
- Step 4 (158 available/hold/pending sweep → outbound, cutoff `2026-05-26 15:04 EST` preserved 1 post-cutoff pending box).
- Step 5 (455 sold-not-in-audit sweep → outbound; 3 sold-in-audit rows correctly preserved as physically present).
- 8 missing audit-as-sale boxes inserted under release `AUDIT-5-29-26` (quota 50, enumeration covers all 42 S&H + 8 sales to be intaked).
- Damage normalization (`NEW`→`New`, `wwt`→`WWT`, `as is`→`As-is`, free-text moved to notes). Size normalization (`20'dv`→`20'DV`, `40'hc`→`40'HC`, type-less rows defaulted to `20'DV`).
- 4 paid invoices tombstoned (their containers were junk: TEST × 3, MOD REPAIR × 1). 5 junk inventory rows DELETE'd with cascade. **TESTINVOICE row 173 deleted on prod directly during verify.**
- Active total locked at **$656,924.05** (44 tombstones, 204 active, 248 total).

Full spec + step ordering: [docs/AUDIT_MIGRATION.md](AUDIT_MIGRATION.md).

---

## Conventions

- `main` deploys on push.
- Migrations stay numbered SQL files; the deploy applies pending ones automatically + transactionally via `server/scripts/migrate.ts` (`pg_dump` backup → apply → validate → COMMIT; tracked in `schema_migrations`). Run locally with `tsx server/scripts/migrate.ts`. **Latest in tree: `0024`.**
- CI (`deploy.yml` `test` job) runs on PRs and on push to `main`; `deploy` needs `test` and runs only on push. The CI DB is built from `server/db/ci-baseline.sql` (schema as of 0024) plus any newer migrations, so new migrations are exercised automatically. If the baseline ever drifts, regenerate it with a schema-only `pg_dump` and bump the `--baseline-on-empty` version.
- Prod diagnostics: SSH + `docker logs airtight-container-backend-1` + `sudo -u postgres psql containers_prod` (see auto-memory `prod_ssh_access.md`). Prod DB is **`containers_prod`**, not `containers`.
- `userContext.jsx` is the global user/popup/theme context (popup state now bridges to the Toast viewport — every existing `setPopup` call still works).
- Deploy build runs `tsc --noEmit && vite build` inside `Dockerfile.frontend` — any tsc error breaks deploy. `App.jsx` is `.jsx` so it's not type-checked; eyeball on back-merge.

---

## Don't

- **Don't push to `main` without an explicit deploy intent.** GHA fires on every `main` push.
- **Don't `--no-verify`** any commit hook.
- **Don't `psql -f <dump>` into an existing populated DB** — drop + create first. Verified during this session: a partial restore leaves drift (e.g. the TESTINVOICE row that resurfaced on prod despite being absent from the dump).
- **Don't delete the `~/airtight-cutover/` archives** on EC2 — rollback artifacts. The pre-audit + pre-restore snapshots are dated and worth keeping for at least a week post-deploy.

---

## At end of session

Update this file in place. Don't accumulate dated subsections — overwrite stale state.
