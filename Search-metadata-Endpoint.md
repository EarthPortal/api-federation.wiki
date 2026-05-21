The `/search/metadata` endpoint performs a federated search across one or more sources, looking for **ontology submissions** (artefact-level metadata) whose `label` or `iri` contains the query.
This page documents the changes specific to this fork, applied on top of the upstream behavior.

## Request

`GET /search/metadata?query=plant&database=earthportal,ecoportal&targetDbSchema=ontoportal`

## Search parameters

| Parameter        | Description                                  |
|------------------|----------------------------------------------|
| `query`          | Search term (required)                       |
| `database`       | Portals to search (required)                 |
| `targetDbSchema` | Output format                                |
| `categories`     | Filter results by ontology category          |

> Note: `lang=` is **not supported** on `/search/metadata`. Ontology metadata is returned in the source's default language.

## Pipeline

After parallel calls to the backends, the pipeline runs:

fetch artefacts → filter by query (label/iri) → filter by categories → deduplicate → rank + normalize score → transform

## What this fork adds

Specific changes on top of the upstream service:

- Category filter via `?categories=`
- Ontology deduplication across OntoPortal sources (with most-referred canonical selection)
- Lucene re-ranking + relevance score (normalized 0–1) in every result

## Modifications applied on this fork

### 1. Category filter
🔗 [`150c75b`](https://github.com/EarthPortal/api-gateway/commit/150c75b) · [`56966b8`](https://github.com/EarthPortal/api-gateway/commit/56966b8) · [`54fa232`](https://github.com/EarthPortal/api-gateway/commit/54fa232)

Adds the `?categories=` query parameter to filter ontology results by category.

`GET /search/metadata?query=plant&categories=BIODIV`

The filter reads the **`subject`** field of each item — populated by the gateway from the OntoPortal `ontology->hasDomain` mapping (defined in `ontoportal.yml`). Each entry is a URL like `https://data.agroportal.eu/categories/BIODIV`,
the filter does a substring match against the wanted category name.


**Scope:** OntoPortal sources only — non-OntoPortal items pass through unchanged.

### 2. Ontology deduplication across portals
🔗 [`f066a2c`](https://github.com/EarthPortal/api-gateway/commit/f066a2c) · [`7b6818f`](https://github.com/EarthPortal/api-gateway/commit/7b6818f)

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
- `iri` :  ontology identifier on that portal
- `categories` : ontology categories on that portal

**Scope:** OntoPortal sources only.

### 3. Lucene re-ranking and relevance score
🔗 [`67bf72a`](https://github.com/EarthPortal/api-gateway/commit/67bf72a) · [`3f234b1c`](https://github.com/EarthPortal/api-gateway/commit/3f234b1c) · [`aa58990`](https://github.com/EarthPortal/api-gateway/commit/aa58990)

After dedup and filtering, results are re-ranked locally by Lucene to surface the most relevant ontologies first (based on `label` matching).

Each result includes a `score` field, **normalized between 0 and 1**:
- The top match gets `1.0`
- Other ranked items get a proportional value
- Items kept by `filterOutByQuery` but not matched by Lucene (e.g., matched only via `iri` or via stem variations) get `0.0`

The normalization divides each raw Lucene score by the maximum score in the result set.

The boost rules are the same as `/search` (see [Search](Search#6-improved-result-ranking)).

**Note:** The Lucene index only looks at the `label` field. Ontologies that match the query only on their `iri` (or via OntoPortal's own stem/substring matching on description) will appear in the response but with `score: 0`.

### 4. `pullLocation` field exposed
🔗 [`9ac2362`](https://github.com/EarthPortal/api-gateway/commit/9ac2362)

The OntoPortal mapping (`ontoportal.yml`) now includes `pullLocation` in the `display=` parameter of the `/submissions` call, and exposes it in the gateway's data model (`SemanticArtefact.pullLocation`). This field is required for the canonical selection algorithm (rule above).

### 5. `database` as a direct parameter
🔗 [`1f129b0`](https://github.com/EarthPortal/api-gateway/commit/1f129b0)

The `database` parameter is now passed as a direct argument to `searchMetadata()`:

```java
searchMetadata(String database, String query, CommonRequestParams params, ApiAccessor accessor)
```

Previously, the database was set via `CommonRequestParams.setDatabase()`. The new signature makes the contract explicit at the controller level.

