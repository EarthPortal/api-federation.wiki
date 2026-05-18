This guide explains how to use the EarthPortal federated service to **browse and retrieve semantic artefacts** (ontologies, vocabularies, thesauri) across multiple portals.

The service exposes **two artefact endpoints**, each with a specific purpose:

| Endpoint              | What it returns                                                   | Result type         |
|-----------------------|-------------------------------------------------------------------|---------------------|
| `/artefacts`          | List of every ontology available on one or more portals           | `OntologySubmission`|
| `/artefacts/{id}`     | Detailed metadata of a single ontology, identified by its acronym | `OntologySubmission`|

> **Quick guide:**
> - To list **all ontologies** of one or more portals → use `/artefacts`
> - To get **one specific ontology** by its acronym → use `/artefacts/{id}`

## What this service offers

- Browse the full catalogue of ontologies across portals
- Filter the catalogue by category (e.g. BIODIV, EARTH)
- Retrieve the **full metadata** of any ontology (title, description, version, license, keywords...)
- Look up an ontology by acronym across all portals at once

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

# Part 1 – Listing all ontologies (`/artefacts`)

Use this when you want to **browse the full catalogue** of ontologies hosted on one or more portals, without any search term.

## Quick start

`http://earthportal.eu:8084/api-gateway/artefacts?database=earthportal`

Returns the complete list of ontologies hosted on EarthPortal.

## 1. Choosing portals

`.../artefacts?database=earthportal,agroportal`

Use `database=ontoportal` to list every ontology across all OntoPortal sources.

## 2. Filtering by ontology category

`.../artefacts?database=ontoportal&categories=BIODIV`

Returns every ontology of any portal that has the `BIODIV` category.

## 3. Getting a unified response

`.../artefacts?database=earthportal,ecoportal&targetDbSchema=ontoportal`

## Combined example

`.../artefacts?database=ontoportal&categories=BIODIV&targetDbSchema=ontoportal`

## Summary of parameters

| Parameter        | Description                                               | Example                |
|------------------|-----------------------------------------------------------|------------------------|
| `database`       | Portals to query (required)                               | `earthportal,ecoportal`|
| `categories`     | Filter by ontology category                               | `BIODIV`               |
| `lang`           | Language code forwarded to OntoPortal sources             | `en`, `fr`             |
| `targetDbSchema` | Output format (use `ontoportal` for unified response)     | `ontoportal`           |

## Reading the response

A typical response looks like this:

```json
{
  "totalCount": 42,
  "collection": [
    {
      "acronym": "GEMET",
      "title": "GEneral Multilingual Environmental Thesaurus",
      "description": "GEMET was designed as an indexing, retrieval and control tool...",
      "version": "4.2.3",
      "license": "https://creativecommons.org/licenses/by/4.0/",
      "keywords": ["environment", "thesaurus"],
      "modificationDate": "2024-05-30",
      "categories": ["ENVIRONMENT"],
      "source": "earthportal"
    }
  ]
}
```

## Important fields

| Field              | Meaning                                              |
|--------------------|------------------------------------------------------|
| `acronym`          | Short identifier of the ontology (e.g. `GEMET`)      |
| `title`            | Full name of the ontology                            |
| `description`      | Description of the ontology                          |
| `version`          | Current version                                      |
| `license`          | License of the ontology                              |
| `keywords`         | Keywords describing the ontology                     |
| `modificationDate` | Last modification date                               |
| `categories`       | Categories (domains) of the ontology                 |
| `source`           | Portal where the ontology is hosted                  |

---

# Part 2 – Getting a single ontology (`/artefacts/{id}`)

Use this when you already know the **acronym** of an ontology and you want to retrieve its full metadata.

## Quick start

`http://earthportal.eu:8084/api-gateway/artefacts/GEMET?database=earthportal`

Returns the detailed metadata of the `GEMET` ontology hosted on EarthPortal.

## 1. Choosing the portal

`.../artefacts/AGROVOC?database=agroportal`

Use `database=ontoportal` to look up the acronym across every OntoPortal source — the first portal that resolves the acronym is returned.

## 2. Getting a unified response

`.../artefacts/GEMET?database=earthportal&targetDbSchema=ontoportal`

## Summary of parameters

| Parameter        | Description                                                                  | Example         |
|------------------|------------------------------------------------------------------------------|-----------------|
| `id` (path)      | Acronym of the ontology (required)                                           | `GEMET`         |
| `database`       | Portal(s) to look up the acronym in (required)                               | `earthportal`   |
| `targetDbSchema` | Output format (use `ontoportal` for unified response)                        | `ontoportal`    |

## Reading the response

A single ontology object with the same fields as in `/artefacts`:

```json
{
  "acronym": "GEMET",
  "title": "GEneral Multilingual Environmental Thesaurus",
  "description": "GEMET was designed and developed as an indexing, retrieval and control tool...",
  "version": "4.2.3",
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "keywords": ["environment", "thesaurus"],
  "modificationDate": "2024-05-30",
  "categories": ["ENVIRONMENT"],
  "source": "earthportal"
}
```
