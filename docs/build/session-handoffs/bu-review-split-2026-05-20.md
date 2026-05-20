# Session handoff — bu-review-split (Epic 1 / Review Queue, slice 1 of N)

**Date:** 2026-05-20 (afternoon session)
**Branch:** `feat/network-review-split-20260519` (worktree at `.claude/worktrees/review-split/`)
**Last commit:** `52ab48d` — docs(outbound): draft contract email to Grant
**Pushed to origin:** ⚠️ first 3 commits pushed; the 2 commits added during this handoff (trace matrix + Grant email + this handoff itself) are local — push at the end of step 6

The next session reads this handoff **and** scrolls back through the
conversation thread for Paul's product framing. There is **no formal
session brief** for this BU — it was scoped conversationally, not
from a pre-written brief. The Grant email at
`docs/outbound/grant-2026-05-19-review-pipe-contract.md` captures
the proposed contract.

---

## Current state

### What's shipped on this branch (PR #378 — OPEN, not merged)

The PR is intentionally held local at Paul's request: "keep in local
code for now". Don't merge without confirming with Paul.

| Area                              | Status                                                                                                                                                                              |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/network` filters review chat_ids out | ✅ `listNetworkCards` + `listNetworkSources` both apply mode filter                                                                                                                  |
| `/review` route                   | ✅ shows only review chat_id items; mode=`review` threaded through tRPC                                                                                                              |
| 3-tab strip on `/review`          | ✅ URL-driven (`?status=for-review` default, `?status=approved`, `?status=sent`); labels **For Review / Outbox / Sent**                                                              |
| Outbox + Sent tabs                | 🟡 UI scaffolding only — placeholder empty state. The actual queries against `Request(type=kind_review, resolution=approved, exportedAt IS NULL/NOT NULL)` land with bu-review-csv-batch |
| `SystemSetting network_review_chat_ids` | ✅ seeded as `[]` via migration `20260519140000_seed_network_review_chat_ids`                                                                                                        |
| `network_feed` flag gates both surfaces | ✅ single flag covers `/network` AND `/review` (they share the pipe)                                                                                                                 |
| AppNav Review tab                 | ✅ ClipboardCheck icon, sits between Network and Board, same flag gate                                                                                                              |
| `review` testid area registered   | ✅ added to `eslint-rules/canonical-areas.json` + `docs/process/testid-convention.md`                                                                                                |
| Trace matrix                      | ✅ regenerated in this session (commit `3471f8e`) — CI was failing on this before                                                                                                   |
| Grant contract draft email        | ✅ at `docs/outbound/grant-2026-05-19-review-pipe-contract.md` — NOT YET SENT                                                                                                        |

### What's NOT yet built (Epic 1 remainder)

These are separate BUs that follow this one. Each is its own brief:

- ❌ **bu-review-ingest** — "Send for review" action on `/network` cards that creates a `kind_review` Request linked to the source `NetworkCardState`. Without this, items can only enter the review queue by being posted in a designated review WhatsApp chat (the chat_id discriminator path).
- ❌ **bu-review-destination** — admin-managed WhatsApp-channel allow-list + per-item destination picker on the reviewer verdict screen.
- ❌ **bu-review-approve-schedule** — schedule_at field on Request + reviewer-side schedule picker. (The existing `Request.resolution` enum + `closeKindReviewRequest` already cover approve/reject.)
- ❌ **bu-review-csv-batch** — Vercel cron + `ReviewBatch` Prisma model + CSV generator + admin UI at `/admin/review-batches` (list, "Run now", settings form). **This is what Paul wants next** — see "Suggested next-session sequence" below.
- ❌ **bu-reviewer-kind-review-queue** — already has a planned-status brief at `docs/build/session-briefs/bu-reviewer-kind-review-queue.md`. Reviewer-facing UI for `kind_review` Requests. May overlap heavily with the Outbox tab plumbing — read that brief before starting bu-review-csv-batch.
- ❌ **bu-review-loopback** — dedup when Grant-posted items come back in via `/network`. Probably not worth solving until we see how often it happens.

---

## CRITICAL: Pre-steps for the next session

1. **Rebase if behind main.** Currently 3 commits ahead, 0 behind. If main has moved by the time you start, `git fetch origin main && git rebase origin/main`. No expected conflicts (this branch only touches network/review surfaces).
2. **PR #378 CI was failing on trace-matrix drift before this handoff.** Commit `3471f8e` (still local, will be pushed at handoff end) fixes it. Push and the `check` job will re-run.
3. **Decide PR #378 disposition before building the next BU.** Paul wants it kept local for now. If the next session is building bu-review-csv-batch, it depends on the `Request.exportedAt` field which doesn't exist yet — so either:
   - (a) merge PR #378 first, then start bu-review-csv-batch on a fresh branch off main
   - (b) keep PR #378 local and base bu-review-csv-batch on top of this branch (more conflict risk later)

   Recommend (a) — but ask Paul first.
4. **Send the Grant email or capture his replies** before the cron + admin UI bits get nailed down. The 5 open questions in the email (dedicated review chat? CSV column shape? delivery A/B/C/D? schedule? marker copy? failure-mode signal?) all gate the bu-review-csv-batch design. Building the cron + CSV without his answers means guessing — and the whole point of that brief is to be the contract.

---

## Suggested next-session sequence

Paul's stated next priority (last message before handoff trigger):

> create a cron job controlled by admin surface UI that creates a csv
> with the 'Approved' posts inside. Just a few columns for now. we
> need to contract with Grant what is rcvd/sent.

Sequence:

1. **Send the Grant email** (commit `52ab48d`, file
   `docs/outbound/grant-2026-05-19-review-pipe-contract.md`). Wait for
   Grant's reply on the 6 questions. **Don't build the CSV piece
   before this** — you'll guess wrong on at least one column.
2. **Once Grant replies:** write the `bu-review-csv-batch` session
   brief, capturing:
   - Confirmed CSV columns (from his reply)
   - Delivery method
   - Cron schedule
   - Whether to include the trace ID / marker copy
3. **Build bu-review-csv-batch.** Estimate ~1.5–2 days. Components:
   - New Prisma model `ReviewBatch` (id, createdAt, itemCount, csv text, status, manuallyTriggeredByUserId nullable, deliveredAt nullable)
   - New fields on `Request`: `exportedAt` DateTime?, `reviewBatchId` String? (FK to ReviewBatch)
   - `server/services/review-csv-batch.ts` — query approved-unexported, generate CSV, mark exported atomically
   - `app/api/cron/review-csv-export/route.ts` — CRON_SECRET auth, calls the service
   - `vercel.json` — `crons` entry; suggest `0 9,15,21 * * *` (9am/3pm/9pm UTC, or whatever Grant agrees)
   - New SystemSettings: `review_csv_batch_enabled`, `review_csv_batch_destination_allowlist` (JSON of chat_ids reviewers can pick from)
   - Admin page `/admin/review-batches` — list past batches with download links, "Run now" button, settings form
   - **Wire the Outbox + Sent tab queries** in `/review` to read from the new fields (closes the placeholder behaviour in this branch)
4. **Optional alongside step 3:** start `bu-review-ingest` so items can enter the review queue from `/network` cards (not just chat_id designation). This unblocks demo if Grant doesn't have a dedicated review chat yet.

Each step a separate commit per CLAUDE.md "commit per logical chunk".

---

## Known gotchas / risks

- **The trace-matrix gate (`pnpm trace:check`) fails if `@spec` tags drift.** Standing memory: "Run pnpm trace:matrix when adding @spec annotations". The next BU will add more `@spec` tags — remember to regenerate before pushing or CI fails. (Solved on this branch as of commit `3471f8e`.)
- **`pnpm check:reference-data` fails locally without a live DB connection** (it tries `prisma.postKind.findMany`). Not a code issue; passes in CI. Ignore the local failure.
- **The `mode` param on `listNetworkCards` is optional in the function signature** (`Omit<NetworkListInput, 'mode'> & { mode?: ... }`) so existing tests pass plain objects without `mode`. Don't tighten this — it's deliberate (router always sets via zod default; tests don't).
- **Outbox + Sent tabs currently show placeholder copy explicitly saying "Wiring lands with bu-review-csv-batch".** When that BU ships, those placeholders must be replaced — don't forget. Greppable via the literal string in `app/review/page.tsx`.
- **PR #378 is held local by Paul** — don't auto-merge. He said "keep in local code for now."
- **There's no formal session brief for this BU.** If you're continuing the same epic, consider writing one retroactively at `docs/build/session-briefs/bu-review-split.md` with `status: shipped` once Paul OKs merging PR #378. Until then, this handoff is the spec.

---

## Open PRs at handoff time

| PR   | Status                                                          | Notes                                                                                                       |
| ---- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| #378 | OPEN, hold-for-merge per Paul. CI `check` was failing on trace-matrix drift; this handoff includes the fix (commit `3471f8e` once pushed). | The split + 3-tab strip + Grant email draft, all on `feat/network-review-split-20260519`. Don't merge without Paul's nod. |

No other open PRs from this session.

---

## What I would have done next if context allowed

Send the Grant email (just the body — drop into Gmail / Outlook),
wait ~1 working day for his reply on the 6 questions, then write the
`bu-review-csv-batch` brief incorporating his answers. The brief is
the right artefact for that work because the cron + admin UI + new
schema + new model is multi-day and benefits from a written
"build in this session" list before code starts.

Estimate for the full Review Queue Epic 1 from here:

- bu-review-csv-batch (cron + admin UI): ~1.5–2 days
- bu-review-ingest (Send-for-review action on /network cards): ~1 day
- bu-review-destination (allow-list + picker): ~0.5 day
- bu-reviewer-kind-review-queue (reviewer-side queue UI for kind_review Requests): ~2–3 days (reuses `/requests` patterns heavily)
- bu-review-loopback (dedup): ~0.5 day if needed

Total ~5–7 working days to close Epic 1. The Grant email turnaround is
the longest pole — block on his reply, not on engineering.

---

## User notes

None — handoff was triggered without a context string. Pick up from
the last conversation message: "write me an email for Grant, with a
summary of what we have done, and a section for how we will
'communicate' (what he sends, what we send etc)." The email is now
committed at `docs/outbound/grant-2026-05-19-review-pipe-contract.md`.
