This page documents the two artefact endpoints exposed by the gateway:

- **`/artefacts`** — list all ontologies hosted on selected portals
- **`/artefacts/{id}`** — get a single ontology by its acronym

Both endpoints share the same fork additions (deduplication, `pullLocation` support). The differences are noted in their dedicated sections.

## Request

### List all ontologies
`GET /artefacts?database=earthportal,agroportal&targetDbSchema=ontoportal`

### Get one ontology
`GET /artefacts/{id}?database=ontoportal&targetDbSchema=ontoportal`

## Parameters

| Parameter        | Description                                                  | Endpoint              |
|------------------|--------------------------------------------------------------|-----------------------|
| `database`       | Portals to query (required)                                  | both                  |
| `id`       | Acronym of the ontology (required)                           | `/artefacts/{id}`     |
| `categories`     | Filter results by ontology category                          | `/artefacts`          |
| `targetDbSchema` | Output format (`ontoportal`, `ols`, `skosmos`, `mod`)        | both                  |

> Note: `lang=` is **not exposed** in the Swagger of `/artefacts` (hidden by configuration) and is not supported on `/artefacts/{id}`. Ontology metadata is returned in the source's default language.

## Pipeline

### `/artefacts`
fetch artefacts → filter by categories → deduplicate → transform

### `/artefacts/{id}`
fetch from all configured portals → combine all results into one list → deduplicate → adjust single/list → transform

## What this fork adds

Specific changes on top of the upstream service:

- Category filter via `?categories=` on /artefacts
- Ontology deduplication across OntoPortal sources
- `pullLocation` field exposed to support the canonical selection algorithm
- `/artefacts/{id}` rewritten to return both OntoPortal canonical and non-OntoPortal items (instead of just the first)

## Modifications applied on this fork

### 1. Category filter on `/artefacts`
🔗 [`150c75b`](https://github.com/EarthPortal/api-gateway/commit/150c75b) · [`56966b8`](https://github.com/EarthPortal/api-gateway/commit/56966b8) · [`54fa232`](https://github.com/EarthPortal/api-gateway/commit/54fa232)

Adds the `?categories=` query parameter to filter ontology results by category.

`GET /artefacts?database=ontoportal&categories=BIODIV`

The filter reads the **`subject`** field of each item — populated by the gateway from the OntoPortal `ontology->hasDomain` mapping (defined in `ontoportal.yml`). Each entry is a URL like `https://data.agroportal.eu/categories/BIODIV`; the filter does a case-insensitive substring match against the wanted category name.

**Scope:** OntoPortal sources only — non-OntoPortal items pass through unchanged.

### 2. Ontology deduplication across portals
🔗 [`f066a2c`](https://github.com/EarthPortal/api-gateway/commit/f066a2c)

When the same ontology is hosted on multiple OntoPortal sources (e.g., AGROVOC on AgroPortal + EcoPortal + BiodivPortal), the gateway merges them into a **single result** with a `found_in` array listing every portal.

#### Dedup key

Two ontologies are considered the same if they share the same **acronym** (uppercased, read from the `short_form` field).

#### Canonical selection

When several items share the same acronym, the gateway picks one as the **canonical** (its data fills the top-level fields). The choice is based on the `pullLocation` field — a URL stored on each portal indicating where the ontology file was originally pulled from.

**Algorithm**: count how many times each portal name appears in the `pullLocation` URLs of the group. The most-referenced portal wins → its item becomes the canonical. If no portal stands out, the first item in the group is used.

#### `found_in` content

Each entry in `found_in` contains:
- `source_name` : portal name (e.g., `agroportal`)
- `source_url` : ontology URL on that portal
- `iri` : ontology identifier on that portal
- `categories` : ontology categories on that portal

**Scope:** OntoPortal sources only. Non-OntoPortal sources (NVS, OLS, Skosmos…) pass through unchanged.

### 3. `pullLocation` field exposed
🔗 [`9ac2362`](https://github.com/EarthPortal/api-gateway/commit/9ac2362)

The OntoPortal mapping (`ontoportal.yml`) now includes `pullLocation` in the `display=` parameter of the `/submissions` call, and exposes it in the gateway's data model (`SemanticArtefact.pullLocation`). This field is required for the canonical selection algorithm (rule 2 above).

### 4. `/artefacts/{id}` rewritten to support multiple sources
🔗 [`215b9e7`](https://github.com/EarthPortal/api-gateway/commit/215b9e7)

Previously, `/artefacts/{id}` used `findUri()` which picked the **first portal** that returned data and discarded the rest (with a TODO comment in the upstream code: *"update this to merge the results instead of returning only one the first one"*).

The new pipeline:
1. Fetches the acronym from **all configured portals** in parallel
2. Flattens the responses into a single collection
3. Runs the dedup → OntoPortal items are merged into one canonical with `found_in`; non-OntoPortal items pass through
4. `adjustSingleOrList` decides whether the response is a **single object** or a **list**:
   - 1 item in the collection (e.g., only OntoPortal canonical) → `single object`
   - Multiple items (e.g., OntoPortal canonical + an NVS item with the same acronym) → `list`

This means `/artefacts/{id}?database=agroportal,nvs` no longer drops the NVS result — both are returned alongside.

### 5. `database` as a direct parameter
🔗 [`1f129b0`](https://github.com/EarthPortal/api-gateway/commit/1f129b0)

The `database` parameter is now passed as a direct argument to `getArtefacts()` and `getArtefact()`:

```java
getArtefacts(String database, CommonRequestParams params, String collectionId, User currentUser, ApiAccessor accessor)
getArtefact(String database, String id, CommonRequestParams params, ApiAccessor accessor)
```

Previously, the database was set via `CommonRequestParams.setDatabase()`. The new signature makes the contract explicit at the controller level.




