# Spring Cloud Config Server - Demo

This is a runnable Spring Boot project that starts a Spring Cloud Config Server on port **8888**.

The server is configured to use this Git URI as the config repository:

`https://github.com/madhan-packiriswamy/spring-cloud-config-server`

## How to run

Requirements:
- Java 17+
- Maven 3.6+

Build and run:
```bash
mvn clean package
mvn spring-boot:run
```

Or run the jar:
```bash
java -jar target/spring-cloud-config-server-demo-0.0.1-SNAPSHOT.jar
```

## Useful endpoints

- Config endpoint (application 'demo', profile 'default'):
  `http://localhost:8888/demo/default`
- Raw properties (application 'application', profile 'default'):
  `http://localhost:8888/application/default/master`
- Actuator health:
  `http://localhost:8888/actuator/health`

## Notes

- If your Git repo is private, provide credentials in `application.yml` (username/password),
  or configure SSH keys / tokens as appropriate.
- `clone-on-start: true` will clone the repo when the server starts so you can see clone errors early.
