# Endpoints

This page describes the endpoints exposed by the federation service and their global parameters.

The same application is deployed as two instances with different backend configurations. The endpoint paths below are identical on both instances: choose the base URL according to the sources you need to query.

## Base URLs

| Instance | Base URL | Scope |
| --- | --- | --- |
| **API Federation** | `https://federation.earthportal.eu` | Searches across OntoPortal-based portals |
| **API Gateway** | `https://gateway.earthportal.eu` | Searches combining OntoPortal-based portals with external terminology services (e.g. the NVS) |

For local development, the default deployment is available at:

```text
http://localhost:8080/api-gateway
```

## Main endpoints

| Endpoint | Method | Description |
| --- | --- | --- |
| `/search` | `GET` | Federated concept search across one or more terminology sources. See [Search Endpoint](Search-Endpoint). |
| `/search/metadata` | `GET` | Federated search across semantic artefact metadata. See [Search Metadata Endpoint](Search-metadata-Endpoint). |
| `/artefacts` | `GET` | Lists the semantic artefacts available from one or more terminology sources. See [Artefacts Endpoint](Artefacts-Endpoint). |
| `/artefacts/{id}` | `GET` | Returns a single semantic artefact, identified by its acronym. See [Artefacts Endpoint](Artefacts-Endpoint). |

## Common parameters

| Parameter | Description | Supported endpoints |
| --- | --- | --- |
| `query` | Search term. | `/search`, `/search/metadata` |
| `database` | Comma-separated list of sources to query (e.g. `earthportal,agroportal` or `nerc,earthportal`). The special value `ontoportal` queries all OntoPortal-based sources configured in the selected instance. | All endpoints |
| `targetDbSchema` | Target schema used to transform and normalize the response. Supported values: `ontoportal`, `ols`, `skosmos`, `mod`. | All endpoints |
| `lang` | Language of concept labels, synonyms, and definitions. Accepts a single language (`fr`), a list (`fr,en`), or `all`. | `/search` only |
| `categories` | Comma-separated list of ontology categories used to filter results. Applies to OntoPortal-based sources. | `/search`, `/search/metadata`, `/artefacts` |
| `id` | Acronym of the semantic artefact to retrieve. Path parameter, not a query parameter. | `/artefacts/{id}` |

> **Note:** `lang` is not supported by `/search/metadata` or `/artefacts/{id}`. Artefact metadata is returned in the default language provided by each source.

## Examples

**Concept search across OntoPortal-based portals** (Federation instance):

```http
GET https://federation.earthportal.eu/search?query=temperature&database=earthportal,agroportal&targetDbSchema=ontoportal
```

**Concept search across EarthPortal and the NVS** (Gateway instance):

```http
GET https://gateway.earthportal.eu/search?query=water&database=nerc,earthportal&targetDbSchema=ontoportal
```

**Search semantic artefact metadata** across all OntoPortal-based sources:

```http
GET https://federation.earthportal.eu/search/metadata?query=climate&database=ontoportal&targetDbSchema=ontoportal
```

**List the semantic artefacts** available from the NVS and EarthPortal:

```http
GET https://gateway.earthportal.eu/artefacts?database=nerc,earthportal&targetDbSchema=ontoportal
```

**Retrieve a single semantic artefact** by its acronym:

```http
GET https://federation.earthportal.eu/artefacts/AGROVOC?database=ontoportal&targetDbSchema=ontoportal
```

## Interactive documentation

Each instance exposes a Swagger UI for exploring and testing the API:

* API Federation: https://federation.earthportal.eu/swagger-ui/index.html
* API Gateway: https://gateway.earthportal.eu/swagger-ui/index.html