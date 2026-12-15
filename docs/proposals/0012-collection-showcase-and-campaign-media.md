# Proposal 0012: collection showcase metadata and portal polish (spec 0.4)

Status: **draft** 2026-12-15 · non-breaking (additive), target spec **0.4.0** · builds on [proposal 0006](0006-collection-release.md) · open for comments for at least 14 days ([governance](../governance.md#process))

Discussion: to be opened in [Discussions](https://github.com/openbrandexchange/spec/discussions) when this draft is published for comments.

## Why

Retailer portals for fashion and lifestyle brands grow quickly from two or three drops to twenty or more collections across multiple seasons (`SS27`, `AW26`, `SS26`, `AW25`). Today `FacetValue` in `node-admin.yaml` only carries `value`, `label` and `count`. That is enough for a flat checkbox list, but not enough for a visual, scalable retailer portal:

1. **Collection cards and rails need visual context.** A buyer opening a portal wants to recognise a drop immediately from its campaign cover photo and see at a glance whether campaign videos are included, without clicking into every drop one by one.
2. **Large multi-season catalogues need clean grouping.** With 10–30 drops, showing all collections in one long bar wraps onto multiple rows. Knowing each collection's optional `season` and `released_at` lets the portal group drops by season, sort drops in natural numeric order (`Drop 1`, `Drop 2`, …, `Drop 10`), and place tiny draft/unreleased trickle drops after the main drops.
3. **Colour facets and hosted-by attribution already exist in `admin-ui`.** Colour swatches (`hex`) on `FacetValue` and `hosted_by` (`name`, `url`) on `PublicBranding` are already rendered by the shared `admin-ui` as additive fields; putting them in `node-admin.yaml` removes manual type overrides and lets every node generate typed responses directly from OpenAPI.

Goals:

1. **Purely additive.** Every new field on `FacetValue` and `PublicBranding` is optional and nullable. A 0.3 node or a 0.3 client keeps working unchanged.
2. **Consistent portal UX across every OBX hoster.** Any node implementing `node-admin.yaml` can drive editorial collection cards, season grouping, hex colour swatches and subtle hoster attribution in the shared `admin-ui`.

## Decisions

1. **Optional showcase fields on `FacetValue`.** `FacetValue` gains five optional, nullable members:
   - `hex`: `#RGB` or `#RRGGBB` colour swatch for colour facets (from the brand's palette or ERP colour table). Ignored when absent or not a valid hex colour.
   - `cover_url`: resolved HTTP(S) or portal-relative image URL representing a collection (typically a campaign image, video poster or lead article image).
   - `video_count`: non-negative integer count of downloadable campaign/editorial videos attached to that collection.
   - `season`: season code or label (e.g. `SS27`, `AW26`) used by portals to group large numbers of drops without having to guess from the name alone.
   - `released_at`: RFC 3339 timestamp stating when the collection was explicitly released (matching [proposal 0006](0006-collection-release.md)). Portals may treat an explicitly released drop as a primary drop even when it has few articles.
2. **Optional `hosted_by` on `PublicBranding` (and therefore `PortalBranding`).**
   - `HostedBy` has required `name` (string, 1–120 chars) and optional nullable `url` (URI; portals link it only when it starts with `http://` or `https://`).
   - Allows the portal footer to read `Open Brand Exchange · hosted by <name>` while keeping the portal itself 100% neutral to the brand (per the neutral-default rule in [node-admin.md](../node-admin.md#neutral-default)).
3. **Natural drop ordering and season grouping (UI guidance, non-normative for APIs).**
   - Portals receiving collection facets SHOULD order drops within a season in natural numeric order (`SS27 Drop 1` before `SS27 Drop 2` before `SS27 Drop 10`, newest season first), cap a single horizontal collection rail at 6 drops, and offer a season switcher plus an "All collections" picker when a brand has more than 6 drops or multiple seasons.
   - For large filtered downloads (150+ articles without an `updated_since` filter), portals SHOULD offer a one-click "Only new (last 30 days)" zip shortcut using the existing `updated_since` filter field on `DownloadJobInput`.

## Normative text

In this pull request:

- `openapi/node-admin.yaml`: new `HostedBy` schema, optional `hosted_by` member on `PublicBranding`, and optional `hex`, `cover_url`, `video_count`, `season` and `released_at` members on `FacetValue`.
- No changes to the wire protocol (`obx-protocol.yaml`) or Ingest API (`obx-ingest.yaml`); collection campaign media ingest remains an open follow-up building on [proposal 0006](0006-collection-release.md) and [proposal 0009](0009-collection-documents.md).

## Compatibility

100% additive and backward-compatible with spec 0.3.1 and 0.4.0:

- Nodes that do not send `hex`, `cover_url`, `video_count`, `season`, `released_at` or `hosted_by` remain valid; `admin-ui` degrades gracefully to text labels, season inference from collection names, and the plain `Open Brand Exchange` footer.
- Clients that ignore unknown members on `FacetValue` and `PublicBranding` continue to work without changes.
