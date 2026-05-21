This guide explains how to use the EarthPortal federated search service to find **concepts and ontologies** across multiple semantic portals in a single request.

The service exposes **two search endpoints**, each with a specific purpose:

| Endpoint              | What it searches                                                                  | Returns                                              | Result type         |
|-----------------------|-----------------------------------------------------------------------------------|------------------------------------------------------|---------------------|
| `/search`             | Concepts/terms in the content of ontologies                                       | List of matching concepts                            | `owl:Class`         |
| `/search/metadata`    | Ontologies whose **name** or **identifier** contains the query                                       | List of ontology submissions with full metadata      | `OntologySubmission`|

> **Quick guide:**
> - To find **concepts** (terms) → use `/search`
> - To find **metadata of ontologies** by its name → use `/search/metadata`

## What this search service offers

- Search concepts across multiple semantic portals
- Avoid duplicate results automatically
- Filter results by category (e.g. BIODIV, EARTH)
- Search in different languages
- Rank results by relevance using Lucene scoring — exact matches come first, then partial matches
- Search **ontologies by name** with their full metadata (`/search/metadata`)

## Available portals

Used as values for the `database` parameter on every endpoint:

| Name                | Description                              |
|---------------------|------------------------------------------|
| `earthportal`       | Earth sciences and environment           |
| `ecoportal`         | Ecology                                  |
| `agroportal`        | Agriculture, nutrition and environment   |
| `biodivportal`      | Biodiversity                             |
| `ontoportal-astro`  | Astronomy                                |
| `lovportal`         | Linked Open Vocabularies                 |

> Use `database=ontoportal` to query **all** OntoPortal sources at once.

---

# Part 1 – Searching for Concepts (`/search`)

## Quick start

The simplest search:

`http://earthportal.eu:8084/api-gateway/search?query=water`

This searches for **"water"** across the default portals and returns matching concepts.

## 1. Choosing portals

Use the `database` parameter to specify which portals to search:

`.../search?query=water&database=earthportal,ecoportal`

## 2. Getting a unified response

When searching across multiple portals, add `targetDbSchema=ontoportal` to receive results in the OntoPortal format:

`.../search?query=water&database=earthportal,ecoportal&targetDbSchema=ontoportal`

## 3. Searching in a specific language
The `/search` endpoint is **multilingual**: you can ask the OntoPortal sources to return labels, synonyms and definitions in a given language.

There are **four modes**, controlled by the `lang=` parameter:

| Mode             | Value example      | What it does                                                                                |
|------------------|--------------------|---------------------------------------------------------------------------------------------|
| No lang specified | param not provided   | Returns labels in the source's default language (usually English)                           | 
| Single language  | `lang=fr`          | Returns each label in the requested language only                                           |
| Multiple languages | `lang=fr,en`     | Returns labels in **all** the requested languages, exposed in a `labelByLang` map           |
| All languages    | `lang=all`         | Returns labels in **every** language available on the source, exposed in a `labelByLang` map |

> The language only takes effect on **OntoPortal sources**, and only if the ontology actually has values in the requested language.


### Multi-language mode (`fr,en` or `all`)

`.../search?query=water&lang=fr,en`

In this mode, each result exposes a **`labelByLang`** map that lists the label of the concept in every requested language:

```json
"labelByLang": {
  "fr": "eau",
  "en": "water",
  "de": "Wasser"
}
```

The top-level **`label`** field still contains a single string — chosen among the languages of `labelByLang`. The selection follows 4 rules, applied **in order**.

| # | Rule                                                                        | When it applies                                                                                  |
|---|---------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | Picks the label of the language that **contains your search query**                   | You: `query=water&lang=fr,en` <br> Data: `{fr: "eau", en: "water", de: "Wasser"}` <br> → **Result: `"water"`** (English wins, contains "water")                  |
| 2 | If no language contains your query, picks your **first preferred language**           | You: `query=plant&lang=fr,en` <br> Data: `{fr: "eau", en: "water", de: "Wasser"}` <br> → **Result: `"eau"`** (French, your first choice in `lang=fr,en`)         |
| 3 | If your requested languages have **no label**, picks a **label with no language attached** | You: `query=plant&lang=fr,en` <br> Data: `{ja: "水", de: "Wasser", "": "generic"}` <br> → **Result: `"generic"`** (the untagged one)                          |
| 4 | If nothing else works, picks **any available label**                                  | You: `query=plant&lang=fr,en` <br> Data: `{ja: "水"}` <br> → **Result: `"水"`** (only Japanese exists, last resort)                                              |

### Scenario: with `query=water&lang=fr,en`

Take a concept with:

```json
"labelByLang": { "fr": "eau", "en": "water", "de": "Wasser" }
```

- Rule 1 — first requested language whose label contains `"water"`:
  - `fr` → `"eau"` → does **not** contain `"water"` → skip
  - `en` → `"water"` → **contains** `"water"` → ✅ pick `"water"`

→ The result will have:

```json
{
  "label": "water",
  "labelByLang": { "fr": "eau", "en": "water", "de": "Wasser" }
}
```

