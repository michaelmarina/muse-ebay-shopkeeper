# eBay API quirks: the earned knowledge

Most of this package's value is in this file. Every entry below cost
real debugging time on a production account; knowing them up front is
the difference between a ten-minute setup and a lost evening.

## Publishing and offers

- **`updateOffer` requires the `Content-Language: en-US` header.** The
  CLI sends it on every request, so `ebay offer-update` (the command
  that calls updateOffer) is covered. Hand-built requests that omit
  the header fail in ways that do not point at it.
- **Fetch category-required item specifics up front.** eBay rejects a
  publish that is missing category-required aspects, and names only
  **one** missing aspect per error, so discovering them by publishing
  repeatedly is a slow loop. Get the full list first with
  `ebay category-aspects --category-id <id>` (the Taxonomy API's
  `get_item_aspects_for_category`), and fill every required aspect
  into the draft before the first publish attempt.
- **Unfiltered `getOffers` can 400 with a misleading error.** On some
  accounts, `GET /sell/inventory/v1/offer` without a `sku` filter
  returns errorId 25707, worded as if the SKU were invalid. It means
  "no filter given". The CLI's `offers` command iterates inventory
  SKUs and queries per SKU instead.
- **`USED_VERY_GOOD` (condition ID 4000) is rejected by some
  categories**, including Apple laptops. `USED_EXCELLENT` (ID 3000) is
  accepted broadly and is the CLI's default. Only reach for a more
  specific condition after checking the category accepts it.
- **Publishing requires an existing, ENABLED inventory location**,
  referenced by `merchantLocationKey`. No location, no publish, and
  the error does not always say so plainly. Create the location first
  (SETUP.md step 5).
- **The listing ID lives at `offer.listing.listingId`** in the offer
  object, not at the top level. Code that reads `offer.listingId`
  gets null and concludes the listing has no ID.

## API coverage varies by keyset

- **Sell Account, Sell Metadata, and Negotiation API calls returned
  404** on the original author's keyset, even while Inventory,
  Fulfillment, and Taxonomy worked. (Some Sell Account reads, such as
  listing your business policies, do work; the coverage is uneven.)
  Treat coverage as per-keyset: probe an endpoint before building on
  it, and do not assume a 404 means your code is wrong.
- **Buyer Best Offers and buyer messages are not exposed** to this
  class of keyset at all. They arrive as eBay notification emails.
  Any workflow that needs them must read the email (the watch pattern
  in `skill/watch/WATCH.md` does exactly this).

## Auth and errors

- **A single transient 401 is usually just transient.** Retry once
  before touching the credential. If a request that demonstrably
  carried the credential is still rejected, then re-register with
  `credentials.request_api_access` and `reconnect: true`.
- **A request built without the surrogate helper goes out
  unauthenticated** and fails exactly like a bad key. When debugging a
  401/403, first prove the credential was attached.
- **Registered API hosts are fixed at connection time.** The Sell APIs
  live on `api.ebay.com`; the Media API lives on `apim.ebay.com`. A
  connection registered with only the first host gets 401 "Invalid
  access token" from the second, with a perfectly valid token.
  Register both hosts up front (SETUP.md step 2).

## Images

- **eBay references your `image_urls`; it does not copy them.** The
  URLs must stay alive for the life of the listing. Expiring links
  (Muse's built-in file storage lasts about 48 hours) silently break
  live listings. See `docs/IMAGE-HOSTING.md`.
- **Google Drive links need the thumbnail form**
  (`https://drive.google.com/thumbnail?id=<file_id>&sz=w1600`) to
  render inline; the `uc?export=download` form forces a download on
  direct open and does not display as a listing photo.

## Selling realities the API will not tell you

- **New-seller fund holds are policy, not a bug.** eBay may hold a new
  seller's funds until delivery is confirmed. Nothing in the API
  changes this.
- **eBay's buyer protection overrides your listing text.** "No returns
  unless not as described" in a description does not limit what eBay
  will enforce. Write accurate descriptions instead of relying on
  disclaimers.
