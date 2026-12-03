# Setup: connect your own eBay seller account

This guide is written for a Muse agent to drive, with a human doing the
eBay-side clicks and the OAuth consent. Nothing here ever asks the human
to paste a key, token, or password into chat: credentials are entered
only on Muse's secure connection page and on eBay's own pages.

**End state:** the `custom.ebay` connection registered in Muse, the CLI
installed at `~/workspace/custom-connectors/custom.ebay/bin/ebay`, a local
`config.json` holding your policy IDs and location key, and a passing
`ebay check`.

## Step 0: What you need

- A Muse account.
- An eBay seller account in good standing.
- A free eBay Developers Program account (step 1 creates it).
- Python 3. The CLI uses only the standard library.

## Step 1: eBay developer account and production keyset (human, on eBay)

1. Go to [developer.ebay.com](https://developer.ebay.com) and join the
   eBay Developers Program (free).
2. Open **My Account → Application Keys** and create a **Production**
   keyset. Note the **App ID (Client ID)** and **Cert ID (Client
   Secret)**; you will enter them on Muse's secure page in step 2,
   nowhere else.
3. A new keyset starts **disabled**. Enable it from the same page.
4. Open the keyset's sign-in settings ("Your eBay Sign-in Settings" /
   user token settings). eBay requires a **redirect URL (RuName)** for
   OAuth. Muse's connection flow in step 2 displays the redirect URL to
   use; paste it into the keyset's auth settings as the redirect URL and
   save. If you reach step 2 before doing this, pause, set it, and
   continue.

## Step 2: Register the OAuth connection in Muse (agent drives, human consents)

The agent calls `credentials.request_api_access` with these parameters,
which replicate a known-working registration:

| Parameter | Value |
|---|---|
| provider | `ebay` (connection stored as `custom.ebay`) |
| api_hosts | `api.ebay.com`, `apim.ebay.com` |
| auth_scheme | OAuth 2.0 authorization code flow |
| authorize endpoint | `https://auth.ebay.com/oauth2/authorize` |
| token endpoint | `https://api.ebay.com/identity/v1/oauth2/token` |
| issuer domain | `ebay.com` (both endpoints sit on subdomains of it) |
| placement | `bearer_header` |
| scopes | `https://api.ebay.com/oauth/api_scope/sell.inventory`, `https://api.ebay.com/oauth/api_scope/sell.account`, `https://api.ebay.com/oauth/api_scope/sell.fulfillment`, `https://api.ebay.com/oauth/api_scope/sell.marketing` |

One scope note: `sell.marketing` is in the list for parity with the
proven reference registration this package was extracted from. No
current command calls a Marketing API endpoint; it is carried so the
registration matches the known-working one exactly.

**Register both API hosts the first time.** The Sell APIs live on
`api.ebay.com`; photo upload (Media API) lives on `apim.ebay.com`. A
connection registered with only `api.ebay.com` works for everything
except `image-upload`, which then returns 401 "Invalid access token"
because the credential is not valid for the unregistered host. (That is
exactly what happened on the original author's account, whose
registration predates the Media API command.) Hosts cannot be added
later without a fresh connection, so include both now.

The human then:
1. Opens the connection link Muse presents.
2. Enters the App ID and Cert ID from step 1 on the secure page.
3. Completes eBay's OAuth consent, signed in as the seller account.

The agent verifies nothing was typed into chat and moves on.

## Step 3: Install the connector and skills (agent)

0. Keep this repo checked out at the canonical path
   `~/workspace/muse-ebay-shopkeeper/` (clone it there if you have
   not). **Keep the checkout after install**: the installed connector
   doc and skill refer back to files in the repo (`docs/`, `setup/`,
   `skill/`) by that path, so deleting or moving the checkout breaks
   those references.
1. Copy this repo's `connector/` contents to
   `~/workspace/custom-connectors/custom.ebay/` so the CLI lands at
   `~/workspace/custom-connectors/custom.ebay/bin/ebay`. Make it
   executable (`chmod +x`).
