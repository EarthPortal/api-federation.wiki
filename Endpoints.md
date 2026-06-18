#
                                                                                                                                                                                                        
  **Base URL**: `http://localhost:8080`
                                                                                                                                                                                                                                                                                                                   
   
  ## Available endpoints                                                                                                                                                                                
                  
| Endpoint              | Method | Description                                                                                  |
|-----------------------|--------|----------------------------------------------------------------------------------------------|
| /search               | GET    | Federated concept search across portals — see [Search](Search)                               |
| /search/metadata      | GET    | Federated search inside artefacts metadata — see [Search-metadata](Search-metadata)          |
| /artefacts            | GET    | List of all semantic artefacts across portals — see [Artefacts](Artefacts)                   |
| /artefacts/{id}       | GET    | Information about a single semantic artefact — see [Artefact-by-id](Artefact-by-id)          |

                                                                                                                                                               
                                                                                                                                                                                                        
  ## Global parameters
                                                                                                                                                                                                        
| Parameter        | Description                                                                                          |
|------------------|------------------------------------------------------------------------------------------------------|
| `database`       | Comma-separated list of backends to query (e.g. `earthportal,agroportal`). Use `ontoportal` for all. |
| `targetDbSchema` | Output schema: `ontoportal`, `ols`, `skosmos`, `mod`                                                 |
| `lang`           | Language code forwarded to OntoPortal sources (e.g. `en`, `fr`)                                      |
| `categories`     | Comma-separated list of ontology categories used to filter results                                   |
                                                                                                                        
