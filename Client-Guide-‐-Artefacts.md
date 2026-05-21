This guide explains how to use the EarthPortal federated service to **browse and retrieve semantic artefacts** (ontologies, vocabularies, thesauri) across multiple portals.

The service exposes **two artefact endpoints**, each with a specific purpose:

| Endpoint              | What it returns                                                   | Result type         |
|-----------------------|-------------------------------------------------------------------|---------------------|
| `/artefacts`          | Browse all ontologies available on the selected portals           | `OntologySubmission`|
| `/artefacts/{id}`     | Detailed metadata of a single ontology, identified by its acronym | `OntologySubmission`|

> **Quick guide:**
> - To list **all ontologies** of one or more portals → use `/artefacts`
> - To get **one specific ontology** by its acronym → use `/artefacts/{id}`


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
| `id`             | Acronym of the ontology (required)                                           | `GEMET`         |
| `database`       | Portal(s) to look up the acronym in (required)                               | `earthportal`   |
| `targetDbSchema` | Output format (use `ontoportal` for unified response)                        | `ontoportal`    |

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
| `short_form`   | Acronym of the ontology (e.g. `ENVTHES`)                                |
| `iri`          | Identifier (URI) of the ontology (`@id` in OntoPortal format)           |
| `descriptions` | Description of the ontology (`definition` in OntoPortal format)         |
| `version`      | Current version                                                         |
| `license`      | License of the ontology                                                 |
| `keywords`     | Keywords describing the ontology                                        |
| `modified`     | Last modification date                                                  |
| `source_name`  | Portal where the ontology is hosted (e.g. `ecoportal`)                  |
| `source_url`   | URL of the ontology on that portal's website                            |
| `subject`      | Category URIs from the source (`categories` in OntoPortal format)       |
| `found_in`     | If the ontology is hosted on multiple OntoPortal sources, list of each  |
| `backend_type` | Type of source (`ontoportal`, `nvs`, `ols`, etc.)                       |
