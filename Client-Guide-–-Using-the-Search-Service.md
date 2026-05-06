This guide explains how to use the EarthPortal federated search service to find **concepts and ontologies** across multiple semantic portals in a single request.
                                                                                                                                                                                                                                                             
The service exposes **three search endpoints**, each with a specific purpose:                                                                                                                                                                                                                                         
                                                                                                                                                                                                                                                                                                                          
  | Endpoint | What it searches | Returns | Result type |                                                                                                                                                                                                                                                                 
  |----------|------------------|---------|-------------|
  | `/search` | Concepts/terms in the content of ontologies | List of matching concepts | `owl:Class` |                                                                                                                                                                                                                   
  | `/search/content` | Same as `/search`, same behavior, different URL | Same as `/search` | `owl:Class` |                                                                                                                                                                                                              
  | `/search/metadata` | Ontologies whose name contains the query | List of ontology submissions — each ontology with its detailed metadata (description, version, license, keywords, modification, etc.) | `OntologySubmission` |                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                                          

  > **Quick guide**:
  > - To find **concepts** (terms) → use `/search` or `/search/content`
  > - To find **metadata of ontologies** (vocabularies) → use `/search/metadata`
  ## What this search service offers

  - Search concepts across multiple semantic portals  
  - Avoid duplicate results automatically  
  - Filter results by category (e.g. BIODIV, EARTH)  
  - Search in different languages
  - Ranks results by relevance using Lucene scoring — exact matches come first, then partial matches
  - Search **ontologies by name** with their full metadata (`/search/metadata`)
                   
# Part 1 – Searching for Concepts (`/search`)
                                                                                                                                      
  ## Quick start                                                                                                                                      
                  
  The simplest search:                                                                                                                                
   
  https://services.earthportal.eu/api-gateway/search?query=water                                                                                      
                  
  This searches for **"water"** across the default portals and returns matching concepts.
                                                                                                                                                      
  ## 1. Choosing portals
                                                                                                                                                      
  Use the `database` parameter to specify which portals to search:                                                                                    
   
  **.../search?query=water&database=earthportal,ecoportal**                                                                                               
                  
  ### Available portals                                                                                                                               
                  
  | Name | Description |
  |------|-------------|
  | `earthportal` | Earth sciences and environment |
  | `ecoportal` | Ecology and biodiversity |                                                                                                          
  | `agroportal` | Agriculture, food, fisheries |
  | `biodivportal` | Biodiversity |                                                                                                                   
  | `astroportal` | Astronomy |                                                                                                                       
  | `lovportal` | Linked Open Vocabularies |                                                                                                          
                                                                                                        
                                                                                                                                                      
  ## 2. Getting a unified response                                                                                                                       
                                                                                                                                                      
  When searching across multiple portals, add `targetDbSchema=ontoportal` to receive results in the OntoPortal format:                                  
   
  **.../search?query=water&database=earthportal,ecoportal&targetDbSchema=ontoportal**                                                                     
                  
  ## 3. Searching in a specific language                                                                                                                 
                                                                                                                                                      
  Add `lang=` followed by the language code:
                                                                                                                                                      
  **.../search?query=water&lang=fr**

  ## 4. Filtering by ontology category
                                                                                                                                                      
Filter results by topic (e.g. BIODIV, EARTH) using the categories parameter `categories=`:
                                                                                                                                                      
**.../search?query=water&categories=BIODIV**
                  
  ## Combined example

  Search for "water" across EarthPortal and EcoPortal, in French, filtered by the BIODIV category, with a unified response:                           
   
  **.../search?query=water&database=earthportal,ecoportal&lang=fr&categories=BIODIV&targetDbSchema=ontoportal**  

  ## Summary of parameters                                                                                                                               
                  
 | Parameter        | Description                                               | Example               |
|------------------|-----------------------------------------------------------|------------------------|
| query            | Search term (required)                                    | water                  |
| database         | Portals to search                                         | earthportal,ecoportal  |
| lang             | Language code                                             | en, fr                 |
| categories       | Filter by ontology category                               | BIODIV                 |
| targetDbSchema   | Output format (use ontoportal for unified response)       | ontoportal             |                                        
                  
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
          { "portal": "ecoportal", "ui_link": "..." }                                                                                                 
        ]
      }                                                                                                                                               
    ]             
  }
```
##   Important fields

  | Field      | Meaning                                                                 |
|------------|-------------------------------------------------------------------------|
| prefLabel  | The main name of the concept                                            |
| definition | The concept's definition                                                |
| synonym    | Alternative names                                                       |
| @id        | The unique identifier (URI)                                             |
| source     | The portal where the concept was found                                  |
| categories | The categories (domains) of the ontology                                |
| found_in   | If the concept exists in multiple portals, the list of all sources      |                                                            
     
##  Duplicate handling

If the same concept exists in multiple portals, it appears only once in the results.

The `found_in` field lists all portals where the concept was found.

# Part 2 – Searching for Ontologies (`/search/metadata`)

Use this when you want to find **ontologies (vocabularies) by name** and retrieve their full metadata (description, version, license...)

## Example
  .../search/metadata?query=plant&database=ontoportal                                                                                                                                                                                                                                                                      
                  
  ## Available parameters
  | Parameter | Description |                                                                                                                          
  |---|---|                                                                                                                                            
  | `query` | Search term (required) |
  | `database` | Portals to search |                                                                                                                   
  | `targetDbSchema` | Output format |