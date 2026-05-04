# Getting Started

  ## Requirements                                                                                                                                     
   
  - **Java 17+**                                                                                                                                      
  - **Gradle** (wrapper included: `./gradlew`)
  - **Docker** (optional, for full setup)                                                                                                             
   
  ## Run locally                                                                                                                                      
                  
  ### Option 1 — Gradle                                                                                                                               
  ```bash
  git clone https://github.com/EarthPortal/api-gateway.git                                                                                            
  cd api-gateway  
  ./gradlew bootRun
                                                                                                                                                      
  The service will be available at:
  http://localhost:8080/api-gateway                                                                                                                   
                                   
  Option 2 — Docker
                                                                                                                                                      
  docker compose --profile all up --build
                                                                                                                                                      
  First request   

  Try a federated search:                                                                                                                             
  http://localhost:8080/api-gateway/search?query=water&database=earthportal&targetDbSchema=ontoportal
                                                                                                                                                      
  API Keys                                                                                                                                            
   
  Each backend may require an API key. They are configured in src/main/resources/databases.json (see Configuration). 