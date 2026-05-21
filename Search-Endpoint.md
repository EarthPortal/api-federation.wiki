The `/search` endpoint performs a federated search across one or more sources.                                                                                                                       
  This page documents the **changes specific to this fork**, applied on top of the upstream behavior.
                                                                                                                                                                                                        
  ## Request      

  GET /search?query=water&database=earthportal,ecoportal&targetDbSchema=ontoportal                                                                                                                      
   
  ## Search parameters                                                                                                                                                                         
                  
  | Parameter | Description |
  |-----------|-------------|
  | `query` | Search term (required) |
  | `database ` | Portals to search (required) |
  | `targetDbSchema ` | Output format | 
  | `categories` | Filter results by ontology category |
  | `lang` | Language code forwarded to OntoPortal sources |                                                                                                                                            
   
  ## Pipeline                                                                                                                                                                                           
                  
  After parallel calls to the backends, the search pipeline runs:                                                                                                                                       
   
flatten (merge results) → enrich categories → deduplicate → filter by categories → rank + normalize score → transform
                  
  ---
## What this fork adds

Specific changes on top of the upstream service:
- Mapping fixes for the OntoPortal response format
- Multi-language support via `?lang=` (4 modes)
- Result deduplication across OntoPortal sources
- Add new feature : Category filter via ?categories=
- Improved Lucene-based result ranking
---
  ## Modifications applied on this fork                                                                                                                                                                 
   
  ### 1. OntoPortal response format fix                                                                                                                                                                 
  🔗 [PR #2](https://github.com/EarthPortal/api-gateway/pull/2)
                                                                                                                                                                                                        
  1. The response from OntoPortal sources was not correctly mapped 
- some fields were missing 
- incorrectly transformed.

So the mapping has been corrected to ensure the federated response aligns with the native OntoPortal `/search` format (`@id`, `@type`, `links`, `@context`).
                                                                                                                                                                                                        
  2. The default page size has also been increased from 50 to **150** results per portal.                                                                                                                  
   
  ---                                                                                                                                                                                                   
                  
  ### 2. Multi-language support                                                                                                                                                                         
  🔗 [PR #4](https://github.com/EarthPortal/api-gateway/pull/4) / [PR #8](https://github.com/EarthPortal/api-gateway/pull/8)
                                                                                                                                                                                                        
  Adds the `?lang=` query parameter with **four modes**:

| Mode             | Example         | Behavior                                                                       |
|------------------|-----------------|--------------------------------------------------------------------------------|
| Not provided     | (no `lang=`)    | Source's default language (usually English)                                    |
| Single language  | `lang=fr`       | Forces the requested language for `prefLabel`, `synonym`, `definition`         |
| Multiple languages | `lang=fr,en`  | Returns a `labelByLang` map containing the requested languages                  |
| All languages    | `lang=all`      | Returns a `labelByLang` map containing **every** language available on the source |

The `@language` field in the JSON-LD `@context` reflects the requested language.


  ---

  ### 3. Result deduplication
  🔗 [PR #5](https://github.com/EarthPortal/api-gateway/pull/5)

  Concepts found in multiple OntoPortal sources are merged into a single result, with a `found_in` array exposing each source.

  - **Dedup key**: `iri + "|" + ontology_acronym (uppercase)`                                                                                                                                           
    → Two concepts are considered the same if they share the same IRI **and** belong to the same ontology.
                                                                                                                                                                                                        
  - **Grouping field**: `found_in`                                                                                                                                                                      
    → The array that lists all the portals where the concept was found.                                                                                                                                 
    - **Multi-portal concepts** → `found_in` contains one entry per portal, each with its own `categories`.                                                                                             
    - **Single-portal concepts** → `found_in` is omitted; `categories` is exposed at the top level.
  - **Scope** : OntoPortal sources only                                                                                                                                                                 
   
  ---                                                                                                                                                                                                   
                  
  ### 4. New backend: AstroPortal                                                                                                                                                                       
  🔗 [PR #7](https://github.com/EarthPortal/api-gateway/pull/7)
                                                                                                                                                                                                        
  Adds **AstroPortal** (`https://data.ontoportal-astro.eu`) as a new OntoPortal source in `databases.json`.                                                                                             
   
  ---                                                                                                                                                                                                   
                  
  ### 5. Category filter
  🔗 [PR #9](https://github.com/EarthPortal/api-gateway/pull/9)

  Adds the `?categories=` query parameter to filter search results by ontology category.                                                                                                                
   
  GET /search?query=water&categories=BIODIV                                                                                                                                                             
                  
  `OntologyCategoryCache` is a simple in-memory cache that links ontology acronyms to their categories for each portal. It loads this data only the first time it’s needed by calling `/ontologies?display=acronym,hasDomain`
                                                                                                                                                                                                        
  **Scope**: OntoPortal sources only.
                                                                                                                                                                                                        
  ---             

  ### 6. Improved result ranking
  🔗 [PR #9](https://github.com/EarthPortal/api-gateway/pull/9)
                                                                                                                                                                                                        
  Fixed a Lucene similarity config issue that caused long labels to outrank short exact matches.                                                                                                        
This fork adds **rule 1** (full phrase at start of label, boost 1000) and sets the boost values for **rules 2 and 3**. Rules 4-8 come from upstream.

Scoring rules (Lucene boosts):

| # | Rule                                                                          | Boost                  | Applies to                                       | Source                |
|---|-------------------------------------------------------------------------------|------------------------|--------------------------------------------------|-----------------------|
| 1 | Exact full phrase at **start of label**                                       | 1000                   | Multi-term queries only (`terms.length > 1`)     | **Fork (added)**      |
| 2 | Exact phrase **anywhere** in the label                                        | 500                    | Multi-term queries only                          | **Fork (boost set)**  |
| 3 | Lowercase phrase **anywhere** in the label                                    | 300                    | Multi-term queries only                          | **Fork (boost set)**  |
| 4 | First term **prefix** at start of label (case-sensitive)                      | 200                    | First term only (matches `plant`, `plants`, ...) | Upstream              |
| 5 | First term **exact** anywhere (case-sensitive)                                | 150                    | First term only                                  | Upstream              |
| 6 | First term **prefix** at start of label (case-insensitive)                    | 50                     | First term only                                  | Upstream              |
| 7 | Each term **exact** anywhere (case-sensitive, degressive)                     | `max(30 − 5·i, 10)`    | Per query term `i` → 30, 25, 20, 15, 10, …       | Upstream              |
| 8 | Each term **exact** anywhere (case-insensitive, degressive)                   | `max(20 − 5·i, 5)`     | Per query term `i` → 20, 15, 10, 5, 5, …         | Upstream              |

Notes:
- Rules 1-3 only apply to **multi-term queries** (when `terms.length > 1`).
- Rules 4-6 only apply to the **first query term**.
- Rules 7-8 apply to **every query term**, with a boost that decreases for later terms.

                                                                                                                                                                                                        
---
                                                                                                                                                                                                        
  ### 7. Restrict OntoPortal-style links to OntoPortal sources
  🔗 [PR](https://github.com/EarthPortal/api-gateway/pulls)
                                                                                                                                                                                                        
  The `OntoPortalTransformer` was generating OntoPortal-style `links` (`self`, `ontology`, `children`, …) for **all** items, including non-OntoPortal ones (OLS, Skosmos, NVS), producing invalid URLs.
 
  A `backend_type` check now restricts link generation to OntoPortal sources only. 

  ---

### 8. Lucene relevance score in the response

Each search result now includes a `score` field, normalized between **0 and 1**:

- The top match gets `score: 1.0`
- Items ranked by Lucene get a value between 0 and 1, proportional to their raw Lucene score
- Items that Lucene didn't match (kept only because OntoPortal returned them via synonyms, IRI, etc.) get `score: 0.0`

The normalization is computed by dividing each raw Lucene score by the highest score in the result set, so the value is comparable within a single response.

The field is exposed in both the default (unified) format and in the OntoPortal-style format (`targetDbSchema=ontoportal`).

**Scope:** `/search` and `/search/metadata`.