2. Copy `skill/SKILL.md` to `~/workspace/custom-skills/ebay-selling/SKILL.md`
   and `skill/pricing/SKILL.md` to
   `~/workspace/custom-skills/resale-listing-live-pricing/SKILL.md`.
3. Keep `skill/watch/WATCH.md` with the repo; it is an opt-in pattern,
   not an installed skill (see that file).

## Step 4: Opt the seller account into Business Policies (human, on eBay)

The Sell APIs attach listings to Business Policies (fulfillment, payment,
return). If the account predates them, opt in once:

1. Sign in to eBay → **Seller Hub → Business policies** (under Settings).
2. Choose **Opt in** and let eBay create the default policy set.
3. Confirm all three policy types exist (fulfillment/shipping, payment,
   returns). Create a default for any type that is missing.

## Step 5: Create an inventory location (agent, one CLI command)

Publishing requires an existing, **enabled** inventory location: the
place items ship from. Locations are managed through the Inventory API,
not a settings page. Pick a short key (for example `home-warehouse`)
and create the location with the CLI:

```bash
~/workspace/custom-connectors/custom.ebay/bin/ebay location-create \
  --key home-warehouse --name "Home" \
  --address-line1 "<your street address>" --city "<your city>" \
  --state "<your state>" --postal-code "<your ZIP>" --country US
```

(Add `--dry-run` to preview the exact request payload without sending
it.) The command creates the location as a WAREHOUSE with status
ENABLED.

**The ship-from address is a human input: the agent must ask the human
for it, never guess or reuse an address from elsewhere.** Use the real
ship-from address; it stays in eBay and in your local config, never in
this repo. Record the key you chose.

## Step 6: Fill in config.json and smoke-test (agent)

1. Copy `setup/config.example.json` to
   `~/workspace/custom-connectors/custom.ebay/bin/config.json`.
2. Run the CLI's `policies` command to list your policy IDs:
   `~/workspace/custom-connectors/custom.ebay/bin/ebay policies`
3. Put the three policy IDs and your location key into `config.json`.
   (Drafts may still override any of them per listing.)
4. Smoke test, read-only:
   - `ebay check` — should print "OK - token works" and your fulfillment
     policies.
   - `ebay offers` — lists any existing offers (an empty list is fine).
   - `ebay listing-create --file setup/draft.example.json --dry-run` —
     prints the inventory and offer payloads without sending anything.
     **Run this one from the repo root**
     (`~/workspace/muse-ebay-shopkeeper/`), so the relative `setup/`
     path resolves. Replace the example draft's placeholder policy
     values or delete those lines to exercise the `config.json`
     fallback, and replace the category ID
     (`ebay category-suggest --query "..."` finds real ones).

If the CLI prints `credential error: missing access_token surrogate
for credential custom.ebay`, step 2 did not complete: the `custom.ebay`
connection was never registered (or was registered under a different
name), so there is no credential for the CLI to attach. Go back to
step 2 and register the connection. Do not re-consent or reconnect an
existing connection to fix this; there is no existing connection yet.

If `check` returns 401/403: confirm the request carried the credential
(the CLI attaches it automatically; a hand-built request without the
surrogate helper goes out unauthenticated), confirm both hosts were
registered in step 2, and only then re-register with
`credentials.request_api_access` and `reconnect: true`.

## Step 7: Your first listing

Follow `skill/SKILL.md`: photos first (durably hosted, see
`docs/IMAGE-HOSTING.md`, or `ebay image-upload` per photo), fresh price
comparables per `skill/pricing/SKILL.md`, a draft JSON, your explicit
confirmation of title and price, publish, and a read-back to verify the
listing is live.

## Troubleshooting pointers

- Weird API errors while publishing: read `docs/QUIRKS.md` before
  debugging; most of them are already explained there.
- Something seems impossible through the API: check `docs/LIMITS.md`;
  buyer messages and offer negotiation are the big two, by design.
