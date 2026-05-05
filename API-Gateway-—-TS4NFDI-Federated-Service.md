                                                                                                                                                      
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
  | [Installation](Installation) | Installation and first run |
