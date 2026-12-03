# muse-ebay-shopkeeper

Give your [Muse](https://muse.ai) agent the ability to run your eBay selling:
create and publish listings from a JSON draft, reprice live offers, check
orders, look up categories and seller policies, and (optionally) watch your
account twice a day for sales, buyer offers, and questions.

It is a Muse **custom connector** (a small Python CLI plus docs your agent
reads) built on eBay's **Modernized Sell REST APIs** with OAuth 2.0. No
third-party services, no shared keys: every user connects their own eBay
developer keyset and their own seller account.

> **A note on the June 30, 2027 deadline:** eBay is decommissioning its
> legacy SOAP/XML Trading APIs and legacy Auth'n'Auth sign-in on
> June 30, 2027, with no extensions. This package never used them. It was
> built directly on the Modernized REST APIs eBay is migrating everyone
> *to*, so the deadline creates no work for users of this package.

## What's in the box

| Piece | What it does |
|---|---|
| `connector/` | The `custom.ebay` connector: a stdlib-only Python CLI (`bin/ebay`) wrapping the Sell Inventory, Sell Fulfillment, Sell Account, and Commerce Taxonomy APIs, plus a photo-upload command for eBay Picture Services (Media API). |
| `skill/SKILL.md` | Agent workflows: list an item end to end, reprice a live listing, check orders. |
| `skill/pricing/SKILL.md` | A pricing discipline skill: fresh delivered-price comparables before any publish or reprice, sold vs. active listings, offer thresholds that move with the price. Platform-agnostic; useful even without the connector. |
| `skill/watch/WATCH.md` | An optional twice-daily watch pattern (scheduled checks that surface sales, offers needing a decision, and buyer questions, and stay silent otherwise). Opt-in: you and your agent decide whether to run it. |
| `setup/SETUP.md` | Step-by-step setup written so your Muse can drive most of it: developer account, production keyset, OAuth registration, Business Policies opt-in, inventory location, smoke test. |
| `docs/QUIRKS.md` | The eBay API knowledge that cost real time to learn: the header `updateOffer` silently requires, the misleading error 25707, category-required item specifics, condition IDs some categories reject, and more. |
| `docs/LIMITS.md` | What this API surface cannot do (buyer messages and Best Offer negotiation among them), stated plainly. |
| `docs/IMAGE-HOSTING.md` | Ranked options for hosting listing photos durably, with the not-recommended list and why. |

## Requirements

- A Muse account (this package is a Muse skill/connector set).
- An eBay seller account.
- A free eBay Developers Program account, for your own production keyset.
- Python 3 (standard library only; nothing to pip install).

## Quickstart

1. Hand this repo to your Muse and ask it to follow `setup/SETUP.md`.
2. Your own jobs are all eBay-side tasks plus small inputs, on eBay's
   or Muse's secure pages: create the developer keyset, paste Muse's
   redirect URL into the keyset's sign-in settings, click through the
   OAuth consent, opt your seller account into Business Policies, and
   give your agent your ship-from address for the inventory location.
   Keys and tokens are entered only on Muse's secure connection
   page, never in chat.
3. Your Muse runs `ebay policies` to read your policy IDs and writes
   them into a local `config.json` for you (the CLI reads that file;
   it does not write it), then runs `ebay check` as the smoke test.
4. List something: your Muse drafts a JSON listing, confirms the exact
   title and price with you, publishes, and verifies the listing is live.

Realistic time: about 10 minutes of your attention across the setup, most
of it eBay-side clicks.

## Known limitations

- Buyer messages and Best Offer negotiation are **not** reachable through
  this class of developer keyset; offers and questions surface in eBay's
  notification emails instead. The watch pattern reads those emails.
  See `docs/LIMITS.md`.
- Shipping labels are bought on eBay's site; this API surface does not
  cover them.
- Photo hosting: the connector can upload photos straight to eBay Picture
  Services via the Media API when your connection is registered with the
  media host included (SETUP.md covers this). External hosts also work;
  `docs/IMAGE-HOSTING.md` ranks them.
- Provided as-is, with no support channel: the docs, especially
  `docs/QUIRKS.md`, are the support. Contributions are welcome, but
  there is no guarantee they will be reviewed.

## License

MIT. See `LICENSE`.
