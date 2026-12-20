# ADO Roadmap: Automated Printify-to-Etsy Listing Pipeline

- **Parent Epic:** `#2861` — The Chuckle Canvas Process Workflow
- **Area Path:** `DFD Internal Business`
- **Priority:** `2`
- **Tags:** `The Chuckle Canvas; Automation`

---

## Phase 1: Foundation, Schema & Printify Catalog Mapping
*Lock in repo structure, `instructions.json` validation, deterministic semantic SKU generation (`<=32` chars), and Printify Gildan 64000 catalog/variant mapping.*

- [X] **Task 1.1:** Initialize Node.js repo (`tcc-listing-pipeline`), `.env` template, and `_Queue/`, `_Processed/`, `_Failed/` folders.
- [ ] **Task 1.2:** Create `instructions.json` template and `instructions.schema.json` with `ajv` validation (enforcing `seo_brief`, dark/light ink routing, `color_groups`, and `2xl_upcharge_usd`).
- [ ] **Task 1.3:** Build `buildSku()` utility (`[COL]-[SLUG]-[STY]-[CLR]-[SZ]`) and Vitest unit tests (enforcing 32-char max and `<=400` Etsy variant cap).
- [ ] **Task 1.4:** Build Printify catalog sync script to generate `printify_catalog_map.json` (Gildan 64000 `blueprint_id`, `print_provider_id`, color/size `variant_id`s, and front-pocket coordinates ported from `#2954`).

---

## Phase 2: Folder Watcher & Gemini SEO Enrichment
*Detect ready design folders via `_READY` flag, run Stage 0 pre-flight checks, and generate brand-compliant Etsy copy.*

- [ ] **Task 2.1:** Build `chokidar` folder watcher with `_READY` trigger and Stage 0 pre-flight checks (schema validation + verify all referenced print PNGs exist before calling external APIs).
- [ ] **Task 2.2:** Integrate Gemini API for Etsy Title, Master Description (with optional `digital_cross_link_url` hook), and 13 SEO tags (`<=20` chars each).
- [ ] **Task 2.3:** Add Prohibited Words regex filter and `manifest.json` idempotency state tracking so retries never duplicate drafts.

---

## Phase 3: Printify Draft & Semantic SKU Automation
*Programmatically upload print PNGs and create unpublished `Front Only` and `Club Style` Printify drafts with exact semantic SKUs.*

- [ ] **Task 3.1:** Implement Printify image upload client (`POST /v1/uploads/images.json`) for light/dark print PNGs and front-pocket emblem, caching `image_id`s in `manifest.json`.
- [ ] **Task 3.2:** Implement Printify draft product creator (`POST /v1/shops/{id}/products.json`) looping styles, routing dark/light ink PNGs by color group, applying 2XL pricing, assigning semantic SKUs, and saving as unpublished drafts (no `/publish.json` call).
- [ ] **Task 3.3:** Validate both child drafts on a `WorldsOkayestAngler` test drop in Printify (placement, pricing, and exact SKUs).

---

## Phase 4: Etsy API v3 Multi-Variation Draft Automation
*Prerequisite blocker: Register Etsy Developer App early. Automate Etsy draft creation and 2-dropdown SKU inventory mapping.*

- [ ] **Task 4.1:** Register Etsy Open API v3 app and build local OAuth 2.0 PKCE