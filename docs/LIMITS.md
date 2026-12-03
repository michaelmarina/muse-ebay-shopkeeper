# Known limits of this API surface

Stated plainly, so nobody builds a workflow on something that is not
there. These limits were verified against a production seller account
in late 2026; eBay's coverage can change, and per-keyset coverage
varies (see `docs/QUIRKS.md`).

## Not available through this connection

- **Buyer messages.** There is no API path here to read or reply to
  buyer questions. They arrive as eBay notification emails, and replies
  happen on eBay's site or app. The watch pattern
  (`skill/watch/WATCH.md`) reads the emails so you hear about
  questions promptly; it cannot answer them.
- **Best Offer negotiation.** Incoming offers cannot be listed,
  accepted, declined, or countered through this keyset (the
  Negotiation API returned 404). What does work, and covers most real
  cases: set **auto-accept** and **auto-decline** thresholds on the
  offer when you create the listing, as the example draft does. Offers
  inside the thresholds resolve themselves; an auto-accepted offer
  shows up as an order. Offers that need a human decision arrive by
  email.
- **Shipping labels.** Buying postage, printing labels, and managed
  delivery flows are not part of this API surface. Buy labels on
  eBay's site; tracking you add there is visible to the buyer as
  usual. The CLI reads orders so you know what needs to ship and by
  when.
- **Some Sell Account, Metadata, and analytics endpoints** returned
  404 on the reference keyset. Listing and managing offers, orders,
  inventory, categories, and business policies all work; deeper
  account reporting may not, depending on the keyset.

## eBay policy, not software limits

- **New-seller fund holds.** eBay holds funds for new sellers until
  delivery is confirmed. Expected, temporary, and not fixable from
  here.
- **Buyer protection overrides listing text.** Descriptions set
  expectations; eBay's policies decide disputes.
- **Legacy APIs are gone on June 30, 2027.** The Trading API and
  Auth'n'Auth sign-in are decommissioned then. This package uses only
  the Modernized REST APIs and OAuth, so nothing here depends on them.

## Deliberate design limits

- **The CLI never acts on buyers.** No command sends a message,
  accepts or declines an offer, or refunds an order. Anything that
  changes a live listing (publish, withdraw, create with `--publish`)
  is a separate explicit command, and the skill instructs the agent to
  confirm title and price with you first.
- **Your data stays yours.** The package ships no telemetry and no
  shared credentials. Your config, drafts, photos, and watch state
  live on your machine and are gitignored in this repo's layout.
