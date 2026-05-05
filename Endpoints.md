#
                                                                                                                                                                                                        
  **Base URL**: `http://localhost:8080/api-gateway`
                                                                                                                                                                                                        
  The full request/response specification is available via [Swagger](https://terminology.services.base4nfdi.de/api-gateway/swagger-ui/index.html) UI at `/swagger-ui.html`.                                                                                                            
   
  ## Available endpoints                                                                                                                                                                                
                  
  | Endpoint | Description |                                                                                                                                                                            
  |----------|-------------|
  | `/search` | Federated search — see [Search](Search) |
                                                                                                                                                               
                                                                                                                                                                                                        
  ## Global parameters
                                                                                                                                                                                                        
  | Parameter | Description |
  |-----------|-------------|
  | `database` | list of backends to include in the federated search (e.g. earthportal,nvs), Comma-separated  |
  | `targetDbSchema` | Output format: `ontoportal`, `ols`, `skosmos`, `mod` |                                                                                                                           
  | `lang` | Language code (`en`, `fr`, …) — only forwarded when set | 