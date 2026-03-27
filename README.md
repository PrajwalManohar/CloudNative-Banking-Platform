# 🏦 CloudNative Banking Platform

**Production-grade microservices banking system built with Spring Boot, Spring Cloud, Docker, and Kubernetes.**

A fully containerized banking platform comprising 3 core domain services, 4 infrastructure services, an event-driven messaging layer, and a complete observability stack — deployed to a cloud Kubernetes cluster with Helm charts, Istio service mesh, and mTLS.

---

## Problem

Monolithic banking applications struggle with independent scaling, fault isolation, and deployment velocity. This platform demonstrates how to decompose a banking domain into loosely coupled microservices with production-ready infrastructure for configuration management, service discovery, resilience, security, and observability.

---

## Architecture

```
                            ┌─────────────────────────────────┐
                            │       Spring Cloud Gateway      │
                            │    (Routing, Rate Limiting,     │
                            │     Auth via Keycloak/OAuth2)   │
                            └──────────┬──────────────────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
              ┌─────▼─────┐    ┌──────▼──────┐    ┌─────▼─────┐
              │  Accounts  │    │    Loans    │    │   Cards   │
              │  Service   │    │   Service   │    │  Service  │
              │ (Port 8080)│    │ (Port 8090) │    │(Port 9000)│
              └─────┬──────┘    └──────┬──────┘    └─────┬─────┘
                    │                  │                  │
              ┌─────▼─────┐    ┌──────▼──────┐    ┌─────▼─────┐
              │ MySQL DB   │    │  MySQL DB   │    │ MySQL DB  │
              │ accountsdb │    │  loansdb    │    │ cardsdb   │
              └────────────┘    └─────────────┘    └───────────┘

  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │ Config Server│  │Eureka Server │  │   Keycloak   │  │Message Service│
  │  (Port 8071) │  │ (Port 8070)  │  │ (Port 8080)  │  │ (Kafka/RMQ)  │
  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘

  ┌────────────────────────────────────────────────────────────────────┐
  │                    Observability Stack                             │
  │   Prometheus  ·  Grafana  ·  Loki (Logs)  ·  Tempo (Traces)      │
  └────────────────────────────────────────────────────────────────────┘
```

---

## Core services

| Service | Description | Port |
|---|---|---|
| **Accounts** | Customer account management — creation, updates, CRUD operations | 8080 |
| **Loans** | Loan products, applications, and lifecycle management | 8090 |
| **Cards** | Credit/debit card issuance, management, and operations | 9000 |

Each service follows domain-driven design principles with its own bounded context and dedicated MySQL database. Services communicate through the API Gateway and share a common customer identifier (mobile number) for cross-service correlation.

---

## Infrastructure services

| Service | Technology | Purpose |
|---|---|---|
| **Config Server** | Spring Cloud Config | Centralized, environment-specific configuration management across all services |
| **Service Discovery** | Spring Cloud Netflix Eureka | Dynamic service registration, discovery, and client-side load balancing |
| **API Gateway** | Spring Cloud Gateway | Request routing, rate limiting, circuit breaking, and cross-cutting concerns |
| **Auth Server** | Keycloak (OAuth2/OIDC) | Authentication, authorization, and token management |
| **Message Service** | Apache Kafka / RabbitMQ | Asynchronous inter-service communication and event-driven patterns |

---

## Cross-cutting concerns

- **Resilience** — Circuit breakers, retry policies, and timeouts using Resilience4j across all service-to-service calls
- **Security** — OAuth2/OIDC authentication via Keycloak, JWT token validation at the gateway, mTLS between services via Istio
- **Configuration** — Externalized config with Spring Cloud Config Server, environment-specific profiles (dev/prod), and Spring Cloud Bus for hot-reload
- **Observability** — Prometheus metrics, Grafana dashboards, Loki for centralized log aggregation, Tempo for distributed tracing with OpenTelemetry
- **API Documentation** — OpenAPI/Swagger specifications for all REST endpoints

