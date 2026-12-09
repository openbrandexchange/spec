# OBX Protocol 0.3

**Status:** v0.3.1. Normative. Machine-readable contract: [`openapi/obx-protocol.yaml`](../openapi/obx-protocol.yaml) and [`schemas/`](../schemas). Where this document and the OpenAPI file disagree, report it; until fixed, this document wins.

**The OBX Protocol is the standard.** It is what retailers' software reads, and passing its conformance profile is what "OBX-conformant" means ([conformance.md](conformance.md)). The [Ingest API](ingest.md), the [import format](import-format.md) and the Node Admin + Portal API are optional companions: how content gets into a node and how a brand runs it is up to the node. New here? [OBX in 10 minutes](quickstart.md) walks a retailer's developer through the five calls that matter.

The key words MUST, MUST NOT, REQUIRED, SHALL, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals.

## 1. What this is

Open Brand Exchange (OBX) is how a **brand** delivers its final product content to its **retailers**:

- **products** (style/model), **variants** (colour/size with GTIN), article data (materials, care, origin);
- **final images** with role, view, order, usage rights and AI provenance.

A **node** is one brand company's deployment (self-hosted or hosted by a vendor). It has three faces:

| Face | For | Contract |
|---|---|---|
| OBX Protocol (this document) | retailers' software (shop, PIM, ERP) pulling content | normative |
| OBX Ingest API ([ingest.md](ingest.md)) | the brand's own automation publishing content | optional; normative for nodes that offer it (capability `ingest`) |
| Portal + admin | people: the brand's staff and the retailers' buyers | non-normative ([node-admin.yaml](../openapi/node-admin.yaml)) |

Principles: small, pull-first, idempotent, everything repeatable. What the brand did not publish does not exist. A retailer's software never sees more than that retailer could see in the brand's portal.

Out of scope: prices, stock, orders, EDI, video/3D assets (reserved), federation between nodes.

## 2. Conventions

- HTTPS only (plain HTTP is allowed for `localhost` development). JSON bodies are UTF-8. Field names are `snake_case`. Timestamps are RFC 3339 (UTC RECOMMENDED).
- **Forward compatibility.** Clients MUST ignore unknown fields, unknown change `type`s, unknown capability strings and unknown webhook event types, and MUST accept unknown values of every enumeration and vocabulary. The JSON Schemas in this repository are *closed* so that producers can check their output; consumers MUST NOT reject documents at runtime because of unknown members or values. From 0.3 on, everything under `/obx/v1` changes only by addition ([versioning.md](versioning.md)), so these rules are all a client needs to keep working. What "accept" means for a value a client does not know:

  | Where | An unknown value means |
  |---|---|
  | `Change.type`, webhook event `type` | skip the entry or event (and move the cursor on) |
  | `Change.op` | skip the entry; never treat it as an upsert or a delete |
  | `ChangesPage.phase` | treat as `live` |
  | `Asset.media_type` | skip the asset (do not download it) |
  | `Asset.role`, `Asset.view` | treat as `other` |
  | `color.family`, care `category`, `footwear_materials` values, `certifications[].scope`, `provenance.source`, `provenance.c2pa` | treat as `null` (not stated) |
  | `rights.license` | treat as `custom`: do not assume the `retailer-use` terms |
  | a value in `rights.channels` | ignore that value; the asset is not licensed for a channel the client cannot name |
  | a rendition name in `renditions` | ignore that rendition |
  | a registry key of `features` with an unknown value, an unknown code of a part, material, qualifier, care instruction, `item_type`, `item_subtype`, `target_group` or certification `scheme` | keep the code; show the term's `name` when there is one, else the code |
  | `obx_error` | act on the HTTP status |
