# Spring Boot Metrics with Prometheus and Grafana

A small Spring Boot application exposing Actuator and Prometheus metrics, with Prometheus scraping the application and Grafana using Prometheus as its default data source.

## Requirements

- Java 17
- Docker Desktop with Docker Compose

## Start the application

In a terminal at the project root, run:

```powershell
.\mvnw.cmd spring-boot:run
```

The application listens on port `8080`. Useful endpoints:

- `http://localhost:8080/logs` — emits a sample application log and returns `Hello World`
- `http://localhost:8080/actuator/health` — application health
- `http://localhost:8080/actuator/prometheus` — Prometheus metrics

## Start Prometheus and Grafana

In a second terminal at the project root, run:

```powershell
docker compose up -d
```

The Compose file starts Prometheus and Grafana. Prometheus reads `prometheus.yaml` and scrapes `host.docker.internal:8080` every three seconds. Keep the Spring Boot application running for the scrape target to be available.

Open:

- Grafana: <http://localhost:3000>
- Prometheus: <http://localhost:9090>

Grafana is provisioned with a default Prometheus data source at `http://prometheus:9090`.

## Grafana login

- **Username:** `admin`
- **Password:** `admin`

These are the default credentials for a fresh Grafana instance. Change the password after signing in.

## Stop the services

```powershell
docker compose down
```
Grafana Dashboard
<img width="1905" height="968" alt="image" src="https://github.com/user-attachments/assets/52662c82-0f47-444e-9d3d-b0de7e6ced61" />
Prometheus Dashboard
<img width="1885" height="956" alt="image" src="https://github.com/user-attachments/assets/5ee11208-00ad-48b6-a814-1dcfbc97d51f" />

