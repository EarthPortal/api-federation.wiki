# EarthPortal API Federation and API Gateway

## Overview

The EarthPortal federation service provides a unified API for querying multiple semantic Terminology Services (TS).

This repository is a fork of [ts4nfdi/api-gateway](https://github.com/ts4nfdi/api-gateway), adapted and deployed for [EarthPortal](https://earthportal.eu/) and the Earth and environmental sciences community.

The service performs federated requests across several terminology sources and returns their results through a common response model.

## Supported sources and backend types

The application supports different types of terminology services.

### OntoPortal-based sources

* EarthPortal
* AgroPortal
* EcoPortal
* BioDivPortal

### External services and non-OntoPortal backends

* NERC Vocabulary Server (NVS)
* Ontology Lookup Service (OLS)
* Skosmos
* JSKOS
* GND

The availability of each source depends on the configuration of the deployed instance.

## Deployment model

The same application is deployed as two separate instances with different backend configurations:

* **API Federation** is dedicated to federation between OntoPortal-based portals.
* **API Gateway** supports broader federation scenarios combining OntoPortal-based portals with external, non-OntoPortal terminology services.

## Deployed instances

### API Federation

**Base URL:**
https://federation.earthportal.eu/

This instance is dedicated to federation between OntoPortal-based portals, including:

* EarthPortal
* AgroPortal
* EcoPortal
* BioDivPortal
* ontoportal-astro

It is intended for use cases in which the queried sources follow the OntoPortal data model.

#### Example

```text
https://federation.earthportal.eu/search?query=temperature&database=earthportal,agroportal&targetDbSchema=ontoportal
```

This request searches for `temperature` in EarthPortal and AgroPortal and returns the results using the OntoPortal response schema.

### API Gateway

**Base URL:**
https://gateway.earthportal.eu/

This instance is intended for federation scenarios combining OntoPortal-based portals with external terminology services.

#### Example

```text
https://gateway.earthportal.eu/search?query=water&database=nerc,earthportal&targetDbSchema=ontoportal
```

This request searches for `water` in the NERC Vocabulary Server and EarthPortal and returns a unified response using the OntoPortal response schema.

## Features

* ****Federated search across multiple sources:**** Query several terminology services in a single request and receive their results in a unified response.

* ****Support for heterogeneous terminology services:**** Combine OntoPortal-based portals with external services such as the NERC Vocabulary Server.

* **** Configurable sources:**** New sources using an already supported backend type can be added or modified through configuration files.

* ****Schema transformation:**** Responses returned by heterogeneous terminology services can be transformed into a common target schema, including an OntoPortal-compatible response format.

* ****Flexible response formats:**** Search results can be returned in JSON or JSON-LD, depending on the requested configuration and endpoint.

* ****Reusable deployment:**** The same codebase can be deployed several times with different source and backend configurations for different use cases.

## Main endpoints

| Endpoint           | Method | Description                                                                 |
| ------------------ | ------ | --------------------------------------------------------------------------- |
| `/search`          | `GET`  | Performs a federated concept search across one or more terminology sources. |
| `/search/metadata` | `GET`  | Searches semantic artefact metadata across one or more sources.             |
| `/artefacts`       | `GET`  | Returns semantic artefacts available across the selected sources.           |
| `/artefacts/{id}`  | `GET`  | Returns information about a specific semantic artefact.                     |

## Documentation

* [Endpoints](https://github.com/EarthPortal/api-federation/wiki/Endpoints) — overview of the available endpoints and global parameters
* [Search Endpoint](https://github.com/EarthPortal/api-federation/wiki/Search-Endpoint) — `/search` processing pipeline and fork-specific features
* [Search Metadata Endpoint](https://github.com/EarthPortal/api-federation/wiki/Search-metadata-Endpoint) — federated search across semantic artefact metadata
* [Artefacts Endpoint](https://github.com/EarthPortal/api-federation/wiki/Artefacts-Endpoint) — retrieval of semantic artefacts
* [Client Guide – Search](https://github.com/EarthPortal/api-federation/wiki/Client-Guide-%E2%80%90-Search) — examples for applications using the search endpoint
* [Client Guide – Artefacts](https://github.com/EarthPortal/api-federation/wiki/Client-Guide-%E2%80%90-Artefacts) — examples for applications using the artefact endpoints

## Repository

* **EarthPortal fork:** [EarthPortal/api-federation](https://github.com/EarthPortal/api-federation)
* **Upstream repository:** [ts4nfdi/api-gateway](https://github.com/ts4nfdi/api-gateway)

For installation, local deployment, CI/CD and the general software architecture, refer to the upstream repository documentation.