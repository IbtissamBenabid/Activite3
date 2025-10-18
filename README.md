Microservices Activite3 — Billing System (Customers, Inventory, Billing)

This workspace contains a minimal Spring Boot microservices sample for the activity:

- Eureka Discovery Server (port 8761)
- Spring Cloud Config Server (port 8888) with a native config-repo
- Spring Cloud Gateway (port 8080) — static + dynamic routes from Config Server
- Customer Service (port 8081)
- Inventory Service (port 8082)
- Billing Service (port 8083) — uses OpenFeign to call other services

How to build

1. From the project root run a Maven package (tests are skipped here):

```
mvn -DskipTests package
```

How to run (recommended order)

1. Start Eureka (module: eureka-server): mvn spring-boot:run
2. Start Config Server (module: config-server): mvn spring-boot:run
3. Start Gateway (module: gateway): mvn spring-boot:run
4. Start Customer Service (module: customer-service): mvn spring-boot:run
5. Start Inventory Service (module: inventory-service): mvn spring-boot:run
6. Start Billing Service (module: billing-service): mvn spring-boot:run

Quick tests

- Check Eureka UI: http://localhost:8761
- Customer list: http://localhost:8081/customers
- Products list: http://localhost:8082/products
- Gateway routing (static): http://localhost:8080/customers
- Create a bill (billing service will call customer & inventory):

```
# example: customer 1, product 2
Invoke-RestMethod http://localhost:8083/bills/create/1/2
```

Notes

- The Gateway pulls dynamic routes from the Config Server (see `config-server/src/main/resources/config-repo/gateway.yml`).

Feign and service discovery

- Feign clients in `billing-service` were converted to use Eureka service names (for example `@FeignClient(name = "customer-service")`). This requires Eureka to be running and services to register successfully for Feign calls to resolve the service instances.
- Client-side load balancing is enabled by including `spring-cloud-starter-loadbalancer` in the `billing-service` POM.

Gateway dynamic refresh

- The Gateway exposes a convenience endpoint to refresh its routes without restart:

	POST http://localhost:8080/actuator/refresh-routes

- To update routes dynamically:
	1. Edit `config-server/src/main/resources/config-repo/gateway.yml` and update/add routes.
	2. Restart Config Server (or call its refresh endpoint if configured).
	3. Call POST http://localhost:8080/actuator/refresh-routes to force Gateway to reload routes.

Docker Compose

- A `docker-compose.yml` is provided at the project root that builds Docker images for all modules and starts them together. Exposed ports:
	- 8761: Eureka
	- 8888: Config Server
	- 8080: Gateway
	- 8081: Customer
	- 8082: Inventory
	- 8083: Billing

- Before running compose you should build the JARs so the Dockerfiles can copy them (or I can update Dockerfiles to build inside images):

```powershell
mvn -DskipTests package
docker-compose up --build
```

Tests

- A unit test for the billing flow was added at `billing-service/src/test/java/com/example/billingservice/BillingControllerTest.java`. It mocks the Feign clients and verifies the billing endpoint returns composed data and the expected total.
- Run the billing test from the `billing-service` folder:

```powershell
mvn -Dtest=BillingControllerTest test
```

Verification performed

- Built the full project with `mvn -DskipTests package` and the build completed successfully.
- Ran the billing controller unit test — it passed.

Troubleshooting

- If Feign calls fail to resolve services, make sure Eureka is up and the services are registered (check the Eureka UI at http://localhost:8761).
- If docker-compose complains about missing JARs, run `mvn -DskipTests package` first or ask me to update the Dockerfiles so they build artifacts inside the images.

