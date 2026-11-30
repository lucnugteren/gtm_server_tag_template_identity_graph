# Identity Graph Tag Template for Server GTM

Use this server GTM tag template to recognise visitors across sessions and devices, and to keep track of which channels brought them to your site. It sets a first-party user ID cookie (`__ln_uid`) from your server container and stores a profile per visitor in Stape Data Store or Google Firestore. Each profile holds one touchpoint per channel per session: Google Ads, Meta, TikTok, organic search, email, direct and so on.

On its own, this gives you a first-party user ID that survives longer than a single cookie. Together with the [Attribution Weight variable template](https://github.com/lucnugteren/gtm_server_variable_template_attribution_weight) it lets you send each ad platform only its own share of a conversion, instead of letting every platform claim 100%.

## How visitors are recognised

The tag looks for a known profile in this order. The first match wins.

| Order | Identifier | What it can do |
|---|---|---|
| 1 | Email (SHA-256) | Links devices to one person and merges profiles |
| 2 | `__ln_uid` cookie | Links a browser to a profile |
| 3 | GA4 client ID | Links a browser to a profile when the `__ln_uid` cookie is gone |
| 4 | Stape User ID | Bridges a gap within a short window. Never merges profiles |

When an email comes in that belongs to another profile, both profiles are merged. The profile with the earliest first touch is kept, so the first click is never lost. The other profile gets a `merged_into` pointer. When a device profile already has a different email (a shared laptop, for example), nothing is merged and the cookie is left alone.

The Stape User ID layer is optional and needs the Stape User ID power-up. Without it, this layer is skipped. Turn it off when your server container runs behind a proxy (for example a Cloudflare Worker on a path of your own domain): the ID is then calculated on the proxy IP and changes on every request.

## What is stored

Two collections:

- `ln_profiles`: one document per profile, keyed by the `__ln_uid` value.
- `ln_ids`: one document per identifier (`em_<hash>`, `ga_<client id>`, `suid_<id>`), pointing to the profile.

A profile looks like this:

```json
{
  "pid": "4f1c2b3a-...",
  "created": 1764500000000,
  "em": "<sha256 of the email>",
  "session_count": 4,
  "first_channel": "meta",
  "first_ts": 1764500000000,
  "tp": {
    "meta": { "first": 1764500000000, "last": 1764500000000, "count": 1 },
    "google_ads": { "first": 1764900000000, "last": 1764900000000, "count": 2 },
    "direct": { "first": 1764700000000, "last": 1764700000000, "count": 1 }
  },
  "ids": { "ga": ["123.456"], "suid": "..." }
}
```

Sessions are counted on the GA4 `ga_session_id`, so every channel is counted once per session, no matter how many events fire on the landing page.

## How channels are detected

| Channel | Detected by |
|---|---|
| Google Ads | `gclid`, `gbraid`, `wbraid`, or a paid `utm_medium` with source google / youtube |
| Meta | `fbclid` (without a non-paid `utm_medium`), or a paid `utm_medium` with source facebook / instagram / meta / fb / ig |
| TikTok | `ttclid` |
| Microsoft Ads | `msclkid` |
| LinkedIn | `li_fat_id` |
| Pinterest | `epik` |
| Snapchat | `ScCid` |
| Reddit | `rdt_cid` |
| X | `twclid` |
| ChatGPT Ads | `oppref` |
| Other paid | A paid `utm_medium` (cpc, ppc, paid, cpm, display) without a known source |
| Email | `utm_medium` email / newsletter, Klaviyo, Mailchimp or MailerLite as source, or a webmail referrer |
| AI | ChatGPT, Perplexity, Claude, Gemini or Copilot as referrer or `utm_source` |
| Organic social | A social network as referrer, or `fbclid` with a non-paid `utm_medium` |
| Organic search | A search engine as referrer |
| Referral | Any other external referrer |
| Direct | No click ID, no UTMs and no external referrer |

Direct sessions are stored, but they never become the first channel and they never count as a paid touchpoint.

## New vs. returning and first click flags

Every event named `purchase` (configurable) with a `transaction_id` is counted once per transaction ID. The profile and the email document (`ln_ids/em_<sha256 hex of the email>`) then hold:

| Field | Meaning |
|---|---|
| `purchase_count` | Number of purchases across all merged devices |
| `first_purchase_id` | Transaction ID of the first purchase |
| `first_purchase_ts` | Time of the first purchase |
| `first_click_channel` | The first channel of this customer at the moment of the first purchase |

Read them with the Stape Store Lookup variable (or the built-in Firestore Lookup variable), on the email document rather than the cookie. At the moment of purchase the email is always there, and on a new device the cookie still points to the new, empty device profile.

- Collection: `ln_ids`
- Document ID: `em_{{your SHA-256 email variable, hex}}`
- Document path: `first_purchase_id` (or `first_click_channel`, `purchase_count`)

**New customer.** This tag writes the purchase at the same moment your conversion tags read it, and server GTM has no tag sequencing. So never test `purchase_count`, test the first purchase ID instead. A customer is new when `first_purchase_id` is empty or equals the `transaction_id` of this purchase. Both are true whether the lookup runs before or after the write. In GTM that is one tag with two triggers:

```
Trigger 1: {{Lookup - first_purchase_id}}  equals  undefined
Trigger 2: {{Lookup - first_purchase_id}}  equals  {{Event Data - transaction_id}}
```

**New customer first click.** For a new customer the email document may not exist yet when your tag reads it, so read the first channel from the profile instead: a second lookup on collection `ln_profiles`, document ID `{{Cookie - __ln_uid}}`, document path `first_channel`. Add `{{Lookup - first_channel}} equals google_ads` (or `meta`, and so on) to both triggers. The one case this misses is a new customer whose first click was on another device and who buys on a device we have not linked yet.

**Historical customers.** Without them, everyone who bought before you installed this tag counts as new. Import one document per past customer into `ln_ids`, before you go live.

CSV format, comma separated, one row per customer:

```
document_id,purchase_count,first_purchase_id
em_3f2a9c...,2,imported
```

| Column | Rule |
|---|---|
| `document_id` | `em_` followed by the SHA-256 hash (hex, lowercase) of the normalized email |
| `purchase_count` | Number of orders, a whole number of 1 or more |
| `first_purchase_id` | `imported` (any value that is never a real transaction ID) |
| `first_purchase_ts` | Optional: first order date in milliseconds |

Normalize every email exactly like the tag (and Google) does before hashing: trim, lowercase, and for `gmail.com` and `googlemail.com` remove the dots before the @. So `Jane.Doe@Gmail.com` becomes `janedoe@gmail.com`. If the normalization differs, nothing matches. Never upload plain emails: they don't match, and you don't want them in your store.

In Stape: Data Store > `ln_ids` > three dots > **Import CSV**, comma as delimiter, and under **Select a column for document names** pick `document_id`. Do not name that column `key`: Stape then generates random document IDs and keeps your value as a field, so the tag never finds it (verified 2026-11-30). For Firestore, write the same documents (ID `em_<hash>`, fields `purchase_count` and `first_purchase_id`) to the `ln_ids` collection.

The first time an imported customer comes back and leaves their email, the tag adds the import to their profile. Only import customers you have a legal basis for.

## Requirements

- A server GTM container with the GA4 client.
- Stape Data Store (Stape Pro plan or higher), or Google Firestore.
  - Stape: no API key needed. Stape passes the container's key in the request headers.
  - Firestore: the container's service account needs the Cloud Datastore User role. On Stape, connect a Google service account in the container settings first.
- Consent: the tag only reads and writes when `analytics_storage` is granted.

## Installation

1. Download [`template.tpl`](template.tpl).
2. In your server GTM container, go to **Templates**, then **Tag Templates**, then **New**.
3. Open the menu in the top right, click **Import**, and select `template.tpl`.
4. Click **Save**.
5. Create a new tag of type **Identity Graph**, choose your storage and tick the paid channels you advertise on.
6. Fire it on all events of the GA4 client, for example a trigger on **Client Name** equals `GA4`.
7. Give it a high tag firing priority (for example `100`), so it starts before your conversion tags.

If you already set a `__ln_uid` cookie from your web container (for example with the [User ID tag template](https://github.com/lucnugteren/gtm_web_tag_template_user_id)), the existing value becomes the profile ID. You can then remove the web tag.

## Settings

| Field | Default | Description |
|---|---|---|
| Storage | | Stape Data Store or Google Firestore. |
| Firestore project ID | Container project | Only for Firestore. |
| Use the Data Store of another container | Off | Share one store across containers, for example in a multi-domain setup. Needs the container API key of that container. |
| Profiles collection | `ln_profiles` | |
| Identifiers collection | `ln_ids` | |
| Consent check | | Auto (reads `analytics_storage` from `x-ga-gcs` or `consent_settings`), a custom value, or no check. |
| Without a consent signal | | Treat as denied or as granted. |
| Purchase event name | `purchase` | Events with this name and a `transaction_id` are counted as purchases. |
| Email | Event data | Plain email (normalized like Google, then hashed) or a SHA-256 hash (hex or base64url). Empty reads `user_data.sha256_email_address`, `user_data.email_address`, `user_data.email` or `email`. If your email arrives somewhere else, fill in your own variable, for example a User Data variable. |
| Paid channels | | The channels that count as paid. With nothing ticked, every channel except Other paid counts. Use the same selection in Attribution Weight. |
| Use the Stape User ID | On | Turn off behind a proxy. |
| Stape User ID window | `30` minutes | How recent a Stape User ID match must be. |
| Cookie domain | `auto` | |
| Cookie lifetime | `365` days | |
| Log to console | Off | Writes every decision to the console in preview mode. |

The tag overview in GTM only lists the values you have set, so fill in every field you want to see at a glance.

## Requests and costs

Most events cost nothing. A known visitor within the same session, without an email and without a new paid click, skips the store completely. A new session costs one read and one or two writes. A purchase with an email costs up to three reads. Stape Data Store usage counts towards your Stape plan.

## Limitations

- Safari deletes cookies after 7 days without a visit, unless your server container runs on the same origin as your site (a path on your own domain, not a subdomain). After a longer gap, only an email brings a visitor back to their profile.
- Server GTM only sees visits. Ad views without a click are invisible.
- Two events of the same visitor at exactly the same moment can overwrite each other's write. This is rare and costs at most one touchpoint.
- When the store returns an error, the tag writes nothing for that event, so a hiccup never overwrites a profile.

## Companion templates

- [Attribution Weight variable template](https://github.com/lucnugteren/gtm_server_variable_template_attribution_weight) to send each platform its own share of a conversion.
- [Profit Calculation variable template](https://github.com/lucnugteren/gtm_server_variable_template_profit) for accurate profit as conversion value.
- [Shopify Custom Pixel](https://github.com/lucnugteren/shopify_custom_pixel) for a GTM dataLayer in Shopify checkout.
- [Purchase Count tag template](https://github.com/lucnugteren/gtm_web_tag_template_purchase_count) for new vs. returning customers in Google Ads.
- [User ID tag template](https://github.com/lucnugteren/gtm_web_tag_template_user_id) for external ID matching in Meta.
- [Restore GCLID tag template](https://github.com/lucnugteren/gtm_web_tag_template_restore_gclid) for Safari-stripped click IDs.

More at [lucnugteren.com/resources](https://lucnugteren.com/resources).
