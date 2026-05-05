**Repository**: [EarthPortal/api-gateway](https://github.com/EarthPortal/api-gateway) (fork of [ts4nfdi/api-gateway](https://github.com/ts4nfdi/api-gateway))                                         
   
  ## What is the API Gateway?                                                                                                                                                                           
                  
  A federation service that exposes a **single API endpoint** to query multiple semantic Terminology Services (TS)  both
-  **OntoPortal-based** (EarthPortal, EcoPortal, AgroPortal, BioDivPortal) and   
-  **non-OntoPortal** (NVS, OLS, Skosmos, JSKOS, MOD, GND).
                                                                                                                                                                                                        
  For installation, deployment, CI/CD, and the general architecture, see the [upstream README](https://github.com/ts4nfdi/api-gateway).                                                                 
   
  ## What this fork adds                                                                                                                                                                                
                  
  Specific changes on top of the upstream service:                                                                                                                                                      
   
  - Mapping fixes for the OntoPortal response format
  - Multi-language support via `?lang=`                                                                                                                                                                 
  - Result deduplication across OntoPortal-based portals
  - Add new feature : Category filter via `?categories=`                                                                                                                                                                  
  - Improved Lucene-based result ranking
  - AstroPortal added as a federated portal                                                                                                                                                             
                                                                                                                                                     
                                                                                                                                                                                                        
  ## Documentation                                                                                                                                                                                      
                  
  - [Endpoints](Endpoints) — endpoints overview and global parameters                                                                                                                                   
  - [Search](Search) — `/search` pipeline and fork-specific features