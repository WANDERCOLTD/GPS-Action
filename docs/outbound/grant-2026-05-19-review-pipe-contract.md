---
to: Grant (AIFA)
from: Paul
date: 2026-05-19
subject: GPS Action — Review pipe + what we'll need from each other
status: draft
---

Hi Grant,

A quick update on where GPS Action is with the WhatsApp pipe, plus a
proposed contract for the next slice (a reviewer queue with a CSV
hand-off to you). Want to lock the interface before either side
writes more code.

## What's working today

Your Whapi → Supabase pipe is feeding two surfaces in GPS Action:

- **`/network`** — chronological list of every link shared in the
  groups you watch, joined to our own per-card state (triaged /
  promoted / discarded, reactions, comments, shares).
- **`/network/spread`** — gallery view of the same data, deduped by
  URL so you can see what's spreading across groups.

Both run off `public.gps_group_messages` (id, sent_at, from_name,
sender_hash, url, link_title, text_body, chat_id, is_forwarded) and
`public.gps_chat_labels` for the chip strip. No changes needed there
— it's been solid.

## What just shipped (still on a branch — not deployed)

A new **`/review`** route, reviewer-only, with three tabs:

1. **For Review** — links awaiting a reviewer's attention
2. **Outbox** — reviewer has approved + edited + tagged a destination
   channel; waiting for the next batch
3. **Sent** — already shipped to you in a CSV batch

The split between `/network` and `/review` is driven by chat_id. We
have an admin-tunable setting (`network_review_chat_ids`) — items
posted in any chat_id in that list route to `/review` instead of
`/network`. Everything else is unchanged.

## What we'd like to build next

A scheduled job (initially 3x/day, admin-configurable) that:

1. Picks up everything in **Outbox** (reviewer-approved items not yet
   exported)
2. Generates a CSV
3. Hands it to you for posting to the destination WhatsApp groups
4. Marks those items as **Sent** in GPS Action

This is where we need to agree the wire format. Below is our proposal —
push back on anything that doesn't work for your side.

## Communication contract

### What you send us (status quo — confirming)

Via `public.gps_group_messages` in your Supabase project:

| Column         | Notes                                                   |
| -------------- | ------------------------------------------------------- |
| `id`           | BigInt primary key — we use this as our opaque join key |
| `sent_at`      | ISO timestamp, used for ordering                        |
| `from_name`    | Display name from WhatsApp                              |
| `sender_hash`  | SHA-256 of the JID — anonymised                         |
| `url`          | The link                                                |
| `link_title`   | OG title (when available)                               |
| `text_body`    | The message body                                        |
| `chat_id`      | Source group identifier — used for routing & labelling  |
| `is_forwarded` | Boolean, surfaced in the UI as a small badge            |

Plus `public.gps_chat_labels` for friendly names of each chat_id.

**Question for you:** Can you create a dedicated WhatsApp chat for
"items to review" — a separate group where members post links they
want a reviewer to look at? Whatever chat_id you give us, we'll put
into the `network_review_chat_ids` setting and those items will land
on `/review` instead of `/network`. (If a separate group is awkward,
an alternative is adding a `kind` field per message — but a separate
chat is simpler and needs nothing new from you.)

### What we send you (new — CSV batch)

We'd write one row per approved item, with these columns:

| Column                 | Type                   | Purpose                                                                                                                              |
| ---------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `review_id`            | uuid                   | Correlation key — if you need to flag a row back to us, or we need to recall a batch, we both speak this id                          |
| `destination_chat_id`  | string                 | The chat_id of the WhatsApp group the reviewer picked as the destination                                                             |
| `body_text`            | text                   | The exact text to post — already includes the reviewer's edits, attribution, and a "Reviewed ✓" marker (or whatever marker we agree) |
| `scheduled_at`         | ISO 8601 UTC, nullable | If set, please don't post earlier than this. Null = post whenever fits your schedule                                                 |
| `original_sender_name` | string                 | The `from_name` of the original WhatsApp message — useful if you want to attach a "via X" line beyond what's already in `body_text`  |

Five columns to start. We can extend later (e.g. `expires_at`,
`reviewer_display_name`) if you need them.

### Delivery options (please pick)

We'd suggest one of these — happy to do whichever fits your existing
tooling:

- **A.** Admin UI download — the cron writes the CSV into a table in
  our DB, batches show up in an admin page in GPS Action, and you log
  in to download the file. Zero new infra on either side.
- **B.** Email attachment — we'd need to wire SendGrid (or similar)
  on our side, but you'd get the CSV in your inbox at each batch
  window.
- **C.** Webhook POST — we POST the CSV to a URL you give us. Most
  automated but you'd need a receiver.
- **D.** Shared Drive folder — we drop the file in a Google Drive
  folder you own; you watch the folder.

Default suggestion: **A** for the first iteration. Smallest surface
to argue about, and you can always copy the CSV out if you want to
process it elsewhere.

### Marker on the WhatsApp side

When you post one of these items, we suggested a trailing line like:

> ✓ Reviewed by GPS Action

(Or whatever short form you prefer.) The intent is just to make it
clear to the destination group that this isn't an arbitrary forward —
a human has eyes-on. Open to your suggestion.

### Loopback — closing the loop

Once you've posted to a destination chat, that chat presumably flows
back into `gps_group_messages` (because you're also watching that
group). Two options:

- **No special handling** — the posted item appears in `/network`
  alongside everything else. Risk: duplicates if the original sender
  is also in the destination group.
- **De-dup by URL** — we already have URL-level deduping in
  `/network/spread`. Could extend to `/network` if duplicates become
  noisy.

Probably not worth solving until we see how often it happens. Just
flagging.

## Open questions

1. **Dedicated review chat?** Yes / no / something else (per-message
   `kind` field). Your call on what's easier to operate.
2. **CSV columns** — five enough? Any extras you'd actually use?
3. **Delivery method** — A / B / C / D?
4. **Schedule** — 3 batches/day (e.g. 9am, 3pm, 9pm UK) sensible?
   Different cadence? On-demand only?
5. **"Reviewed" marker** — what suffix do you want at the bottom of
   each posted message?
6. **Failure mode** — if you can't post a row (e.g. the destination
   group has changed), what's the easiest way for you to tell us?
   GitHub issue, reply email, Slack ping, "ignore and move on"?

No rush — but the cron job and admin UI need these settled before we
build them. Reply on the questions above and we'll lock the contract,
then ship the rest.

Cheers,
Paul