### Scenario: with `query=plant&lang=fr,en`

Same data: `{ "fr": "eau", "en": "water", "de": "Wasser" }`

- Rule 1 — no requested language has a label containing `"plant"` → skip
- Rule 2 — first requested language with any value:
    - `fr` → `"eau"` → ✅ pick `"eau"`

→ Result has `"label": "eau"` (French first because `fr` was listed first in `lang=fr,en`).

> When `lang=` is not provided or a **single** language is provided (`lang=fr`), the `labelByLang` field is **omitted** from the response.


## 4. Filtering by ontology category

Filter results by topic (e.g. BIODIV, EARTH) using the `categories=` parameter:

`.../search?query=water&categories=BIODIV`

## Combined example

Search for "water" across EarthPortal and EcoPortal, in French, filtered by the BIODIV category, with a unified response:

`.../search?query=water&database=earthportal,ecoportal&lang=fr&categories=BIODIV&targetDbSchema=ontoportal`

## Summary of parameters

| Parameter        | Description                                               | Example                |
|------------------|-----------------------------------------------------------|------------------------|
| `query`          | Search term (required)                                    | `water`                |
| `database`       | Portals to search (required)                              | `earthportal,ecoportal`|
| `lang`           | Language code                                             | `en`, `fr`             |
| `categories`     | Filter by ontology category                               | `BIODIV`               |
| `targetDbSchema` | Output format (use `ontoportal` for unified response)     | `ontoportal`           |

## Reading the response

A typical response looks like this:

```json
{
  "totalCount": 248,
  "collection": [
    {
      "prefLabel": "water",
      "definition": ["Water is a chemical substance..."],
      "synonym": ["H2O", "Water"],
      "@id": "http://purl.obolibrary.org/obo/CHEBI_15377",
      "source": "earthportal",
      "categories": ["ENVIRONMENT", "BIODIV"],
      "found_in": [
        { "portal": "earthportal", "ui_link": "..." },
        { "portal": "ecoportal",   "ui_link": "..." }
      ]
    }
  ]
}
```

## Important fields

| Field        | Meaning                                                                 |
|--------------|-------------------------------------------------------------------------|
| `prefLabel`  | The main name of the concept                                            |
| `definition` | The concept's definition                                                |
| `synonym`    | Alternative names                                                       |
| `@id`        | The unique identifier (URI)                                             |
| `source`     | The portal where the concept was found                                  |
| `categories` | The categories (domains) of the ontology                                |
| `found_in`   | If the concept exists in multiple portals, the list of all sources      |

## Duplicate handling

When the **same concept** is hosted on **several different OntoPortal sources**, it is returned **only once** in the results, with a `found_in` field listing every portal where it was found.

Two results from two different portals are considered to be the **same concept** when they share:

1. **the same identifier (URI)** — e.g. `http://purl.obolibrary.org/obo/CHEBI_15377`
2. **AND the same ontology** — e.g. both belong to `CHEBI`

Example of a merged result:

```json
"found_in": [
  { "portal": "earthportal", "ui_link": "...", "categories": ["ENVIRONMENT"] },
  { "portal": "ecoportal",   "ui_link": "...", "categories": ["BIODIV"] }
]
```

If the concept is found in **only one** portal, the `found_in` field is omitted and `categories` stays at the top level of the result.

---

# Part 2 – Searching for Ontologies (`/search/metadata`)
 Use this when you want to find an ontology and get its full metadata (description, version, license, keywords...).

 The search matches your query against two fields only of the response:
 - **label** — the name of the ontology (e.g., "Environmental Thesaurus")
 - **iri** — the unique identifier of the ontology, a link that usually contains the ontology's acronym

 It returns a match if your query word appears in either of them. Description, keywords and other fields are not searched.

## Quick start

`.../search/metadata?query=plant&database=ontoportal`

This returns every ontology whose `label` or `iri` contains "plant" across all OntoPortal sources.

## 1. Choosing portals

`.../search/metadata?query=plant&database=earthportal,agroportal`

## 2. Filtering by ontology category

`.../search/metadata?query=plant&categories=BIODIV`

## 3. Getting a unified response

`.../search/metadata?query=plant&database=earthportal,ecoportal&targetDbSchema=ontoportal`

## Combined example

`.../search/metadata?query=plant&database=earthportal,ecoportal&categories=BIODIV&targetDbSchema=ontoportal`


## Summary of parameters

