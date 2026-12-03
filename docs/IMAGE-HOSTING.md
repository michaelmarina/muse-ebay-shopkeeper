# Image hosting for listing photos

The Sell Inventory API takes publicly reachable image URLs, and eBay
**references** them for the life of the listing rather than copying
the files. If a URL dies, the live listing loses its photos. So the
one requirement is durability: whatever you pick must keep serving the
file, unchanged, for as long as the listing runs.

Ranked options, best first:

## 1. Google Drive (documented default)

Free, and the route this package's workflows were proven on.

- Upload each photo to a folder (any name; "eBay listings" works).
- Share each file **anyone with the link, reader**.
- Use the **thumbnail URL form** in your draft:
  `https://drive.google.com/thumbnail?id=<FILE_ID>&sz=w1600`
  The direct-download form (`uc?export=download`) forces a download on
  open and does not render as a listing photo; the thumbnail form
  displays inline.
- Requires a Google account. Keep the files shared for the life of
  the listing; unsharing breaks the photos.

## 2. eBay itself, via the Media API (`ebay image-upload`)

Upload each photo straight to eBay Picture Services with the same
OAuth token the connector already holds; the command prints the EPS
`image_url` to paste into your draft. No third-party account, nothing
to expire, nothing extra to configure once connected. It is also the
forward-looking route: the Media API replaces the Trading API's
UploadSiteHostedPictures, decommissioned 2026-09-30.

**Verification status, stated honestly:** on 2026-11-30 this was
tested once against the original author's production account and
**failed with HTTP 401** (Media API errorId 1001, "Invalid access
token"). The same token works against the Sell APIs, so the token
itself is valid; the failure is that the author's connection was
registered with `api.ebay.com` as its only API host, and the Media
API lives on `apim.ebay.com`, for which that registration's
credential is not valid. No EPS reference was issued.

- **New setups:** SETUP.md step 2 registers **both** hosts from the
  start, which is the configuration this command needs. That
  configuration had not been verified end-to-end at the time of
  writing; if your `image-upload` returns 401 anyway, fall back to
  option 1 and please open an issue with the error body.
- **Existing connections** registered with only `api.ebay.com`:
  expect the 401 above. Use Drive (option 1) unless you re-register
  the connection with both hosts.
- Caveats either way: the API is `v1_beta` and production-only (no
  Sandbox), and unassociated EPS images should be uploaded at listing
  time rather than stockpiled.

## 3. Dropbox

Share links rewritten to the direct form serve the file itself and
work the same way as Drive for anyone who already has an account.
Keep the shared links alive for the life of the listing.

## 4. Cloudinary (best external option for repeat sellers)

Purpose-built image CDN with a free tier and an API an agent can
upload through. Direct, stable URLs designed for hotlinking; the
right pick if you list often and want uploads automated.

## 5. Cloudflare R2 or Amazon S3 public bucket

Full control, free or near-free at listing-photo scale. More setup;
suited to technical users who already have an account. Make the
objects public-read and use the direct object URLs.

## 6. GitHub raw URLs from a public repo

Zero new accounts for GitHub users and fine for a handful of photos.
Not a CDN, so keep files reasonably sized. A fallback, not a
recommendation.

## Not recommended

- **Imgur.** Its terms prohibit using it as a commercial CDN or as an
  image library for e-commerce. Listings built on it are one
  enforcement pass away from broken photos.
- **iCloud shared links.** They do not provide a stable direct image
  URL, so they cannot serve as `image_urls`.
- **Muse's own file storage.** Links expire in about 48 hours. This
  is the lesson that produced the Drive procedure above: a listing
  published on Monday can have dead photos by Wednesday.
- **Expiring transfer services** (WeTransfer and similar). The links
  are designed to die; your listing is not.
