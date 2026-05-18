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

Add `lang=` followed by the language code:

`.../search?query=water&lang=fr`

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
