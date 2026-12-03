# eBay Selling with the Shopkeeper Connector

Workflows for selling on eBay through the `custom.ebay` connector
(`~/workspace/custom-connectors/custom.ebay/bin/ebay`). Read the
connector doc
(`~/workspace/muse-ebay-shopkeeper/connector/CONNECTOR.md`) for the
command reference, and
`~/workspace/muse-ebay-shopkeeper/docs/QUIRKS.md` before debugging
any API error.

## Ground rules

- Confirm the exact listing (title and price) with the user before any
  publish, withdraw, or reprice. These change a live storefront.
- Price only from fresh comparables gathered in the current session,
  following the companion pricing skill
  (`~/workspace/muse-ebay-shopkeeper/skill/pricing/SKILL.md`).
  Earlier research is a dated lead, never an anchor.
- Never accept or decline a buyer's Best Offer, reply to a buyer, or
  change a listing on your own initiative. Surface; the user decides.
  (Buyer offers and messages are not visible through this API anyway;
  they arrive as eBay notification emails. See
  `~/workspace/muse-ebay-shopkeeper/docs/LIMITS.md`.)

## List an item end to end

1. **Identify the item precisely.** Exact model, variant, bundle
   contents, and included accessories. Marketplace variants sold through
   specific retailers (for example a Costco model number) are different
   listings from the retail model; title and describe what is actually
   in hand.
2. **Photos.** Clear shots of the item, its ports/labels, and any wear.
   If a label photo shows serial numbers, MAC addresses, default
   passwords, or QR codes, blur only those fields, tightly, and keep
   model names and ratings readable (the pricing skill covers this).
3. **Host the photos durably.** Use `ebay image-upload <file>` per photo
   (eBay Picture Services) or a durable host from
   `~/workspace/muse-ebay-shopkeeper/docs/IMAGE-HOSTING.md`. Caveat:
   `image-upload` is unverified on a connection registered with both
   API hosts; if it returns 401, fall back to Drive URLs (or another
   durable host) instead of debugging the credential. Never use
   expiring links: eBay references the URLs for the life of the
   listing.
4. **Category and specifics.** Run `ebay category-suggest --query "..."`
   for the category ID, then run
   `ebay category-aspects --category-id <id>` to list the category's
   item specifics and which are required, and fill every required one
   into the draft's `aspects` up front. Publishing without them fails
   one missing aspect at a time.
5. **Price.** Gather fresh delivered-price comparables (item + shipping)
   per the pricing skill. Show the user the comparable totals, the
   proposed price, its position in the cluster, and the likely net
   after fees.
6. **Draft.** Write the listing JSON (shape:
   `~/workspace/muse-ebay-shopkeeper/setup/draft.example.json`).
   Policy IDs and the location key may live in `config.json` instead of
   the draft. Default condition `USED_EXCELLENT`; some categories
   reject `USED_VERY_GOOD`. Disclose wear honestly in
   `condition_description`; it prevents returns and bad feedback.
7. **Confirm and publish.** Show the user the exact title and price,
   get a yes, then `ebay listing-create --file draft.json --publish`.
8. **Verify.** Read the offer back (`ebay offers --sku <sku>`) and
   confirm status PUBLISHED with the expected price and listing ID
   before reporting success.

## Reprice a live listing

1. Refresh comparables in this session, same item, same bundle.
2. Compare the current delivered total against the fresh cluster. If
   the listing has sat with no orders, offers, or questions, propose
   the bottom of the cluster or below rather than a small cut from a
   stale anchor.
3. Show the user old price, proposed price, and the cluster. On their
   yes, apply the change with `ebay offer-update <offer_id>
   --price <new price> --auto-accept-price <threshold>
   --auto-decline-price <threshold>` (pass only the flags that change):
   update the offer price and, in the same change, reset any Best
   Offer auto-accept/auto-decline thresholds from the same fresh
   cluster. Thresholds set for an old price are wrong for a new one.
4. Verify with `ebay offer-get <offer_id>` and report the live values.

## Check orders and listing status

- `ebay orders` — recent sales: buyer, total, ship-to city/state. A new
  order needs shipping within the handling time in the fulfillment
  policy (commonly 2 business days).
- `ebay offers` — every offer's status and price. A previously
  published offer that is no longer PUBLISHED has ended or sold; check
  orders before concluding it ended unsold.

## Optional: the watch pattern

For hands-off awareness,
`~/workspace/muse-ebay-shopkeeper/skill/watch/WATCH.md` describes an
opt-in twice-daily scheduled check (orders + offer status + eBay
notification emails) that reports only when something needs the user
and stays silent otherwise. Set it up only if the user asks.

## Available connectors

- eBay seller (`custom.ebay`): see
  `~/workspace/muse-ebay-shopkeeper/connector/CONNECTOR.md`.
- Gmail, for the eBay notification emails the watch pattern reads.

## Related skills

- Resale listing live pricing
  (`~/workspace/muse-ebay-shopkeeper/skill/pricing/SKILL.md`):
  the comparables discipline every price in these workflows relies on.
