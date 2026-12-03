# eBay seller

## Purpose
Create and manage the user's eBay listings through eBay's Modernized Sell
REST APIs using the connected `custom.ebay` OAuth credential.

## Tooling
CLI: `~/workspace/custom-connectors/custom.ebay/bin/ebay` (Python 3, stdlib only).

- `ebay check` — verify the OAuth token works (read-only: lists fulfillment policies).
- `ebay policies` — list fulfillment, payment, and return policy IDs (needed to build offers and to fill in `config.json`).
- `ebay orders` — list recent orders (sales) from the Fulfillment API, with buyer, total, and ship-to city/state.
- `ebay inventory list [--limit N]` — list inventory items (SKUs).
- `ebay offers [--sku SKU] [--limit N]` — list offers with status, price, listingId. Without `--sku` it iterates the inventory SKUs: eBay's getOffers returns a misleading 400 (errorId 25707, "invalid SKU") when no sku filter is given on some accounts.
- `ebay offer-get <offer_id>` — show one offer's details.
- `ebay offer-update <offer_id> [--price X] [--auto-accept-price Y] [--auto-decline-price Z] [--dry-run]` — reprice a live offer and/or reset its Best Offer thresholds: GETs the offer, merges the given fields, and PUTs it back (updateOffer). At least one change flag is required. Changes a live listing: confirm the new price with the user first.
- `ebay offer-publish <offer_id>` — publish an offer. Goes LIVE. Confirm with the user first.
- `ebay offer-withdraw <offer_id>` — end a live listing. Confirm with the user first.
- `ebay category-suggest --query "..."` — find the right eBay categoryId via the Taxonomy API.
- `ebay category-aspects --category-id <id>` — list a category's item specifics and which are required (Taxonomy API). Fetch before drafting; a publish missing a required aspect fails one aspect at a time.
- `ebay location-create --key <key> --name <name> --address-line1 ... --city ... --state ... --postal-code ... --country US [--phone ...] [--dry-run]` — create the inventory location listings ship from (POST /sell/inventory/v1/location/<key>, status ENABLED). Publishing requires an existing enabled location. The ship-from address is the user's real address: ask for it, never guess.
- `ebay image-upload <file>` — upload one photo to eBay Picture Services via the Commerce Media API and print the EPS `image_url` for a draft's `image_urls`. Requires the connection to be registered with `apim.ebay.com` among its API hosts (see SETUP.md); on connections registered with only `api.ebay.com` it returns 401. The upload is not attached to any listing by itself.
- `ebay listing-create --file draft.json [--dry-run] [--publish]` — full flow: upserts the inventory item, creates the offer, and optionally publishes. `--dry-run` prints payloads without sending. Without `--publish` the offer stays unpublished.

`draft.json` fields: `sku`, `title`, `description`, `price`, `category_id`, plus optional `currency` (default USD), `quantity` (default 1), `condition` (default USED_EXCELLENT; note some categories, e.g. Apple Laptops, reject USED_VERY_GOOD, so prefer USED_EXCELLENT), `condition_description`, `image_urls` (list of durable public image URLs — required before publishing; see the repo's `docs/IMAGE-HOSTING.md`), `package_weight_lbs`, `best_offer_enabled`, `auto_decline_price`, `auto_accept_price` (Best Offer auto-accept threshold), `merchant_location_key` (inventory location key; required to publish), and `aspects` (item specifics as `{name: [values]}`; eBay rejects publishes that miss category-required specifics, naming one missing aspect per error).

Seller policy IDs (`fulfillment_policy_id`, `payment_policy_id`, `return_policy_id`) and `merchant_location_key` may be set per-draft or once in `config.json` next to the CLI (copy `setup/config.example.json` from the repo). The draft value wins when both are present; a missing required value produces an error naming the field. `config.json` is gitignored and never leaves the user's machine.

## Auth
The credential is stored in Muse's secure connection store as `custom.ebay`; nothing here collects one. Never ask the user to paste a raw key in chat, set a secret environment variable, pass a secret flag, or write an auth file. The CLI attaches the credential via authd surrogates (`bin/dynamic_credentials.py`); a request built without that helper goes out unauthenticated.

A 401 or 403 is a question about the request before it is a question about the key. Check that the credential was attached at all before touching the connector. Only once a request that did carry the credential is still rejected, call `credentials.request_api_access` with `reconnect` to replace it.

## Operating Rules
1. Restrict authenticated requests to `api.ebay.com` and `apim.ebay.com`.
2. Do not print, log, or persist raw credentials.
3. `offer-publish`, `offer-withdraw`, and `listing-create --publish` change live listings: confirm the exact listing (title, price) with the user before running.
4. If auth is missing or rejected, follow the Auth section rather than asking for a key.
5. **Listing photos must be durably hosted.** eBay references the `image_urls` for the life of the listing rather than copying them, and expiring links (including Muse's built-in file storage, ~48 hours) will break a live listing's photos. Use `ebay image-upload` (eBay Picture Services) or one of the durable hosts ranked in the repo's `docs/IMAGE-HOSTING.md`. Caveat: `image-upload` is unverified on a connection registered with both API hosts; on a 401, fall back to Drive URLs (or another durable host) instead of debugging the credential.

## Related docs
- Setup: `setup/SETUP.md` in the muse-ebay-shopkeeper repo.
- API quirks worth knowing before debugging: `docs/QUIRKS.md`.
- Known limits of this API surface: `docs/LIMITS.md`.
