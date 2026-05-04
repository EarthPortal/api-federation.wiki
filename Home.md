# API Gateway — TS4NFDI Federated Service
                                                                                                                                                      
  The **API Gateway** is a federation service that exposes a **single search endpoint** across multiple semantic portals — both **OntoPortal-based**  
  (EarthPortal, EcoPortal, AgroPortal, BioDivPortal) and **non-OntoPortal** sources (NVS, OLS, Skosmos, JSKOS, MOD, GND).                             
                                                                                                                                                      
  It dispatches user queries in parallel to all configured portals, then merges, deduplicates, ranks, and returns a unified response.                 
   
  ## Quick navigation                                                                                                                                 
                  
  - 🚀 **[Getting Started](Getting-Started)** — install and run the project                                                                           
  - 🏗️**[Architecture](Architecture)** — how the gateway works internally
  - 🔌 **[Endpoints](Endpoints)** — list of available API endpoints                                                                                   
  - 🔗 **[Backends](Backends)** — supported backend types                                                                                             
  - 🌟 **[Features](Features)** — language, dedup, categories, ranking                                                                                
  - ⚙️ **[Configuration](Configuration)** — databases.json and runtime config                                                                         
  - ➕ **[Adding a New Backend](Adding-a-New-Backend)** — how to extend                                                                                
  - 🛠 **[Development Guide](Development-Guide)** — for contributors                                                                                  
                                                                                                                                                      
  ## Use cases                                                                                                                                        
                  
  - **PNDB** — search across EcoPortal + BioDivPortal                                                                                                 
  - **ODATIS / Geonetwork** — search across EarthPortal + NVS
  - General federated search across the OntoPortal ecosystem