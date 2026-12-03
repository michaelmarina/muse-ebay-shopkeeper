# Optional: the twice-daily eBay watch pattern

**Opt-in.** This pattern runs scheduled checks against your eBay
account and your mailbox. Nothing here installs itself: set it up only
if you actually want background monitoring, and delete the jobs if you
stop. It was extracted from a working setup that ran for weeks and
caught two real sales the morning they happened.

**Prerequisite: a connected Gmail account.** Buyer offers and buyer
questions are not exposed through the eBay API connection, so the
watch reads them from eBay's notification emails. That requires the
Gmail connector (`gmail`) connected to the mailbox that receives your
eBay notifications. Without it, the offer and question checks cannot
run; the order and listing-status checks still work through the eBay
CLI alone.

## What it does

Twice a day (morning and evening work well), an agent run:

1. Checks orders via the connector CLI.
2. Checks listing status via the connector CLI.
3. Searches your Gmail for eBay notification emails since the last
   check, because buyer offers and buyer questions are not exposed
   through this API connection; eBay's emails are the channel.
4. Reports **only** when something needs you:
   - A new order (item, total, buyer, ship-to city/state, and the
     ship-within deadline from your handling time).
   - A buyer Best Offer that genuinely needs a decision. Listings with
     auto-accept/auto-decline thresholds resolve most offers on their
     own; an auto-accepted offer surfaces as an order. Report an offer
     only when its amount or listing cannot be determined, or it
     appears pending despite the auto settings.
   - A buyer question or message (summarized).
   - A listing that ended without an order.
5. Stays **completely silent** otherwise: no message, no report file.

The watch never accepts or declines an offer, never replies to a
buyer, and never changes a listing. It surfaces; you decide.

## State

One small JSON file keeps the runs idempotent:

```json
{
  "last_check_utc": null,
  "seen_order_ids": [],
  "seen_email_ids": []
}
```

Each run reads it first, appends every order ID and email ID it saw
(even ones it does not report), sets `last_check_utc` to now, and
writes it back. If `last_check_utc` is null, treat everything found as
new (on the first run, search the last 24 hours of mail).

Keep the state file somewhere private and out of any public repo (the
package's `.gitignore` already excludes `*state*.json`).

## Cron templates

Create two jobs with your agent's scheduler, one per template, with
the placeholders replaced:

- `<CLI>` — full path to the connector CLI, e.g.
  `~/workspace/custom-connectors/custom.ebay/bin/ebay`
- `<STATE_FILE>` — path to your watch state JSON
- `<LISTINGS_OVERVIEW>` — a few lines naming your live listings, their
  prices, and their Best Offer auto-accept/auto-decline thresholds, so
  the run can judge whether an offer needs you
- Delivery: the chat where you want alerts (or your main chat).

**Job 1:** id `ebay-watch-morning`, daily at about 09:15 your local
time, mode `task`.
**Job 2:** id `ebay-watch-evening`, daily at about 19:15 your local
time, mode `task`.
Both jobs use the same body:

```text
**eBay activity watch — check for anything new on my eBay selling**

Currently active listings (check generally, not just these — more
listings may go live later):
<LISTINGS_OVERVIEW>

State file: `<STATE_FILE>` holds `last_check_utc`, `seen_order_ids`,
and `seen_email_ids`. Read it first. If `last_check_utc` is null,
treat everything you find as new.

Checks:
1. Orders: run `<CLI> orders`. Any order whose orderId is not in
   `seen_order_ids` is NEW.
2. Listing status: run `<CLI> offers`. Note if a previously published
   offer is no longer PUBLISHED.
3. Buyer offers and messages (eBay exposes neither through this API
   connection): search Gmail for eBay notification emails received
   since `last_check_utc` (on the first run, the last 24 hours). Look
   for mail from eBay senders (ebay.com) indicating: a Best Offer
   received, a buyer question or message, an item sold, or an offer
   about to expire. Read the matching messages themselves, not just
   the list of subjects. Any message whose Gmail message ID is not in
   `seen_email_ids` is NEW. Ignore purely promotional or marketing
   eBay emails.

After checking, update the state file: append every order ID and
email ID you saw (even ones you do not report), set `last_check_utc`
to the current UTC time, and write it back.

Report ONLY when something new needs me:
- A new order: name the item, total, buyer username, ship-to
  city/state, and that it needs to ship within my handling time.
- A buyer Best Offer: my listings auto-accept at or above their
  threshold and auto-decline below it, so an offer in either range
  needs no decision — an auto-accepted offer will surface as a new
  order. Report a Best Offer only when its amount or listing cannot
  be determined, or when it appears to be pending and needing my
  decision despite those auto settings. Give the offer amount and
  when it expires when you do report one.
- A buyer question or message: summarize what the buyer asked.
- A listing that ended without an order: note it briefly.

If nothing new needs me, finish silently: send no chat message and
write no report file. Never accept or decline an offer, never reply
to a buyer, and never change a listing. Surface only; I decide.
```

## Keeping it accurate

- When you reprice or end a listing, update `<LISTINGS_OVERVIEW>` in
  both job bodies in the same session. A watch running on stale prices
  and thresholds will misjudge offers.
- If a run's findings were already handled in chat (for example you
  watched the sale happen live), add the order ID to `seen_order_ids`
  so the watch does not re-report it.
- Silence is the success state. If the watch starts narrating routine
  checks, tighten the body, not the schedule.
