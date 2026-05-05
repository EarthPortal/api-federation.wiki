   
  ## What is the API Gateway?                                                                                                                                                                           
                  
  A federation service that exposes a **single API endpoint** to query multiple semantic Terminology Services (TS) :
-  **OntoPortal sources** (EarthPortal, EcoPortal, AgroPortal, BioDivPortal) and   
-  **non-OntoPortal sources** (NVS, OLS, Skosmos, JSKOS, MOD, GND).
                                                                                                                                                                                                        
  For installation, deployment, CI/CD, and the general architecture, see the [upstream README](https://github.com/ts4nfdi/api-gateway).                                                                 

##  Service URL
http://earthportal.eu:8084/api-gateway/search?query=temperature&database=earthportal,agroportal&targetDbSchema=ontoportal   

## Repository
 [EarthPortal/api-gateway](https://github.com/EarthPortal/api-gateway) (fork of [ts4nfdi/api-gateway](https://github.com/ts4nfdi/api-gateway))                                         


## Features                                                                                                                                                                                
                  
   1. **Federated search across multiple sources :** Query multiple portals in a single request and receive a unified response. Sources include OntoPortal and non-OntoPortal services
   2. **Configurable backends :** New portals or backend types can be added through configuration files only (no code changes required)                                                                                       
                                                                                                                                                                                                     
  ## Documentation                                                                                                                                                                                      
                  
  - [Endpoints](Endpoints) — endpoints overview and global parameters                                                                                                                                   
  - [Search](Search) — `/search` pipeline and fork-specific features
- Client Guide