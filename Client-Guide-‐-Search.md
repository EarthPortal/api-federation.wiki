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

There are **three modes**, controlled by the `lang=` parameter:

| Mode             | Value example      | What it does                                                                                |
|------------------|--------------------|---------------------------------------------------------------------------------------------|
| Single language  | `lang=fr`          | Returns each label in the requested language only                                           |
| Multiple languages | `lang=fr,en`     | Returns labels in **all** the requested languages, exposed in a `labelByLang` map           |
| All languages    | `lang=all`         | Returns labels in **every** language available on the source, exposed in a `labelByLang` map |

> The language only takes effect on **OntoPortal sources**, and only if the ontology actually has values in the requested language.

### Single-language mode

`.../search?query=water&lang=fr`

The chosen language is reflected in the `@language` field of the JSON-LD `@context`, and the localized values appear in `prefLabel`, `synonym` and `definition`:

```json
{
  "collection": [
    {
      "prefLabel": "eau",
      "synonym": ["H₂O"],
      "definition": ["L'eau est une substance chimique..."],
      "source": "earthportal"
      "@context": { "@language": "fr", "..." },
    }
  ]
}
```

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

The top-level **`label`** field still contains a single string — chosen among the languages of `labelByLang`. The selection follows 4 rules, applied **in order**: the first rule that finds a value wins.

| # | Rule                                                                        | When it applies                                                                                  |
|---|-----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| 1 | Pick the first requested language whose label **contains the search query** | The user is looking for "water" → if one of the requested languages has a label containing "water", use it (most relevant to the user) |
| 2 | Pick the first requested language that has **any** label                    | No language matched the query → fall back to the user's preferred language order               |
| 3 | Pick an untagged literal (label with no language tag)                       | None of the requested languages has a value at all                                              |
| 4 | Pick any non-empty label, whatever its language                             | Last-resort fallback so a label is always returned if one exists                                |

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
| `database`       | Portals to search                                         | `earthportal,ecoportal`|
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

Use this when you want to find an **ontology by its name** (or by its identifier/URL) and retrieve its full metadata (description, version, license, keywords...).

The search matches the **name** of the ontology and its **identifier**. The description, keywords and other metadata fields are **not** searched.

## Quick start

`.../search/metadata?query=plant&database=ontoportal`

This returns every ontology whose metadata matches **"plant"** across all OntoPortal sources.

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
| `database`       | Portals to search                                         | `earthportal,ecoportal`|
| `categories`     | Filter by ontology category                               | `BIODIV`               |
| `targetDbSchema` | Output format (use `ontoportal` for unified response)     | `ontoportal`           |

## Reading the response

A typical response looks like this:

```json
{
  "totalCount": 12,
  "collection": [
    {
      "acronym": "AGROVOC",
      "title": "AGROVOC Multilingual Thesaurus",
      "description": "A controlled vocabulary covering all areas of interest...",
      "version": "2024-09",
      "license": "https://creativecommons.org/licenses/by/4.0/",
      "keywords": ["agriculture", "plant", "food"],
      "modificationDate": "2024-09-12",
      "source": "agroportal"
    }
  ]
}
```

## Important fields

| Field              | Meaning                                              |
|--------------------|------------------------------------------------------|
| `acronym`          | Short identifier of the ontology (e.g. `AGROVOC`)    |
| `title`            | Full name of the ontology                            |
| `description`      | Description of the ontology                          |
| `version`          | Current version                                      |
| `license`          | License of the ontology                              |
| `keywords`         | Keywords describing the ontology                     |
| `modificationDate` | Last modification date                               |
| `source`           | Portal where the ontology is hosted                  |

---

# Part 2 – Searching for Ontologies (`/search/metadata`)

Use this when you want to find an **ontology by its name** and retrieve their full metadata (description, version, license, keywords...).
The search matches the **name** of the ontology and its **identifier**. The description, keywords and other metadata fields are **not** searched


## Quick start

`.../search/metadata?query=plant&database=ontoportal`

This returns every ontology whose metadata matches **"plant"** across all OntoPortal sources.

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
| `database`       | Portals to search                                         | `earthportal,ecoportal`|
| `categories`     | Filter by ontology category                               | `BIODIV`               |
| `targetDbSchema` | Output format (use `ontoportal` for unified response)     | `ontoportal`           |

## Reading the response

A typical response looks like this:

```json
{
  "totalCount": 12,
  "collection": [
    {
      "acronym": "AGROVOC",
      "title": "AGROVOC Multilingual Thesaurus",
      "description": "A controlled vocabulary covering all areas of interest...",
      "version": "2024-09",
      "license": "https://creativecommons.org/licenses/by/4.0/",
      "keywords": ["agriculture", "plant", "food"],
      "modificationDate": "2024-09-12",
      "source": "agroportal"
    }
  ]
}
```

## Important fields

| Field              | Meaning                                              |
|--------------------|------------------------------------------------------|
| `acronym`          | Short identifier of the ontology (e.g. `AGROVOC`)    |
| `title`            | Full name of the ontology                            |
| `description`      | Description of the ontology                          |
| `version`          | Current version                                      |
| `license`          | License of the ontology                              |
| `keywords`         | Keywords describing the ontology                     |
| `modificationDate` | Last modification date                               |
| `source`           | Portal where the ontology is hosted                  |