---

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot, Spring Cloud |
| Configuration | Spring Cloud Config, Spring Cloud Bus |
| Discovery | Spring Cloud Netflix Eureka |
| Gateway | Spring Cloud Gateway |
| Resilience | Resilience4j (Circuit Breaker, Retry, Rate Limiter) |
| Security | Keycloak, OAuth2, OIDC, JWT |
| Messaging | Apache Kafka, RabbitMQ |
| Database | MySQL (per-service) |
| ORM | Spring Data JPA, Hibernate |
| Monitoring | Prometheus, Grafana |
| Logging | Loki, Logback |
| Tracing | Tempo, OpenTelemetry |
| Containerization | Docker, Docker Compose, Buildpacks, Google Jib |
| Orchestration | Kubernetes, Helm |
| Service Mesh | Istio, mTLS |
| API Docs | SpringDoc, OpenAPI 3.0 |

---

## Project structure

```
CloudNative-Banking-Platform/
├── accounts/               # Accounts microservice
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
├── loans/                  # Loans microservice
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
├── cards/                  # Cards microservice
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
├── configserver/           # Spring Cloud Config Server
├── eurekaserver/           # Eureka Service Discovery
├── gatewayserver/          # Spring Cloud Gateway
├── message/                # Event-driven messaging service
├── docker-compose/
│   ├── default/            # Base compose configuration
│   ├── qa/                 # QA environment
│   └── prod/               # Production environment
├── kubernetes/
│   └── helm/               # Helm charts for K8s deployment
└── README.md
```

---

## Getting started

### Prerequisites

- Java 17+
- Maven 3.8+
- Docker & Docker Compose
- MySQL 8.0
- (Optional) Kubernetes cluster + Helm for cloud deployment

### Run locally with Docker Compose

```bash
# Clone the repository
git clone https://github.com/PrajwalManohar/CloudNative-Banking-Platform.git
cd CloudNative-Banking-Platform

# Start all services
docker compose up -d

# Verify services are running
docker compose ps
```

### Run individual services (development)

```bash
# Start Config Server first (other services depend on it)
cd configserver && mvn spring-boot:run

# Start Eureka Server
cd eurekaserver && mvn spring-boot:run

# Start any core service
cd accounts && mvn spring-boot:run
```

### Deploy to Kubernetes

```bash
# Apply Helm charts
helm install eazybank kubernetes/helm/

# Verify deployments
kubectl get pods
kubectl get services
```

### Start Keycloak (for auth)

```bash
docker run -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:22.0.3 start-dev
```

---

## Key endpoints

| Service | Endpoint | Description |
|---|---|---|
| Accounts | `GET /api/accounts/{mobileNumber}` | Fetch account by mobile number |
| Loans | `GET /api/loans/{mobileNumber}` | Fetch loans for a customer |
| Cards | `GET /api/cards/{mobileNumber}` | Fetch cards for a customer |
| Config Server | `GET /accounts/default` | View accounts config |
| Eureka Dashboard | `http://localhost:8070` | Service registry UI |
| Gateway | `http://localhost:8072` | API Gateway entry point |
| Grafana | `http://localhost:3000` | Observability dashboards |

---

## Deployment environments

The platform supports three deployment modes demonstrating a progressive path from local development to cloud production:

1. **Standalone** — Individual Spring Boot applications for development and debugging
2. **Docker Compose** — Multi-container local environment with environment-specific profiles (default, QA, prod)
3. **Kubernetes** — Cloud-native deployment with Helm charts, Istio service mesh, Ingress controllers, and mTLS

---

## What I built & customized

- Built all 3 core domain services and 4 infrastructure services end-to-end
- Customized Spring Cloud Config profiles and environment-specific configurations
- Integrated the full observability stack — Prometheus, Grafana dashboards, Loki log aggregation, and Tempo distributed tracing
- Deployed the complete platform to a cloud Kubernetes cluster with Helm charts
- Configured Istio service mesh with mTLS for secure inter-service communication
- Implemented Resilience4j patterns (circuit breaker, retry, rate limiter) across service calls

---

## Acknowledgments

This project was built following the [Microservices with Spring, Docker & Kubernetes] course, with custom configurations, cloud deployment, and observability integrations added independently.

---

