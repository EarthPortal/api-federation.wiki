The `/search` endpoint performs a federated search across one or more sources.                                                                                                                       
  This page documents the **fork-specific changes** applied on top of the upstream behavior.
                                                                                                                                                                                                        
  ## Request      

  GET /search?query=water&database=earthportal,ecoportal&targetDbSchema=ontoportal                                                                                                                      
   
  ## Search-specific parameters                                                                                                                                                                         
                  
  | Parameter | Description |
  |-----------|-------------|
  | `query` | Search term (required) |
  | `categories` | Filter results by ontology category |
  | `lang` | Language code forwarded to OntoPortal sources |                                                                                                                                            
   
  ## Pipeline                                                                                                                                                                                           
                  
  After parallel calls to the backends, the search pipeline runs:                                                                                                                                       
   
  flatten (merge results) → enrich categories → deduplicate → filter by categories → re-rank → transform                                                                                                                
                  
  ---
## What this fork adds

Specific changes on top of the upstream service:
- Mapping fixes for the OntoPortal response format
- Multi-language support via ?lang=
- Result deduplication across OntoPortal sources
- Add new feature : Category filter via ?categories=
- Improved Lucene-based result ranking
- AstroPortal added as a federated portal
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
                                                                                                                                                                                                        
  Adds the `?lang=` query parameter, forwarded to OntoPortal sources only when explicitly set.                                                                                                          
                                                                                                                                                                                                        
  GET /search?query=water&database=earthportal&lang=fr                                                                                                                                                  
                  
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
                  
  A lazy in-memory cache (`OntologyCategoryCache`) maintains a per-portal mapping `ontology_acronym → categories`, populated on first access via `/ontologies?display=acronym,hasDomain`.
                                                                                                                                                                                                        
  **Scope**: OntoPortal sources only.
                                                                                                                                                                                                        
  ---             

  ### 6. Improved result ranking
  🔗 [PR #9](https://github.com/EarthPortal/api-gateway/pull/9)
                                                                                                                                                                                                        
  Fixed a Lucene similarity config issue that caused long labels to outrank short exact matches.                                                                                                        
                                                                                                                                                                                                        
  The default Lucene `BM25Similarity` (`b=0.75`) is now used, so length normalization is active and short focused labels rank higher.                                                                   
                  
  #### Scoring rules (Lucene boosts)                                                                                                                                                                    
                  
  | Rule | Boost |                                                                                                                                                                                      
  |------|-------|
  | Exact full phrase at start of label | 1000 |
  | Exact phrase anywhere | 500 |
  | Lowercase phrase anywhere | 300 |
  | Single term at start of label | 200 |                                                                                                                                                               
  | Single term anywhere | 150 |
  | Lowercase prefix at start | 50 |                                                                                                                                                                    
  | Individual term match | 30 (decreasing) |
                                                                                                                                                                                                        
  ---
                                                                                                                                                                                                        
  ### 7. Restrict OntoPortal-style links to OntoPortal sources
  🔗 [PR (in progress)](https://github.com/EarthPortal/api-gateway/pulls)
                                                                                                                                                                                                        
  The `OntoPortalTransformer` was generating OntoPortal-style `links` (`self`, `ontology`, `children`, …) for **all** items, including non-OntoPortal ones (OLS, Skosmos, NVS), producing invalid URLs. 
  A `backend_type` check now restricts link generation to OntoPortal sources only. 