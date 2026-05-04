
  ## Requirements                                                                                                                                     
   
  - **Java 17+**                                                                                                                                      
  - **Docker**                                                                                                              
   
  ## Run locally                                                                                                                                      
                  
  To set up the API-Gateway, follow these steps:

1. Clone the repository to your local machine: git clone https://github.com/ts4nfdi/api-gateway.git
2. In your command line navigate to the project directory: `cd api-gateway`
3. Run docker-compose to start the API Gateway and its dependencies: `docker compose --profile all up --build` The service will be accessible at http://localhost:8080/api-gateway by default.
4. if you want to stop it `docker compose stop api-gateway-backend`
                                                                                                                                                     