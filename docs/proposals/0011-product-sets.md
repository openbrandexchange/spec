# Proposal 0011: product sets and `related_gtins` (spec 0.4)

Status: **draft** 2026-12-10 · non-breaking (additive), target spec **0.4.0** · open for comments for at least 14 days ([governance](../governance.md#process))

## Why

Brands style their collections as complete outfits (sets / looks): a knit paired with trousers, or a blazer with a blouse and jeans. Retailers want those outfit pairings in two places:

1. **In their shop's "shop the look" / cross-sell widgets and ERP spreadsheets**: a flat list of `related_gtins` per variant so spreadsheets and product imports can link complementary articles without extra API calls.
2. **As structured outfits in retailer software**: distinct named sets with every member's GTINs so a retailer platform (such as Photopilot's supplier sets or a webshop look builder) can mirror the brand's curated outfits automatically and match against whichever sizes the retailer bought.

OBX 0.3 carries products, variants and assets, but no way to express which products were styled together.

Goals:

1. **First-class `Set` objects.** Capability `sets`: `GET /obx/v1/sets`, `GET /obx/v1/sets/{id}`, and `type: set` entries in `/changes` (snapshot after `asset`, plus live upserts and tombstones).
2. **Self-contained matching by GTIN.** Each set member carries `product_id`, `color_code`, `position`, and all normalised GTIN-14 codes of that member's visible variants (`gtins`), so a consumer can match a set against its own catalog even when it only stocks a subset of sizes.
3. **Derived `related_gtins` on `Variant` and in CSV/Excel exports.** One optional field `Variant.related_gtins` (and one optional export column `related_gtins`, `|`-separated) carrying one representative GTIN-14 per related product colour paired with that variant's colour in visible sets (preferring the same size when available, else the related colour's first visible GTIN).
4. **Same visibility rule.** A set only exposes members visible to the caller (§5.8); a set with fewer than two visible members is not visible at all.
5. **Additive.** A 0.3 consumer ignores `type: set` entries, the `sets` capability and the optional `related_gtins` field.

## Decisions

1. **A set pairs product colours, ordered by `position`.** Each member of [Set](../../schemas/Set.json) has `product_id`, `color_code` (matching `Variant.color.code`, or `null` when the whole product is referenced), `gtins` (all normalised GTIN-14s of that member's visible variants, sorted and unique), and 1-based `position`.
2. **Visibility follows §5.8.** A member is included only when its product colour is visible to the caller (brand in grant, published, not in a held collection). A set is visible only when its `brand_id` is in the caller's grant and at least two members are visible; otherwise it is absent from `/sets`, `/changes` snapshot and `related_gtins`, and `GET /sets/{id}` answers `404 not_found`.
3. **Derived `Variant.related_gtins`.** Optional array of unique normalised GTIN-14 codes (or `null` when a variant has no related products from sets). For each distinct related `(product_id, color_code)` paired with this variant's colour in a visible set (newest set first, then member `position`, never including this variant's own `(product_id, color_code)`), the node emits one representative GTIN-14: the related colour's visible variant with the same `size` (and `size_length`) when one exists, otherwise its first visible GTIN.
4. **CSV / Excel portal exports.** Portal article data exports MAY include a `related_gtins` column (or its localised heading in localised sheets) holding the related products' GTINs for that row, separated by `|`. An import ignores the column (like `language_fallbacks`).
5. **Change feed.** New change type `set` (`Change.json`). In a snapshot, `set` entries appear after `asset` so consumers already have the referenced products and variants. When a set changes, loses members below two, or is deleted, the node emits a `set` `upsert` or `delete` and updates affected variants whose `related_gtins` changed.
6. **Language selection.** When `language_selection` (proposal 0010) is active, `Set.name` follows the same `lang` / `Accept-Language` selection and reports fallbacks in `Set.language_fallbacks`.

## Normative text

In this change: [protocol.md §5.12](../protocol.md#512-product-sets), the capability `sets` (§3), §6 (`type: set`, snapshot order), §7 (`GET /obx/v1/sets` and `/sets/{id}`); [import-format.md §1.2](../import-format.md); schemas [Set](../../schemas/Set.json), `related_gtins` on [Variant](../../schemas/Variant.json), [Change](../../schemas/Change.json) (`type: set`), [DiscoveryDocument](../../schemas/DiscoveryDocument.json); [obx-protocol.yaml](../../openapi/obx-protocol.yaml); example [`fixtures/examples/Set.look-01.json`](../../fixtures/examples/Set.look-01.json).

## Conformance

- **P-SET-1** (if `sets`): `GET /obx/v1/sets` and `GET /obx/v1/sets/{id}` return valid [Set](../../schemas/Set.json) objects with at least two visible members; every member's `gtins` are normalised GTIN-14s belonging to visible variants of that `(product_id, color_code)`; a set outside the caller's grant or with fewer than two visible members answers `404 not_found`; `/changes` snapshot includes visible `type: set` entries after `asset`; `Variant.related_gtins` contains only GTIN-14s of other product colours paired in visible sets.

## Compatibility

Additive. A 0.3 consumer skips `type: set` change entries, ignores the `sets` capability and ignores `Variant.related_gtins`. Nodes without sets omit the `sets` capability and never emit `type: set` entries or `related_gtins`.

## Implementations

Photopilot publishes brand studio/AI sets as OBX `Set` objects (capability `sets`) with `Variant.related_gtins` and a `related_gtins` / `Gerelateerde EANs` column in brand-portal CSV and Excel downloads, and its OBX subscriber imports remote `Set` objects as supplier sets for retailers matched by member GTINs.