- **Extensions.** Implementation-specific fields MUST be named `x-<vendor>-<name>` (pattern `^x-[a-z0-9]+-[a-z0-9_-]+$`, for example `x-acme-crop`), with any JSON value. Standard fields never start with `x-`. The schemas say on which objects they are allowed (brand, product, variant, `color`, asset, `rights`, `provenance`, the parts, fibres and terms of `materials`, care entries, certifications, `measurements`). A node MUST store the extension members a brand writes on those objects and MUST return them unchanged in every response that carries the object, `/changes` and exports included ([ingest.md §3.1](ingest.md#31-put--create-or-replace)); a node never invents meaning for another vendor's extension. Consumers ignore the ones they do not know.
- **Ids.** Every object has a node-assigned opaque `id` (`^[A-Za-z0-9][A-Za-z0-9._~-]{0,127}$`), stable for the life of the object, and the brand's own `external_id`. Clients MUST treat ids and cursors as opaque.
- **Localised text** is an object keyed by BCP 47 tag: `{"nl": "Trui", "en": "Sweater"}`. A tag is a language with an optional script and an optional region, in canonical case: `nl`, `de-CH`, `zh-Hant`, `sr-Latn-RS`, `es-419` ([LocalizedText](../schemas/LocalizedText.json)). Enumerations are stable lowercase keys; labels are presentation and belong to the client. The exception are the terms of `materials` and `care`, which carry their names per language ([5.9.1](#composition)). A consumer MAY ask for one language ([§2.3](#language-selection)).
- **Null vs absent.** Response objects include every property of their schema; unknown values are `null` (except where a schema says a property is only present in some responses). Inside `measurements` and `features` only the stated members are present (an object without members is `null`); a term's `name` is `null` when there is none, a fibre's `qualifiers` is `[]` when it has none and its `percentage` is `null` when none is stated ([5.9.1](#composition)).
- Every response SHOULD carry `OBX-Version: 0.3`.

### <a id="pagination"></a>2.1 Pagination

**Every list is paginated with an opaque cursor; one response is one page.** A client that reads only the first response sees only the first page.

| Endpoint | `limit` | Response | More pages | Last page |
|---|---|---|---|---|
| `GET /obx/v1/products` ([§7](#7-reading-objects)) | 1–100, default 25 | `{"items": [...], "next_cursor": "…" \| null}` | `next_cursor` is a string | `next_cursor` is `null` |
| `GET /obx/v1/changes` ([§6](#6-the-change-feed)) | 1–500, default 100 | [ChangesPage](../schemas/ChangesPage.json): `changes`, `next_cursor`, `has_more`, `phase` | `has_more` is `true` | `has_more` is `false`; `next_cursor` is still present and is where the next poll starts |

- **Keyset, not offsets.** `/products` pages are ordered by `id` ascending and the next page starts after the last `id` of the previous one, so pages do not shift when products are added or removed while a client pages: every product that exists during the whole walk appears exactly once. The change feed's cursor is a position in the feed (§6.4).
- **Follow the cursor, not the count.** Nodes MAY return fewer items than `limit` (also zero) on any page that is not the last. Clients MUST NOT treat a short page as the end; only `next_cursor: null` (lists) or `has_more: false` (feed) is.
- **Same query on every page.** Send the cursor with the same other parameters as the first request (`brand_id`, `updated_since`); changing them between pages is not defined. `limit` may change.
- **Opaque.** Clients MUST NOT parse, build or modify cursors (§2). An unusable cursor is answered `400` (`cursor_invalid`, or `invalid_request`); a feed cursor older than the node keeps is `410 cursor_expired`: restart `/changes` without a cursor.
- **Limits** are in the discovery document: `limits.products_page_max`, `limits.changes_page_max`. A `limit` above the node's maximum is not an error: the node MUST answer with its maximum (it clamps), so a client may always ask for `limit=500`. A `limit` that is not an integer or is below 1 is `400 invalid_request`.
- `GET /obx/v1/brands` is not paginated. `GET /obx/v1/products` is for browsing and targeted reads; to keep a copy, read `/changes`, which also delivers deletes. For one big download use exports (§8).

Every product, all pages (curl and jq):

```sh
cursor=""
: > products.ndjson
while :; do
  page=$(curl -sf -G -H "Authorization: Bearer $TOKEN" "$HOST/obx/v1/products" \
         --data-urlencode "limit=100" ${cursor:+--data-urlencode "cursor=$cursor"}) || exit 1
  echo "$page" | jq -c '.items[]' >> products.ndjson
  cursor=$(echo "$page" | jq -r '.next_cursor // empty')
  [ -z "$cursor" ] && break
done
```

JavaScript (`fetch`):

```js
async function* allProducts(host, token, params = {}) {
  let cursor = null;
  do {
    const q = new URLSearchParams({ limit: "100", ...params });
    if (cursor) q.set("cursor", cursor);
    const res = await fetch(`${host}/obx/v1/products?${q}`, {
      headers: { Authorization: `Bearer ${token}` },
    });
    if (!res.ok) throw new Error(`${res.status} ${(await res.json()).obx_error}`);
    const page = await res.json();
    yield* page.items;
    cursor = page.next_cursor; // null on the last page
  } while (cursor);
}

for await (const p of allProducts(process.env.HOST, process.env.TOKEN)) console.log(p.style_number);
```

Go, with the [obx-go](https://github.com/openbrandexchange/obx-go) SDK (`client.Sync` does the same for the change feed; a version with only `net/http` is in the [quickstart](quickstart.md#4-pagination-every-list-has-more-pages)):

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/openbrandexchange/obx-go/client"
	"github.com/openbrandexchange/obx-go/obx"
)

func main() {
	c, err := client.New(client.Config{
		BaseURL:      os.Getenv("HOST"),
		ClientID:     os.Getenv("CLIENT_ID"),
		ClientSecret: os.Getenv("CLIENT_SECRET"),
	})
	if err != nil {
		log.Fatal(err)
	}
	n := 0 // EachProduct follows next_cursor until it is null
	err = c.EachProduct(context.Background(), client.ProductsQuery{Limit: 100},
		func(p *obx.ProductDetail) error {
			n++ // handle p here
			return nil
		})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(n, "products")
}
```

The change feed loop is the same with `has_more` as the stop condition and the cursor saved after every page; see the [quickstart](quickstart.md#4-pagination-every-list-has-more-pages).

### <a id="notifications"></a>2.2 Get notified instead of polling

A node with the `webhooks` capability (§9) tells a consumer when there is something to read, so it does not have to poll every minute:

1. Subscribe once: `POST /obx/v1/webhooks` with `{"url": "https://store.example/hooks/obx", "events": ["changes.available", "grant.updated"]}`. The answer carries the signing `secret`, only this once.
2. When the feed has new entries for the subscriber, the node posts a [WebhookEvent](../schemas/WebhookEvent.json):
   ```json
   {"id": "evt_1", "type": "changes.available", "created_at": "2026-09-28T10:00:00Z", "data": {"latest_seq": 1044}}
   ```
3. The receiver verifies `OBX-Webhook-Signature` (§9), answers 2xx within 10 s, de-duplicates on `id` and then **reads `/changes` from its stored cursor until `has_more` is `false`**.

The webhook is a wake-up call and carries no catalog data; `/changes` stays the source of truth. Consumers SHOULD keep a slow poll as a safety net (a lost delivery then only delays the update).

### <a id="language-selection"></a>2.3 Language selection (capability `language_selection`)

Without a selection every localised field carries every language the node has (as in 0.3). A consumer that writes one shop language can ask for that language instead ([proposal 0010](proposals/0010-language-selection.md)):

1. **Asking.** `?lang=<tag>` on `GET /brands`, `/brands/{id}`, `/products`, `/products/{id}`, `/products:by-gtin` (`GET` and `POST`), `/assets/{id}` and `/changes`, and `lang` in an [ExportRequest](../schemas/ExportRequest.json). The value is a BCP 47 tag of the [LocalizedText](../schemas/LocalizedText.json) form, read case-insensitively with `_` as `-` (`de_ch` = `de-CH`), or the reserved value `universal` (rule 6). Any other value is `400 invalid_request`. Without `lang`, the node reads `Accept-Language` (RFC 9110 §12.5.4): it takes the ranges in order of `q` (equal `q`: as written; `q=0` and `*` are skipped) and selects the first one whose RFC 4647 *lookup* matches a tag of discovery `selectable_languages`. When no range matches, there is **no** selection and the response is the 0.3 response, so a client with a default `Accept-Language` that the node cannot serve loses nothing. `lang` always wins over `Accept-Language`.
2. **The selected language.** For `lang=<tag>` the node selects the RFC 4647 lookup of the tag in `selectable_languages` (`en-GB` → `en`, `de-CH` → `de`); when nothing matches it selects its default language (the first of `languages`). Discovery `selectable_languages` lists every language a node can select: the content `languages` first, in their order, then the languages it only has term names for (for a node that uses [`vocabularies/`](../vocabularies): `de` and `fr` as well).
3. **One language per field.** With a selection, every LocalizedText in the response (names, descriptions, `color.name`, `alt_text`, the brand's `description`, the `name` of every term in `materials` and `care`, LocalizedText values in `attributes`) holds exactly one member. A node MUST serve the selected language for every field that has it, in the brand's stored texts or, for a vocabulary code, in the vocabulary. Otherwise it falls back per field in this order: the default language, the other content `languages` in their order, then the field's remaining tags in byte order. A node MUST NOT fill a missing language with a translation made at request time. A field without any text stays `null`.
4. **Saying what was served.** A response with a selection MUST carry `Content-Language: <selected tag>` (for `universal`: the default language). Every Brand, Product, Variant and Asset in it carries `language_fallbacks` ([LanguageFallbacks](../schemas/Common.json)): one member per localised field of that object that is served in another tag than the selected one, the JSON Pointer of the field to the tag it is served in, `{}` when there is none (`{"/name": "nl", "/color/name": "nl"}`). Variants and assets inside a ProductDetail carry their own. A response without a selection has no `language_fallbacks` and no `Content-Language`.
5. **Caching and the feed.** A node with the capability MUST send `Vary: Accept-Language` on these endpoints, and the `ETag` of a product depends on the selection. In `/changes`, `lang` shapes each entry's `data` only: cursors, `seq`, the order and the snapshot are the same for every selection, so a consumer MAY change `lang` between pages and keep its cursor. An export with `lang` writes the manifest's objects as the read endpoints would.
6. **`universal`: codes only.** For a consumer that maps codes in its own system. Every term `name` in `materials` and `care` is `null` (the code is the value; the `null` follows [§2](#2-conventions) "Null vs absent"), `color.family` and the other enumerations are codes as always. Free texts have no code and are served as for `lang=<default language>`; `Content-Language` is that language, and `language_fallbacks` reports the free texts that fell back from it.
7. **A node without the capability** ignores `lang` and `Accept-Language` and answers as in 0.3; a consumer sees that by the missing capability, the missing `Content-Language` or the full LocalizedText maps.

## 3. Discovery

`GET https://<host>/.well-known/obx` (public, `Access-Control-Allow-Origin: *`; it is the only endpoint with CORS headers, see [security.md §4](security.md#4-urls-and-downloads)) returns the [DiscoveryDocument](../schemas/DiscoveryDocument.json): protocol version, the publisher (name, logo, accent colour, contact, welcome text), `api_base` (`https://<host>/obx/v1`), the OAuth2 token endpoint and scopes, the access-request URL, the ingest URL, `capabilities`, the published brands, content `languages` (first = default), `selectable_languages` (with `language_selection`, [§2.3](#language-selection)) and `limits`.

It MUST work on every hostname the node answers on, including a brand's custom domain. Before first-run setup a node answers `503` with `setup_required`.

**Capabilities** (unknown values MUST be ignored): `changes`, `products`, `by_gtin`, `renditions` (all REQUIRED for the protocol conformance profile), and OPTIONAL `exports`, `webhooks`, `usage`, `access_requests`, `ingest`, `ingest.server_renditions`, `ingest.direct_upload` ([ingest.md §4](ingest.md#files)), `portal`, `collections` ([5.10](#510-collections)), `collections.scheduled_release` ([5.10](#510-collections)), `documents` ([5.11](#511-collection-documents)), `language_selection` ([§2.3](#language-selection)). An endpoint of a capability that is not offered answers `501 not_implemented`.

Brands can be listed in public **directories** (lists of discovery URLs, no data); see [directory.md](directory.md).

## 4. Access

### 4.1 Access requests

`POST /obx/v1/access-requests` (unauthenticated) with [AccessRequestInput](../schemas/AccessRequestInput.json): retailer company, contact, what is requested (`portal`, `api`), optional brands and message. Nodes MUST rate-limit it (RECOMMENDED 5 per hour per IP) and MUST answer identically whether or not the retailer is already known. The `202` response contains the request `id`, `status: pending`, and a `request_token` that is shown only once.

The requester polls `GET /obx/v1/access-requests/{id}` with `Authorization: Bearer <request_token>` (at most once per minute). The brand approves or rejects in its admin (a rejection MAY carry a `reason`, which is shown to the requester). After an approval that includes API access, the **first** status read returns `credentials.client_secret`; every later read returns `null` and `claimed: true`. If the secret is lost, the brand rotates it in the admin. Portal access is delivered as an e-mail invitation to the contact.

### 4.2 OAuth2 client credentials

Machines authenticate with OAuth2 client credentials (RFC 6749 §4.4) at `POST /obx/v1/oauth/token`. Nodes MUST support `client_secret_basic` and MAY support `client_secret_post`. There are no refresh tokens and no user passwords in machines. Access tokens SHOULD live 3600 s; clients request a new one when a call returns `invalid_token`. The token endpoint answers RFC 6749 error JSON (`invalid_client`, `invalid_scope`, ...), not problem+json.

| Scope | Allows |
|---|---|
| `catalog:read` | discovery of own grant, brands, products, variants, `/changes`, GTIN lookup, exports metadata, webhooks |
| `media:read` | `web`, `square`, `thumb` renditions, export zip parts |
| `media:original` | the `original` rendition; only granted when the brand allows originals for this retailer |
| `usage:write` | `POST /usage` |

`scope` in the token request is optional (default: all scopes of the client). Requesting a scope the client does not have is `invalid_scope`.

### 4.3 Grants, revocation

A **grant** belongs to a retailer: the brands it may see (`brand_ids`, `null` = all published brands), the scopes its clients may hold and whether originals are allowed. `GET /obx/v1/grant` returns the caller's [Grant](../schemas/Grant.json).

When the brand blocks the retailer or revokes the client, every call fails with `401` and `obx_error: access_revoked` (the token endpoint answers `invalid_client`). A consumer MUST then stop syncing; what it does with content already synced is its own policy (RECOMMENDED: keep, and tell a human).

`access_revoked` is only for access that was taken away: a blocked retailer, a revoked or deleted client, a revoked ingest token. **Rotating a client's secret is not a revocation**: access tokens issued with the old secret stop working and are answered `401 invalid_token`, the same as an expired token, so the consumer asks for a new token (with the new secret) and goes on from its cursor. A consumer that still has the old secret then gets `invalid_client` from the token endpoint.

When a grant changes so that the visible set changes (brands added or removed, originals toggled), the node writes a `grant` change with `resync: true` for that retailer (section 6.5).

## 5. Data model

Schemas: [Brand](../schemas/Brand.json), [Product](../schemas/Product.json) / [ProductDetail](../schemas/ProductDetail.json), [Variant](../schemas/Variant.json), [Asset](../schemas/Asset.json), [Rendition](../schemas/Rendition.json), [Rights](../schemas/Rights.json), [Provenance](../schemas/Provenance.json), [Materials](../schemas/Materials.json), [Care](../schemas/Care.json).

### 5.1 Brand
A label published by the node (`id`, `external_id`, `name`, `logo_url`, `website`, `description`, `updated_at`). One node MAY publish several brands.

### 5.2 Product
A style/model: `style_number`, `name` and `description` (localised), `item_type`, `item_subtype`, optional `gpc_brick` (GS1 GPC), `target_group`, `season`, `collection`, `materials`, `contains_animal_origin`, `footwear_materials`, `care`, `country_of_origin`, `certifications`, `dpp_url` (link to the Digital Product Passport once one exists), `features`, free `attributes`, `created_at`, `updated_at`. The article data added in 0.2 is described in [5.9](#59-article-data).

`updated_at` changes when the product's own protocol representation changes. Product endpoints return **ProductDetail** (the product plus its published `variants`, ordered by `external_id` in byte order, and visible `assets`, ordered by `color_code` with `null` first and then `position`). In `/changes`, product `data` has neither array; variants and assets are separate entries.

<a id="item-types"></a>**`item_type`** is an open vocabulary (pattern `^[a-z][a-z0-9_]{0,63}$`). RECOMMENDED keys: `t_shirt`, `top`, `shirt`, `blouse`, `polo`, `sweater`, `cardigan`, `hoodie`, `sweatshirt`, `vest`, `jacket`, `coat`, `blazer`, `suit`, `dress`, `skirt`, `trousers`, `jeans`, `shorts`, `jumpsuit`, `leggings`, `underwear`, `lingerie`, `nightwear`, `swimwear`, `socks`, `shoes`, `sneakers`, `boots`, `sandals`, `bag`, `backpack`, `luggage`, `wallet`, `belt`, `hat`, `cap`, `scarf`, `gloves`, `tie`, `jewelry`, `watch`, `eyewear`, `accessory`, `home`, `generic_product`.

Suitcases and other travel luggage are `luggage`, not `bag`: retailers filter them separately and airlines measure them differently.

<a id="item-subtypes"></a>**`item_subtype`** refines `item_type` (open vocabulary, same pattern, `null` when not stated). RECOMMENDED keys:

| `item_type` | `item_subtype` |
|---|---|
| `bag` | `handbag`, `shoulder_bag`, `crossbody`, `tote`, `clutch`, `belt_bag`, `backpack`, `laptop_bag`, `briefcase`, `weekender`, `toiletry_bag`, `wallet`, `card_holder` |
| `luggage` | `underseat`, `cabin`, `check_in_medium`, `check_in_large`, `pilot_case`, `garment_bag`, `duffel` |
| `shoes` | `sneaker`, `running`, `hiking`, `lace_up`, `loafer`, `pump`, `sandal`, `slipper`, `ankle_boot`, `boot`, `knee_boot` |

**`target_group`** RECOMMENDED keys: `women`, `men`, `unisex`, `girls`, `boys`, `kids`, `baby`.

**Materials** are a list of parts (`main`, `outer`, `lining`, ...) each with fibres and percentages (SHOULD sum to 100); parts, materials and qualifiers are terms with a code and a name per language; see [5.9.1](#composition). **Care** is an ordered list of ISO 3758-aligned codes, each with its category, symbol and name ([5.9.1](#care)). The vocabularies with their names are in [`vocabularies/`](../vocabularies) and listed in [import-format.md](import-format.md#fibres).

### 5.3 Variant
A sellable colour/size: `color` (`code`, localised `name`, `supplier_color`, `family`), `size`, `size_length`, `size_system`, `measurements`, `sku`, and the GTIN. Measurements belong to the variant because the sizes of one model differ (a cabin and a large suitcase, shoe sizes); see [5.9](#59-article-data).

**GTIN.** `gtin` is always the 14-digit normalised form (left-padded with zeros); `gtin_original` is the form the brand supplied (GTIN-8, UPC-A, EAN-13 or GTIN-14). The GTIN is the consumer's match key. Within one node a GTIN belongs to at most one variant. A variant can exist before its GTIN does (`gtin: null`) and its GTIN can be corrected later: that is an upsert of the same variant (same `id`, same `external_id`), never a delete and a new variant, so a consumer SHOULD keep its own link on the variant `id` and treat the GTIN as a value that may change.

### 5.4 Asset
A **final** product image. The node MUST only publish images the brand marked as final (published).

| Field | Meaning |
|---|---|
| `media_type` | `image` (v0.1). Consumers MUST ignore assets with an unknown media type. |
| `color_code` | colour it belongs to; `null` = all colours of the product |
| `variant_ids` | optional restriction to specific variants |
| `role` | `packshot`, `model`, `detail`, `ghost`, `flatlay`, `scene`, `swatch`, `size_chart`, `other` |
| `view` | `front`, `back`, `side`, `left`, `right`, `top`, `bottom`, `tilted_left`, `tilted_right`, `inside`, `detail`, `other`, or `null`. The same list as Fashion Cloud's `product_view` plus `inside`, so content maps losslessly. |
| `position` | 1-based order within (product, `color_code`). **One image per position**: among the visible assets of a product and colour, positions are unique. |
| `filename` | suggested file name of the original |
| `sha256`, `width`, `height`, `bytes`, `content_type` | of the original bytes (the hash is always present, even when the original rendition is not offered) |
| `rights`, `provenance` | see 5.6 and 5.7 |
| `renditions` | see 5.5 |

### 5.5 Renditions

| Name | Rule |
|---|---|
| `original` | exactly the uploaded bytes, never re-encoded (embedded C2PA Content Credentials and colour profiles survive). Only present when the brand allows originals and the caller has `media:original` (portal: the retailer is allowed originals). |
| `web` | `image/jpeg`, sRGB, longest side ≤ 2000 px, never upscaled, transparency flattened on white |
| `square` | the `web` image centred on a white (`#FFFFFF`) square canvas whose side is the longest side of `web` |
| `thumb` | `image/jpeg`, longest side ≤ 600 px, never upscaled |

Each [Rendition](../schemas/Rendition.json) has `url`, `url_expires_at`, `content_type`, `width`, `height`, `bytes` and `sha256`. URLs are either **short-lived signed URLs** (usable without `Authorization` until `url_expires_at`; RECOMMENDED lifetime 1 hour, minimum 5 minutes) or require the Bearer token (`url_expires_at: null`). A signed URL that has expired, or whose signature does not match (changed path, query or expiry), is answered `403 forbidden` on every node, never `401` (`401 unauthorized` is for a rendition request with neither a signature nor a token); a request with a valid Bearer token is served whatever the signature says. A node MUST NOT hand out permanent public URLs. Clients MUST treat URLs as opaque; when a signed URL expired, re-read the asset (`GET /obx/v1/assets/{id}`). How long a client may keep a signed URL and what it caches on is in [5.5.1](#551-signed-urls).

`GET /obx/v1/assets/{id}/renditions/{name}` MUST support `Range` (206), `If-None-Match` (304), and send `ETag` (the quoted sha256), `OBX-Content-SHA256` (hash of the complete representation), `Accept-Ranges: bytes` and `Content-Disposition: inline; filename="…"` (non-original renditions insert `_web`, `_square` or `_thumb` before a `.jpg` extension). A node without an image library (for example on Cloudflare Workers) obtains web/square/thumb from the client at ingest (see [ingest.md](ingest.md#renditions)); the rules above still apply.

#### 5.5.1 Signed URLs

Added by [proposal 0007](proposals/0007-private-asset-urls.md) (draft, target 0.4). The rules hold for every signed URL the protocol hands out: rendition `url`s, export parts, and any later document or download URL.

- **Private by default.** Content bytes are never public. A node MAY store them in private object storage and hand out URLs signed by that storage or its CDN, on another host than `api_base`. Such a URL MUST be bound to one object and one rendition, MUST stop working at `url_expires_at`, and MUST be answered with `403` when it has expired or was changed; the body need not be problem+json there. On the node's own host the rules of §5.5 apply unchanged, and a node SHOULD answer an intact but expired signature with `403 url_expired` (a changed one stays `403 forbidden`).
- **Expiry is stated.** Every signed `url` has `url_expires_at`, the moment it stops working, at least 5 minutes after the response that carried it and at most 24 hours ([security.md §4](security.md#4-urls-and-downloads)). A node MAY sign in windows (for example every whole hour, valid for two), so that the same object gives the same URL for a while and browsers and CDNs can cache it; `url_expires_at` is then the window's real end. The response that serves the bytes through a signed URL SHOULD carry `Cache-Control: private, max-age=<n>` with `n` no larger than the seconds left until `url_expires_at`.
- **Clients do not keep URLs.** A consumer MUST NOT store a signed URL past `url_expires_at`, MUST NOT put one into its own public pages, feeds or e-mails (it stops working and hands out the brand's content), and MUST NOT treat a changed URL as changed content. It keeps the asset `id`, the rendition name and its `sha256`, and gets a fresh URL by reading the asset (`GET /obx/v1/assets/{id}`, or the product) when it needs the bytes. A consumer that serves images to shoppers downloads them and serves its own copy.
- **Cache key.** The cache key of a rendition is its `sha256` (with the asset `id` and rendition name when a consumer wants to know where it came from). Signing again MUST NOT change `sha256`, `bytes`, `width`, `height` or `content_type`; new bytes MUST come with a new `sha256` and an asset upsert ([ingest.md §8 rule 6](ingest.md#changes)). A new signature is not a change: it writes no change entry and does not change `updated_at`. `ETag` is the quoted `sha256` on every URL of the same rendition, so a client MAY send `If-None-Match` with the `sha256` it has to a freshly signed URL and gets `304`.
- **Refresh, do not retry.** On `403` (or `401`) from a signed URL, or when less than a minute of `url_expires_at` is left, a client reads the asset again and uses the new URL; it MUST NOT retry the old one. A node MUST answer that read with URLs that are valid at least 5 minutes.

### 5.6 <a id="rights"></a>Rights
`license` (`retailer-use` or `custom` with `license_text`), `channels` (`webshop`, `marketplace`, `social`, `print`), `territories` (ISO 3166-1 alpha-2, `null` = worldwide), `embargo_until`, `expires_at`, `credit`, `model_release`.

- **Default rights** of a node that has not configured any: `{"license": "retailer-use", "license_text": null, "channels": ["webshop", "marketplace", "social"], "territories": null, "embargo_until": null, "expires_at": null, "credit": null, "model_release": null}`.
- **Embargo:** an asset under embargo IS delivered (so retailers can prepare) but consumers MUST NOT show it publicly before `embargo_until`.
- **Expiry:** when `expires_at` passes, the asset stops being visible and the node MUST write a tombstone for it no later than one hour after `expires_at`.
- **`retailer-use` licence** (template; brands with other terms use `custom`): the brand grants the retailer a non-exclusive, non-transferable, royalty-free licence, for the duration of their business relationship and until `expires_at`, to reproduce and display the asset solely to advertise and sell the brand's genuine products, in the listed channels and territories, not before `embargo_until`, and with the `credit` if one is given. Allowed edits: resizing, cropping that keeps the product recognisable, format conversion, and placing it in the retailer's own shop layout. This template is not legal advice.

### 5.7 Provenance
`ai_generated`, `ai_edited`, `source` (`photo`, `generated`, `composite`), `c2pa` (`embedded`, `sidecar`, `none`), `c2pa_manifest_url`, `generator`.

A publisher that knows an image is AI-generated or AI-edited MUST say so. Nodes MUST NOT strip provenance: originals are served byte-for-byte; derived renditions MAY lose embedded manifests, in which case the asset's `provenance` remains the authoritative statement (sidecar manifests MAY be linked). Consumers SHOULD carry `provenance` along to their own channels (EU AI Act art. 50).

### 5.8 Visibility

An object is **visible** to a retailer when all of the following hold:

1. the node is set up, the retailer is active and the client is not revoked;
2. **brand**: status `published` and in the retailer's grant;
3. **product**: status `published`, its brand is visible, and not all of its colours are held ([5.10](#510-collections));
4. **variant**: status `published`, its product is visible and its colour is not held;
5. **asset**: status `published`, its product is visible, its colour is not held (an asset of all colours: none of the conditions), its original and all renditions exist, and `rights.expires_at` is `null` or in the future.

Everything the protocol returns (lists, lookups, `/changes`, exports, renditions) follows this single rule. A node that does not hold collections treats the "held" conditions of rules 3 to 5 as always met. An object that is not visible is answered with `404 not_found`, never `403` (no existence leak).

### 5.9 Article data

Added in 0.2 ([proposal 0002](proposals/0002-product-data.md)). Every field is optional: a node that does not have the information returns `null`, and a 0.1 consumer ignores the fields. Units are fixed and part of the field name (cm, kg, l, inch); there are no unit fields and no conversions. Which of these fields EU law requires is in [5.9.7](#legal-basis); the others are voluntary.

#### <a id="composition"></a>5.9.1 Composition

- **`materials`**: `[{"part": {"code": "lining", "name": {"en": "Lining", "nl": "Voering"}}, "fibers": [{"material": {"code": "polyester", "name": {"en": "Polyester", "nl": "Polyester"}}, "percentage": 100, "qualifiers": [{"code": "recycled", "name": {"en": "Recycled", "nl": "Gerecycled"}}, {"code": "post_consumer", "name": {"en": "Post-consumer", "nl": "Post-consumer"}}]}]}]`. Since 0.3 ([proposal 0004](proposals/0004-terms-with-names.md)) `part`, `material` and each entry of `qualifiers` are **terms**: a stable `code` that machines match on, and a `name` per language ([LocalizedText](../schemas/LocalizedText.json)) for people. A language without a name is omitted, never an empty string. `percentage` is the fibre's share of the part, above 0 and at most 100, or `null` when the brand does not state one (leather on a bag, a trim, a composition given without percentages); a node never invents or spreads percentages. The percentages of a part SHOULD sum to 100 when all its fibres state one.
- **Where names come from.** The codes and their names are in [`vocabularies/`](../vocabularies) (`parts.json`, `materials.json`, `qualifiers.json`, `care.json`). For a code in a vocabulary a node SHOULD return the vocabulary's name (a node with its own reviewed translations MAY return those, in the same languages or more); for another code it returns the name it was given on write, or `null`. On write paths (Ingest API, imports, admin) `name` MAY be left out. A consumer SHOULD show the name in the shopper's language and fall back to its own text for the code.
- **Part codes**: `main` (the product has one composition; its name is `null`, a label shows its fibres without a heading), `outer`, `lining`, `filling`, `padding`, `trim`, `pocket_lining`, `shell` (luggage), `handle`, `strap`, and for footwear `upper`, `sole`, `insole`. Unknown codes are allowed.
- **Material codes** are the English textile fibre names of Annex I of Regulation (EU) No 1007/2011, lowercase with `_` (`cotton`, `wool`, `polyester`, `polyamide`, `elastane`, `viscose`, `lyocell`, `linen` for flax, ...). More specific codes such as `merino_wool` and `lambswool` remain allowed (they are kinds of `wool`). Non-textile materials (`leather`, `rubber`, `metal`, ...) have no Annex I name and keep their codes.
- <a id="qualifiers"></a>**Qualifiers**: what the fibre is, apart from which fibre, as a list of terms in the order the brand states them: `organic`, `in_conversion` (organic in conversion), `recycled`, `pre_consumer`, `post_consumer` (the source of recycled content), `regenerative`, and any other code (unknown codes are allowed). A fibre can have several (`recycled` + `post_consumer`); a code appears at most once (a node drops repeats, keeping the first). A node returns `[]` when the fibre has none; on write `qualifiers` MAY be left out (= none). New codes are added to the vocabulary without a schema change ([vocabularies.md](vocabularies.md)). Recycled or organic content is never a material code: the 0.1 keys `recycled_<fibre>` and `organic_<fibre>` (`recycled_polyester`, `organic_cotton`) are still accepted on every write path and a node MUST normalise them to the material with that qualifier (first in the list), so a node never returns them. The single `qualifier` member of drafts of 0.3 is likewise accepted on write (as a list of one, with the warning `qualifier_deprecated`; [ingest.md §3.1](ingest.md#31-put--create-or-replace)) and never returned.
- <a id="care"></a>**`care`**: `[{"code": "wash_30", "category": "washing", "symbol": "1_D_30", "name": {"en": "Wash at 30 °C", "nl": "Wassen op 30 °C"}, "text": null}]`, in label order (washing, bleaching, drying, ironing, professional care). `category` is the ISO 3758 symbol group (`washing`, `bleaching`, `drying`, `ironing`, `professional_care`); `symbol` is the symbol code in the GINETEX notation fashion data pools exchange (`1_C_40`, `2_X`, `3_C`, `4_B`, `5_P`), so a consumer can reuse its pictogram mapping, or `null`; `name` is the instruction per language; `text` is the brand's own extra text ("Wash inside out") or `null`. For a code in [`vocabularies/care.json`](../vocabularies/care.json) a node MUST return the vocabulary's category and symbol and SHOULD return its name (same rule as for materials); for another code what it was given, or `null`.
- **`contains_animal_origin`**: `true` when a textile product contains non-textile parts of animal origin (a leather patch on jeans, a fur trim, horn buttons), `false` when it does not, `null` when not stated. When it is `true`, the label of a textile product must carry the words "Contains non-textile parts of animal origin".

#### <a id="footwear"></a>5.9.2 Footwear

**`footwear_materials`** (footwear only, `null` otherwise; `null` too when no part is stated) gives the material of the three parts of a shoe in the four categories of Directive 94/11/EC:

```json
"footwear_materials": { "upper": "leather", "lining_and_sock": "textile", "outer_sole": "other" }
```

Values: `leather`, `coated_leather`, `textile`, `other`; a part that is not stated is `null` (responses always include all three parts). The value is the material that makes up at least 80 % of the surface of the upper and of the lining and sock, and at least 80 % of the volume of the outer sole. Fibre detail for shoes can still go in `materials`.

#### <a id="measurements"></a>5.9.3 Measurements

**`measurements`** on the variant (numbers only; `null` when none are stated; a measurement that is not stated is left out):

| Key | Unit | What |
|---|---|---|
| `height_cm`, `width_cm`, `depth_cm` | cm | outer dimensions, measured as below |
| `weight_kg` | kg | the article itself, without packaging |
| `volume_l`, `volume_expanded_l` | litres | capacity; expanded = with the expansion zip open |
| `handle_drop_cm` | cm | bags: from the top of the handle, held upright, to the top of the body |
| `strap_length_cm` | cm | bags: the shoulder strap as `{"min": 80, "max": 130}` (shortest and longest setting; equal when not adjustable; `min` ≤ `max`) |
| `laptop_max_inch` | inch | the largest laptop (screen diagonal) the laptop compartment takes |
| `heel_height_cm` | cm | footwear: the heel at the back, from the floor |
| `shaft_height_cm` | cm | boots: from the top of the insole at the heel to the top of the shaft |
| `inseam_cm` | cm | trousers: inside leg, from the crotch seam to the hem |

How to measure, so every brand measures the same way:

- **height**: vertical, with the article standing as in normal use; **width**: left to right, seen from the front; **depth**: front to back.
- **Luggage**: the outer dimensions *including* wheels, handles and feet, with the handles retracted (what airlines measure).
- **Bags**: the body *without* handles and strap; the handles go in `handle_drop_cm`, the strap in `strap_length_cm`.

```json
"measurements": { "height_cm": 55, "width_cm": 40, "depth_cm": 20, "weight_kg": 2.6, "volume_l": 36, "volume_expanded_l": 42 }
```

OBX does not store airline rules (they differ per airline and change); a retailer derives "fits as cabin luggage" from the dimensions.

#### <a id="features"></a>5.9.4 Features

**`features`** is an object of typed features (`null` when none are stated; only stated features are present). The keys below form the registry: a node MUST reject (`422 validation_failed`) a registry key with a value outside its type or values. Other keys (pattern `^[a-z][a-z0-9_]{0,63}$`) are allowed and not validated; their values are a string, number, boolean or a list of those. Consumers MUST ignore keys and values they do not know. Everything else stays in the free `attributes`.

| Key | Type | Values | For |
|---|---|---|---|
| `shell` | enum | `hard`, `soft`, `hybrid` | luggage |
| `wheels` | integer | `0`, `2`, `4`, `8` | luggage |
| `lock` | enum | `none`, `combination`, `tsa_combination`, `tsa_key`, `key` | luggage, bags |
| `expandable` | boolean | | luggage, bags (expanded volume in `measurements.volume_expanded_l`) |
| `closure` | enum | `zip`, `magnet`, `flap`, `buckle`, `drawstring`, `button`, `hook_and_loop`, `laces`, `slip_on`, `open` | bags, shoes, apparel |
| `laptop_compartment` | boolean | | bags (size in `measurements.laptop_max_inch`) |
| `water_resistance` | enum | `none`, `water_repellent`, `waterproof` | all |
| `detachable_parts` | list | `shoulder_strap`, `handle`, `lining`, `insole`, `hood`, `belt`, `pouch`, `wheels` | all |
| `adjustable_parts` | list | `shoulder_strap`, `waist`, `hem`, `cuff` | all |
| `fit` | enum | `slim`, `regular`, `relaxed`, `oversized` | apparel |
| `sleeve_length` | enum | `sleeveless`, `short`, `three_quarter`, `long` | apparel |
| `neckline` | enum | `crew`, `v_neck`, `collar`, `hood`, `turtleneck`, `boat`, `scoop` | apparel |

A list has no duplicates; its order carries no meaning. "Removable" is answered once, generically: a removable insole, lining or strap is a value of `detachable_parts`, not a field per product type. New keys and values are added in minor releases.

```json
"features": { "shell": "hard", "wheels": 4, "lock": "tsa_combination", "expandable": true, "closure": "zip" }
```

#### 5.9.5 Colour family and second size

- **`color.family`**: one of `black`, `white`, `grey`, `beige`, `brown`, `red`, `pink`, `orange`, `yellow`, `green`, `blue`, `purple`, `gold`, `silver`, `multicolour`, `transparent`, or `null`. It is for filters, next to the brand's own colour name, and SHOULD be the same for every variant of one colour code.
- **`size_length`**: the second size where one exists, for example the length of jeans (`size` `32`, `size_length` `34`) or the cup of a bra (`size` `75`, `size_length` `B`); `null` otherwise.

#### <a id="certifications"></a>5.9.6 Certifications

**`certifications`** lists the voluntary certifications the brand states (`null` when none are stated):

```json
"certifications": [
  { "scheme": "gots", "licence_number": "CU 123456", "scope": "product" },
  { "scheme": "oeko_tex_standard_100", "licence_number": "21.HUS.12345", "scope": "product" }
]
```

`scheme` is an open vocabulary; RECOMMENDED keys: `gots`, `ocs`, `grs`, `rcs`, `oeko_tex_standard_100`, `oeko_tex_made_in_green`, `bluesign`, `fsc`, `lwg`, `rws`, `rds`. `licence_number` is the number the scheme issued (or `null`). `scope` is `product` (the finished product is certified) or `material` (a material in it is, the product itself is not). The node passes on what the brand states and does not check it; checking a licence is up to the retailer. A certification is not a legal requirement.

#### <a id="legal-basis"></a>5.9.7 Legal basis (EU)

What EU law requires a seller to show, and where OBX carries it. Only the first three rows are mandatory; the rest is voluntary. This table is a pointer, not legal advice.

| Information | EU status | Legal basis | OBX field |
|---|---|---|---|
| Fibre composition of a textile product in %, per component of a multi-component product, with the fibre names of Annex I | **mandatory** on the label, and in the offer before purchase, also when sold online | Regulation (EU) No 1007/2011, Art. 5 and Annex I (names), Art. 9 (multi-fibre), Art. 11 (multi-component), Art. 16(1) (catalogues, prospectuses and online, before purchase) | `materials` |
| "Contains non-textile parts of animal origin" | **mandatory** on the label of a textile product that contains them | Regulation (EU) No 1007/2011, Art. 12 | `contains_animal_origin` |
| Material of the upper, the lining and sock, and the outer sole of footwear (leather, coated leather, textile, other) | **mandatory** on the footwear's label | Directive 94/11/EC (labelling of materials used in the main components of footwear) | `footwear_materials` |
| Care instructions | voluntary in the EU; common practice | none at EU level; symbols per ISO 3758 (GINETEX) | `care` |
| Country of origin | voluntary in the EU | none at EU level | `country_of_origin` |
| Certifications (GOTS, OEKO-TEX, GRS, ...) | voluntary; private schemes with their own rules | the scheme's own rules | `certifications` |
| Digital Product Passport | not yet required for textiles: the delegated act for textiles is planned for Q4 2027 | Regulation (EU) 2024/1781 (ESPR) | `dpp_url` |

Regulation (EU) No 1007/2011 applies to textile products, which include products made of at least 80 % textile fibres by weight. Measurements, features, colour family and the second size are product information without an EU labelling requirement. Imports and the Ingest API warn when a product misses what its label needs (`fibre_composition_missing`, `animal_origin_unknown`, `footwear_materials_missing`, `fibre_percentages_not_100`, and `material_unknown` for a material code outside the vocabulary; [import-format.md rule 10](import-format.md#label-completeness)); a warning never blocks publishing.

### 5.10 Collections

Added by [proposal 0006](proposals/0006-collection-release.md) (draft, target 0.4). A brand can hold a **collection** (a drop) back until it is released, so retailers see it all at once.

- **Membership is per colour, by id.** A collection is a record of one brand with an `external_id` (the key) and a `name` (for people; unique per brand and season, so `Essentials` can return every season). A product and a variant point at a record with `collection_external_id` in the Ingest API; a variant's own value wins over its product's, and every variant of one colour of a product MUST have the same effective value, so a style can have one colour in one drop and another colour in the next. An asset of a colour belongs to that colour's collection (the product's when the product has no variant of the colour); an asset of all colours belongs to none. `Product.collection` stays a free, informative string and never decides membership. A value that names no record, or `null`, holds nothing. Read models carry the released collection as `collection_id` on the product and the variant.
- **Held** (`state: held`): the variants of the held colours and the assets of those colours are not visible (§5.8 rules 4 and 5); a product is not visible when all of its colours are held (a product without variants: when its own collection is held, rule 3). This is stronger than an embargo on an asset (§5.6): an embargoed asset is delivered and may not be shown; a held product is not delivered at all, in no list, lookup, export, rendition or `/changes` `data`, and answers `404 not_found`. A node MUST NOT reveal that a held collection exists to a retailer.
- **Released** (`state: released`): its colours follow the other rules of §5.8.
- **Scheduled release is a MAY.** A node MAY offer `release_at` (capability `collections.scheduled_release`). A node that offers it MUST NOT make a held collection visible before `release_at`, SHOULD within 60 seconds after it and MUST within one hour; `released_at` is then `release_at`, so every node reports the same moment. A node without it refuses a future `release_at` (`422 validation_failed`), so a brand never believes a drop is scheduled when it is not; a `release_at` in the past releases at once on every node.
- **Reading.** With the capability `collections`, `GET /obx/v1/collections` lists the released collections of the visible brands ([Collection](../schemas/Collection.json): `id`, `external_id`, `brand_id`, `name`, `season`, `released_at`, `updated_at`; newest `released_at` first) and `GET /obx/v1/collections/{id}` reads one. A collection of a visible brand is visible when it is released, also before any product is in it.
- **Change feed.** A visible collection has `type: collection` entries ([6.3](#63-ordering-within-one-write)). Releasing writes an `upsert` for the collection, then, per product with a colour in it (products by `external_id`), the entries of what becomes visible: the product when it was hidden, the variants and assets of the released colours; holding writes the `delete` entries in the same order. The collection `upsert` is the signal a consumer (or a buyer notification) can act on; older clients skip the unknown type and still get the products.
- **Not visible to retailers, but to the brand.** How records are created and changed is the node's business ([ingest.md §3.5](ingest.md#35-collections), Node Admin API). A node MAY let brand staff preview held collections in its admin; that preview is never reachable with a retailer's session or client.

### 5.11 Collection documents

Added by [proposal 0009](proposals/0009-collection-documents.md) (draft, target 0.4; builds on 5.10). With the capability `documents` a released collection has documents for retailers: a **linesheet** (every style and colour with its sizes, and prices when the document has them) and a **lookbook** (editorial pages). The document is a PDF; OBX describes it but not its layout.

- `GET /obx/v1/collections/{id}/documents` lists what the caller may read, one [Document](../schemas/Document.json) per `kind`, `language` and `prices` level, with `currency`, `filename`, a `url` and `url_expires_at` as for renditions, and `bytes`, `sha256` and `pages` (each `null` when the node renders on request). Consumers MUST ignore an unknown `kind`. `GET /obx/v1/collections/{id}/documents/{kind}?language=&prices=` returns the bytes.
- **Content follows visibility.** A document MUST show only products, colours and images visible to the caller (§5.8), so two retailers with different grants get different documents. Membership is per colour (5.10): a linesheet lists the colours in its collection, so a style with colours in two collections appears in both, each time with only that collection's colours. A held collection, or one outside the grant, has no documents (`404`).
- **Prices.** OBX carries no prices as data (§1); a document may show them. `prices` is `none` (no prices), `retail` (recommended retail prices) or `wholesale` (the caller's own purchase prices). Wholesale prices are only for **logged-in retailers**: a person of a retailer the brand allows, signed in to the brand's portal (a node with `portal` MAY accept that portal session on these two endpoints). An API client (client credentials, or any token without a signed-in person) never gets them. A node MUST NOT list or serve a `wholesale` document to any other caller (`403 forbidden` for one that asks), MUST serve it with `Cache-Control: private, no-store`, MUST NOT give its signed URL more than 5 minutes, and MUST NOT put one retailer's prices in a document another caller can reach. Without credentials there are no documents at all (`401`).
- **Changes.** When what a document shows changes for reasons other than the products themselves (layout, editorial pages, a new language), the node writes an `upsert` of the collection; a consumer that keeps documents compares `updated_at`.

### 5.12 Product sets

Added by [proposal 0011](proposals/0011-product-sets.md) (draft, target 0.4). With the capability `sets` a brand publishes curated outfits / product sets ([Set](../schemas/Set.json)) pairing two or more visible product colours, and derives `related_gtins` on [Variant](../schemas/Variant.json).

- **Members.** Each member of `Set.members` identifies a paired product colour (`product_id`, `color_code`, 1-based `position`) and carries `gtins`: all normalised GTIN-14 codes of that member's visible variants, so a consumer can match the set against its own catalog by barcode even when it stocks only a subset of sizes.
- **Visibility follows §5.8.** Only members visible to the caller appear in `Set.members`; a set is visible only when its `brand_id` is in the caller's grant and at least two members are visible. A hidden set is omitted from `/sets`, `/changes` and `related_gtins`, and `GET /obx/v1/sets/{id}` answers `404 not_found`.
- **Derived `Variant.related_gtins`.** Optional list of unique normalised GTIN-14 codes of other product colours paired with this variant's colour in visible sets (newest set first, then member `position`, never including this variant's own colour): one representative GTIN-14 per related colour, preferring a visible variant of the same `size` (and `size_length`) when present, else the related colour's first visible GTIN. `null` when the variant belongs to no visible set.
- **Change feed.** Visible sets carry `type: set` entries in `/changes` (after `asset` in a snapshot), with `delete` tombstones when a set disappears or drops below two visible members.

## 6. The change feed

`GET /obx/v1/changes?cursor=<opaque>&limit=<1..500, default 100>` returns a [ChangesPage](../schemas/ChangesPage.json): `changes`, `next_cursor` (always present), `has_more` and `phase`.

Each [Change](../schemas/Change.json) has `seq`, `type` (`brand`, `collection`, `product`, `variant`, `asset`, `set`, `grant`), `op` (`upsert`, `delete`), `id`, `external_id`, `brand_id`, `product_id` (variants and assets), `updated_at`, and on upserts `data`: the **current** representation of the object (products without `variants`/`assets`).

### 6.1 Snapshot, then live
- **Without a cursor** the node starts a **snapshot**: one `upsert` for every object currently visible to the caller, ordered brands, collections, products, variants, assets, sets (by `id` within a type), `phase: "snapshot"`. The node remembers the highest `seq` at the start (the high-water mark).
- When the snapshot is exhausted the feed continues **live** from the high-water mark. Pages never mix phases; the last snapshot page has `has_more: true`, so the first page with `phase: "live"` tells the consumer the snapshot is complete. A consumer MAY then delete local objects from this node that it did not see during the snapshot (mark and sweep). Snapshot entries carry the object's latest `seq`.
- **With a cursor** the node returns entries after it. Entries appear in `seq` order.
- While `has_more` is `true`, request the next page immediately with `next_cursor` ([§2.1](#pagination)). When `has_more` is `false`, poll again later with `next_cursor` (RECOMMENDED no more than once per 60 s, or immediately on a `changes.available` webhook, [§2.2](#notifications)).

### 6.2 What a consumer sees
- Only entries of brands in its grant, and its own `grant` entries.
- `delete` entries (tombstones) for every transition from visible to not visible: deleted, unpublished, a parent hidden, its collection held, rights expired, removed from the grant scope via brand unpublish. Deletes carry no `data`. A consumer MUST ignore deletes for ids it does not know.
- An `upsert` entry whose object is not visible at read time is **omitted** (a later delete entry covers it). So an upsert always carries data of a visible object.
- **At-least-once:** the same object may appear several times; `data` is always current and `updated_at`/`sha256` let consumers be idempotent. Snapshot entries for objects changed during the snapshot may repeat in the live phase.
- Consumers MUST tolerate a child entry (variant, asset) whose parent they have not seen yet.

### 6.3 Ordering within one write
When a single write changes several objects (for example unpublishing a product), the node writes the parent entry first, then the variants (by `external_id`), then the assets (by `color_code`, `null` first, then `position`). [ingest.md](ingest.md#changes) defines exactly which writes produce which entries.

### 6.4 Retention and cursors
- Tombstones MUST be kept at least 90 days (`limits.tombstone_retention_days`). A cursor older than what the node retains yields `410 cursor_expired`: restart without a cursor.
- Nodes MAY compact the log by dropping an entry when a later entry for the same object exists, but only for entries older than 7 days.
- Cursors MUST survive restarts and deploys (no offsets into mutable lists). Snapshot cursors MAY expire after 24 hours (`410 cursor_expired`). A malformed cursor or one from another node is `400 cursor_invalid`. A node that upgrades to a spec version whose object shapes are not compatible with the previous one (0.2 → 0.3) MUST answer every cursor it issued before the upgrade with `410 cursor_expired`, so consumers restart with a snapshot in the new shapes; the discovery document's `spec_version` shows the reason.

### 6.5 Grant changes
A `grant` entry (`data`: the new Grant) with `resync: true` means the visible set changed: the consumer MUST restart without a cursor and sweep. `resync: false` entries are informational (for example scopes changed without affecting visibility).

## 7. Reading objects

| Endpoint | Notes |
|---|---|
| `GET /obx/v1/brands`, `GET /obx/v1/brands/{id}` | visible brands |
| `GET /obx/v1/products?ids=&brand_id=&updated_since=&cursor=&limit=` | ProductDetail, keyset pagination by `id`, `limit` ≤ 100 (default 25). For synchronisation use `/changes`. |
| `GET /obx/v1/products/{id}` | ProductDetail, `ETag`, `If-None-Match` |
| `GET\|POST /obx/v1/products:by-gtin` | GTIN lookup (below) |
| `GET /obx/v1/collections`, `GET /obx/v1/collections/{id}` | released collections (capability `collections`, [5.10](#510-collections)) |
| `GET /obx/v1/sets`, `GET /obx/v1/sets/{id}` | visible product sets / outfits (capability `sets`, [5.12](#512-product-sets)) |
| `GET /obx/v1/assets/{id}` | one Asset (fresh signed URLs) |
| `GET /obx/v1/assets/{id}/renditions/{name}` | bytes (section 5.5) |

**Language.** With the capability `language_selection` every endpoint above that returns brands, products or assets takes `lang` ([§2.3](#language-selection)).

**Pagination.** List endpoints take `limit` and an opaque `cursor` and return `{"items": [...], "next_cursor": "…" | null}`; keep requesting with `cursor=<next_cursor>` until it is `null` ([§2.1](#pagination), with complete loops).

**GTIN lookup.** `POST /obx/v1/products:by-gtin` with `{"gtins": [...]}` (max 2000; more is `400 limit_exceeded`) or `GET ?gtin=a,b,c` (max 100). Each input is trimmed (leading and trailing whitespace) and echoed that way in `input` (`" 2000 200101031"` → `"2000 200101031"`); for matching, inner spaces are then removed; 8, 12, 13 or 14 digits are normalised to GTIN-14 and compared with `Variant.gtin`; check digits are not validated here. Anything else is `invalid`. Duplicate inputs after normalisation are reported once (first occurrence). The [GtinLookupResult](../schemas/GtinLookupResult.json) has one result per distinct input in input order (`matched`, `unmatched`, `invalid`) and every matched product once as ProductDetail.

## 8. Bulk exports (capability `exports`)

`POST /obx/v1/exports` with an [ExportRequest](../schemas/ExportRequest.json) (filter by brands, products, GTINs, `updated_since`; which renditions to include) returns `202` with an [Export](../schemas/Export.json). Poll `GET /obx/v1/exports/{id}` (RECOMMENDED every 10 s) or subscribe to `export.completed`.

A finished export has:
- a **manifest** (`GET /obx/v1/exports/{id}/manifest`, NDJSON of [ExportManifestLine](../schemas/ExportManifestLine.json)): first a `header` line with counts and a `changes_cursor` positioned at the export's snapshot moment (continue incrementally with `/changes` from there), then `brand`, `product`, `variant`, `asset` lines, then `file` lines;
- **parts** (`GET /obx/v1/exports/{id}/parts/{n}`): independent zip files (not a split archive), each ≤ 2 GiB, with entries at `<style_number>/<rendition>/<filename>` (sanitised: no `..`, no absolute paths, `/` as separator).

Exports expire (`expires_at` ≥ 24 h after finishing; afterwards `410 export_expired`). Nodes MAY limit concurrent exports per client (`409 conflict`). `POST /exports` supports `Idempotency-Key` on every node with the `exports` capability: the same key with the same body within 24 hours returns the same export (also while it is still running, instead of `409 conflict`); the same key with a different body is `409 idempotency_key_reused`.

## 9. Webhooks (capability `webhooks`)

Consumers subscribe with `POST /obx/v1/webhooks` (`url`, `events`), list with `GET`, delete with `DELETE /obx/v1/webhooks/{id}` and send a test with `POST /obx/v1/webhooks/{id}/test`. At most 5 subscriptions per client. Events: `changes.available` (`{latest_seq}`), `grant.updated` (`{grant}`), `export.completed` (`{export_id, status}`), `webhook.test` (`{}`).

**Webhooks are a wake-up call, never the source of truth**: always fetch through the API. A `changes.available` event means: read `/changes` from your stored cursor until `has_more` is `false` ([§2.2](#notifications)).

**Delivery.** `POST` of a [WebhookEvent](../schemas/WebhookEvent.json) with headers:
- `OBX-Webhook-Id`: the event id (use it to de-duplicate),
- `OBX-Webhook-Timestamp`: unix seconds,
- `OBX-Webhook-Signature: v1=<hex>` where `hex = HMAC-SHA256(key = secret, message = timestamp + "." + raw_body)`, lowercase hex. The secret (`whsec_…`) is used as UTF-8 bytes including its prefix. During secret rotation the header MAY hold several comma-separated `v1=` values.

Receivers MUST verify the signature with a constant-time comparison and MUST reject timestamps more than 300 s from their clock. They answer 2xx within 10 s; otherwise the node retries with exponential backoff for up to 24 hours and disables the subscription after 3 days of failures. The `url` MUST be https and MUST NOT resolve to a private, loopback or link-local address (`422 unsafe_url`). A test vector is in [`fixtures/examples/webhook-signature-vector.json`](../fixtures/examples/webhook-signature-vector.json).

## 10. Usage events (capability `usage`)

`POST /obx/v1/usage` (`usage:write`) with up to 1000 [UsageEvent](../schemas/UsageEvent.json)s: `asset_id`, `rendition`, `event` (`synced`, `published`, `downloaded`, `removed`), `channel`, `at`, `count`. Answer `202 {"accepted": n}`; unknown asset ids are ignored. Usage events are organisation-level only and MUST NOT contain personal data. The brand sees them in its statistics.

## 11. <a id="errors"></a>Errors

Errors are `application/problem+json` (RFC 9457) [Problem](../schemas/Problem.json) documents with `type` = `https://openbrandexchange.com/errors/<obx_error>`, `title`, `status`, `detail` and the machine-readable `obx_error`. Field errors are listed in `errors[]` with a JSON Pointer (or a CSV locator such as `row:12/gtin`). Clients MUST handle unknown codes by HTTP status.

| `obx_error` | HTTP | Meaning |
|---|---|---|
| `invalid_request` | 400 | malformed request (JSON, NDJSON, multipart, query) |
| `validation_failed` | 422 | body is well-formed but invalid; see `errors[]` |
| `unauthorized` | 401 | no credentials |
| `invalid_token` | 401 | expired or unknown token, or a token from before the client's secret was rotated: get a new token |
| `access_revoked` | 401 | client revoked, retailer blocked or ingest token revoked: stop (never after a secret rotation, [§4.3](#43-grants-revocation)) |
| `insufficient_scope` | 403 | token lacks the scope |
| `forbidden` | 403 | not allowed (role, brand restriction, feature disabled by the brand), or a signed URL that expired or does not match its signature ([§5.5](#55-renditions)) |
| `url_expired` | 403 | a signed URL whose signature is intact but whose expiry has passed; read the object again for a fresh URL ([5.5.1](#551-signed-urls)). Nodes MAY answer `forbidden` instead |
| `not_found` | 404 | does not exist or is not visible to the caller |
| `method_not_allowed` | 405 | method not supported on an existing path (SHOULD; a node MAY answer `404 not_found` instead) |
| `conflict` | 409 | state conflict (not pending, still has children, concurrent job) |
| `precondition_failed` | 412 | `If-Match` did not match |
| `payload_too_large` | 413 | body above the node's limit |
| `unsupported_media_type` | 415 | content type not accepted |
| `rate_limited` | 429 | slow down; see `Retry-After` |
| `limit_exceeded` | 400 | too many items (GTINs, selection, sync zip, batch) |
| `cursor_invalid` | 400 | cursor malformed or from another node |
| `cursor_expired` | 410 | restart `/changes` without a cursor |
| `export_expired` | 410 | export or download job files were deleted |
| `original_not_allowed` | 403 | originals are not available to this caller |
| `invalid_gtin` | 422 | GTIN has a wrong length or check digit |
| `gtin_conflict` | 409 | GTIN already belongs to another variant in this node |
| `position_conflict` | 409 | another asset of this product and colour has this position |
| `checksum_mismatch` | 422 | uploaded bytes do not match the declared sha256 |
| `blob_missing` | 422 | referenced sha256 has not been uploaded |
| `upload_incomplete` | 409 | multipart upload has missing parts |
| `unknown_parent` | 422 | referenced brand or product does not exist |
| `files_missing` | 422 | an import references an image that was not provided |
| `import_invalid` | 422 | import file unreadable (not a CSV/zip, no header, unsafe zip entry) |
| `mass_unpublish_refused` | 409 | mirror import would unpublish more than half of the brand's products |
| `workbook_invalid` | 422 | Excel import (a node feature): the `.xlsx` cannot be read (not a zip, encrypted or `.xls`, no workbook, malformed XML, `DOCTYPE`); [import-format.md §5](import-format.md#excel) |
| `workbook_unsafe` | 422 | Excel import: the workbook has macros, ActiveX, external links or data connections |
| `workbook_sheet_missing` | 422 | Excel import: no visible sheet named `Products`/`Assets` or with the key column in row 1 |
| `workbook_too_large` | 422 | Excel import: a size limit of the workbook (zip bomb, rows, columns) is exceeded |
| `unsafe_url` | 422 | URL resolves to a private/loopback/link-local address or is not https |
| `idempotency_key_reused` | 409 | the `Idempotency-Key` was used before, within 24 hours, with a different request body |
| `csrf_failed` | 403 | admin API: missing or wrong `X-CSRF-Token` |
| `invalid_credentials` | 401 | admin API: wrong e-mail or password |
| `account_blocked` | 403 | admin API: account or retailer blocked |
| `setup_required` | 409/503 | node has not completed first-run setup |
| `setup_completed` | 409 | first-run setup was already done |
| `invite_invalid` | 400 | invite or reset token unknown, used or expired |
| `not_implemented` | 501 | optional capability not offered |
| `internal_error` | 500 | unexpected server error |
| `service_unavailable` | 503 | temporarily unavailable; retry later |

## 12. Rate limits

Nodes SHOULD rate-limit per client and MUST send `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset` (seconds) on rate-limited endpoints; `429` responses carry `Retry-After`. RECOMMENDED defaults: 600 requests/minute per client for API calls, 3000/minute for renditions, 30/minute for the token endpoint, 5/hour per IP for access requests. Clients MUST honour `Retry-After` and SHOULD back off exponentially on 5xx.

## 13. Privacy

Nodes store retailer company data and contact persons. Protocol responses never contain personal data of other retailers. Usage events and download statistics are organisation-level; nodes SHOULD NOT keep IP addresses longer than needed for abuse prevention (RECOMMENDED ≤ 30 days).

## 14. Consuming OBX in five calls

The longer walk-through is [OBX in 10 minutes](quickstart.md).

```sh
HOST=https://brands.maison-noor.example
curl -s $HOST/.well-known/obx | jq .api_base
TOKEN=$(curl -s -u "$CLIENT_ID:$CLIENT_SECRET" -d grant_type=client_credentials $HOST/obx/v1/oauth/token | jq -r .access_token)
curl -s -H "Authorization: Bearer $TOKEN" "$HOST/obx/v1/changes?limit=500"          # snapshot, then keep next_cursor
curl -s -H "Authorization: Bearer $TOKEN" -X POST -H 'Content-Type: application/json' \
     -d '{"gtins":["2000100101025"]}' "$HOST/obx/v1/products:by-gtin"
curl -s -H "Authorization: Bearer $TOKEN" -o front.jpg "$HOST/obx/v1/assets/<id>/renditions/web"
```

See also: [ingest.md](ingest.md), [security.md](security.md), [conformance.md](conformance.md), [versioning.md](versioning.md).
