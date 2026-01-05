# Synchronous Microservices Communication Patterns

**Author:** Soufiane Aboualam

This project demonstrates and compares different synchronous communication strategies in a distributed Spring Boot architecture.

## 🏗️ Architecture Overview

The system consists of two core microservices and a discovery server:

1.  **Car Service** (`car-service`, Port 8081)
    -   Acts as the upstream provider.
    -   Simulates processing latency (50ms delay).
    -   Exposes REST endpoints for vehicle data.

2.  **Client Service** (`client-service`, Port 8082)
    -   Consumes the Car Service APIs.
    -   Implements three distinct HTTP clients:
        -   **RestTemplate**: The legacy synchronous client.
        -   **Spring Cloud OpenFeign**: Declarative REST client.
        -   **WebClient**: Modern, non-blocking client (Reactor).

3.  **Service Discovery** (`discovery-service`)
    -   Uses Eureka/Consul for service registration and resolution.

## 🚀 Getting Started

### Prerequisites
-   Java 17
-   Maven
-   Docker (optional)

### Running the Services
Start the components in the following order:

1.  **Discovery Service**:
    ```bash
    cd discovery-service
    mvn spring-boot:run
    ```

2.  **Car Service**:
    ```bash
    cd car-service
    mvn spring-boot:run
    ```

3.  **Client Service**:
    ```bash
    cd client-service
    mvn spring-boot:run
    ```

## 🧪 Benchmark & Observations

| Client Type | Implementation Complexity | Native Blocking | Use Case Recommendation |
| :--- | :--- | :--- | :--- |
| **RestTemplate** | High (Verbose) | Yes | Legacy apps, simple scripts. |
| **Feign** | **Low** (Declarative) | Yes | Standard synchronous microservices. |
| **WebClient** | Medium | No (Reactive) | High-throughput, streaming, non-blocking needs. |

### Resilience Note
In the event of a `car-service` downtime, all clients will fail unless wrapped in a Circuit Breaker (e.g., Resilience4j). Client-side load balancing (Ribbon/LoadBalancer) provides temporary resilience against Discovery Server outages by caching the registry.

---
*Implementation by Soufiane Aboualam.*
