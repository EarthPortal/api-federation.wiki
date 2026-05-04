                                                                                                                                                      
  The **API Gateway** is a federation service that exposes a **single search endpoint** across multiple semantic portals — both **OntoPortal-based**  
  (EarthPortal, EcoPortal, AgroPortal, BioDivPortal) and **non-OntoPortal** sources (NVS, OLS, Skosmos, JSKOS, MOD, GND).                             
                                                                                                                                                      
  It dispatches user queries in parallel to all configured portals, then merges, deduplicates, ranks, and returns a unified response.                 
                                                                                  
                                                                                                                                                      
  ## Use cases for EarthPortal                                                                                                                                       
                  
  - **PNDB** — search across EcoPortal + BioDivPortal                                                                                                 
  - **ODATIS / Geonetwork** — search across EarthPortal + NVS
  - General federated search across the OntoPortal ecosystem
 
## Repository

  [EarthPortal/api-gateway](https://github.com/EarthPortal/api-gateway) (fork of [ts4nfdi/api-gateway](https://github.com/ts4nfdi/api-gateway))                                                                                                                                              

  ## Documentation                                                                                                                                    
   
  | Section | Description |                                                                                                                           
  |---------|-------------|
  | [Getting Started](Getting-Started) | Installation and first run |
  | [Architecture](Architecture) | System design and request lifecycle |                                                                              
  | [Endpoints](Endpoints) | Public API reference |                                                                                                   
  | [Backends](Backends) | Supported backend types |                                                                                                  
  | [Features](Features) | Cross-cutting capabilities |                                                                                               
  | [Configuration](Configuration) | Runtime configuration reference |
  | [Adding a New Backend](Adding-a-New-Backend) | Extension guide |                                                                                  
  | [Development Guide](Development-Guide) | Build, test, contribute |