| Parameter        | Description                                               | Example                |
|------------------|-----------------------------------------------------------|------------------------|
| `query`          | Search term (required)                                    | `plant`                |
| `database`       | Portals to search (required)                              | `earthportal,ecoportal`|
| `categories`     | Filter by ontology category                               | `BIODIV`               |
| `targetDbSchema` | Output format (use `ontoportal` for unified response)     | `ontoportal`           |


  ## Deduplication across portals

  When the same ontology is hosted on **several OntoPortal sources** (e.g., AGROVOC exists on both AgroPortal and BiodivPortal), the gateway merges
  them into a **single result** to avoid duplicates.
  
  ### How a duplicate is detected
  
  Two ontologies are considered the same if they share the **same acronym** . For example:
  - `AGROVOC` on AgroPortal
  - `AGROVOC` on BiodivPortal
  - `AGROVOC` on EarthPortal

  → All three are merged into **one** result.
  
  ### Which one is returned?

  The gateway picks a **canonical** (the representative ontology that fills the top-level fields of the result). The choice is based on the `pullLocation` field — a URL stored on each portal that shows where the ontology file was originally taken from.
  
>**Example**: If EcoPortal's pullLocation is https://data.agroportal.lirmm.fr/..., it means EcoPortal downloaded its copy from AgroPortal. So AgroPortal is treated as the original source, and its version of the ontology becomes the canonical.

 If no portal stands out as the original source, the gateway uses the first one it found.
  
  ### The `found_in` field

  The merged result includes a `found_in` array that lists **every portal** where the ontology was found, including the canonical one. Each entry
  contains:
  
  - `source_name` — the portal name (e.g., `agroportal`)
  - `source_url` — the ontology's URL on that portal
  - `iri` — the ontology identifier on that portal
  - `categories` — the ontology's categories on that portal (each portal can use different category names)

  ### Example

  For ENVTHES, you get **one** result with:
  
  ```json
  "label": "Environmental Thesaurus",
  "source_name": "ecoportal",          // ← canonical wins
  "found_in": [
    { "source_name": "earthportal",   ... },
    { "source_name": "ecoportal",     ... },   // ← also listed
    { "source_name": "biodivportal",  ... }
  ]
  ```
  **Scope**

  Dedup applies only to OntoPortal sources. Non-OntoPortal sources (NVS, OLS, Skosmos…) are returned as-is, even if they contain the same ontology.


## Reading the response

A typical response looks like this:

```json
{
  "label": "Environmental Thesaurus",
  "short_form": "ENVTHES",
  "iri": "https://vocabs.lter-europe.net/EnvThes/",
  "descriptions": [
    "EnvThes compiles a set of terms in order to describe in a harmonised way data resulting from observations and measurements of ecosystem processes..."
  ],
  "version": "5.0.16",
  "created": "2025-11-06T18:00:11.000+00:00",
  "modified": "2025-06-22T00:00:00.000+00:00",
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "keywords": ["Environmental science", "Ecology", "Observable properties"],
  "subject": ["https://data.ecoportal.lifewatch.eu/categories/ENV"],
  "language": ["http://lexvo.org/id/iso639-3/eng"],
  "creator": ["Johannes Peterseil", "Barbara Magagna", "Ulf Grandin", "..."],
  "publisher": ["info@ceh.ac.uk"],
  "source_name": "ecoportal",
  "source_url": "http://ecoportal.lifewatch.eu/ontologies/ENVTHES",
  "score": 1.0,
  "found_in": [
    {
      "source_name": "earthportal",
      "source_url": "http://earthportal.eu/ontologies/ENVTHES",
      "iri": "http://vocabs.lter-europe.net/EnvThes/",
      "categories": ["https://data.earthportal.eu/categories/ENV"]
    },
    {
      "source_name": "ecoportal",
      "source_url": "http://ecoportal.lifewatch.eu/ontologies/ENVTHES",
      "iri": "https://vocabs.lter-europe.net/EnvThes/",
      "categories": ["https://data.ecoportal.lifewatch.eu/categories/ENV"]
    },
    {
      "source_name": "biodivportal",
      "source_url": "http://biodivportal.gfbio.org/ontologies/ENVTHES",
      "iri": "http://vocabs.lter-europe.net/EnvThes/",
      "categories": [
        "https://data.biodivportal.gfbio.org/categories/ENV",
        "https://data.biodivportal.gfbio.org/categories/OBS"
      ]
    }
  ]
}
```

## Important fields


| Field          | Meaning                                                                 |
|----------------|-------------------------------------------------------------------------|
| `label`        | Full name of the ontology (`prefLabel` in OntoPortal format)            |
| `short_form`   | Acronym of the ontology (e.g. `AGROVOC`)                                |
| `iri`          | Identifier (URI) of the ontology (`@id` in OntoPortal format)           |
| `descriptions` | Description of the ontology (`definition` in OntoPortal format)         |
| `version`      | Current version                                                         |
| `license`      | License of the ontology                                                 |
| `keywords`     | Keywords describing the ontology                                        |
| `modified`     | Last modification date                                                  |
| `source_name`  | Portal where the ontology is hosted (e.g. `agroportal`)                 |
| `source_url`   | URL of the ontology on that portal's website                            |
| `subject`      | Category URIs from the source (`categories` in OntoPortal format)       |
| `score`        | Relevance score (between 0 and 1, 1 = best match)                       |
| `found_in`     | If the ontology is hosted on multiple OntoPortal sources, list of each  |
| `backend_type` | Type of source (`ontoportal`, `nvs`, `ols`, etc.)                       |

