# System Architecture

## Overview

The Food Order & Delivery System follows a **microservice-based architecture**, where each business domain is encapsulated as an independent service running in its own Docker container. Services are registered with **Eureka Server** for service discovery and are accessed through a unified **Spring Cloud Gateway** (API Gateway). Asynchronous communication is supported via **RabbitMQ** as the message broker.

This architecture promotes:
- **Loose coupling** between services
- **Independent deployment** and scaling
- **Fault isolation** across domains
- **Dynamic service discovery** via Eureka
- **Centralized routing** via API Gateway
- **Event-driven communication** via the Saga pattern
- **Resilience** via Circuit Breaker, Timeout, and Retry patterns

---

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                               │
│                                                                     │
│    ┌──────────────────────────────────────────────────────────┐     │
│    │          React 19 Frontend (Vite + Tailwind CSS)         │     │
│    │            Port: 5173 / Nginx (Production)               │     │
│    └──────────────────────┬───────────────────────────────────┘     │
│                           │  /api/*                                 │
└───────────────────────────┼─────────────────────────────────────────┘
                            │
┌───────────────────────────┼─────────────────────────────────────────┐
│                  API GATEWAY LAYER                                  │
│                           │                                         │
│    ┌──────────────────────▼───────────────────────────────────┐     │
│    │      Spring Cloud Gateway (api-gateway, Port: 8080)      │     │
│    │                                                          │     │
│    │  Route: /api/auth/**        → lb://user-service          │     │
│    │  Route: /api/users/**       → lb://user-service          │     │
│    │  Route: /api/restaurants/** → lb://restaurant-service    │     │
│    │  Route: /api/orders/**      → lb://order-service         │     │
│    │  Route: /api/payments/**    → lb://payment-service       │     │
│    │  Route: /api/deliveries/**  → lb://delivery-service      │     │
│    └──────────┬──────────────────────────────┬────────────────┘     │
│               │  Service Discovery (lb://)    │                     │
└───────────────┼──────────────────────────────┼──────────────────────┘
                │                              │
┌───────────────┼──────────────────────────────┼──────────────────────┐
│          SERVICE DISCOVERY LAYER             │                      │
│               │                              │                      │
│    ┌──────────▼──────────────────────────────▼────────────────┐     │
│    │          Eureka Server (Port: 8761)                      │     │
│    │          All services register here                      │     │
│    └──────────┬──────────────────────────────┬────────────────┘     │
│               │                              │                      │
└───────────────┼──────────────────────────────┼──────────────────────┘
                │                              │
┌───────────────┼──────────────────────────────┼──────────────────────┐
│          MICROSERVICES LAYER                                        │
│               │                              │                      │
│  ┌────────────▼──────┐  ┌───────────────┐  ┌▼───────────────┐       │
│  │  User Service     │  │  Restaurant   │  │ Order Service  │       │
│  │  Port: 8081       │  │  Service      │  │ Port: 8083     │       │
│  │                   │  │  Port: 8082   │  │                │       │
│  └───────────────────┘  └───────────────┘  └────────────────┘       │
│                                                                     │
│  ┌───────────────────┐  ┌───────────────┐  ┌────────────────┐       │
│  │ Payment Service   │  │  Delivery     │  │ Notification   │       │
│  │ Port: 8084        │  │  Service      │  │ Service        │       │
│  │                   │  │  Port: 8085   │  │ Port: 8086     │       │
│  └────────┬──────────┘  └───────┬───────┘  └────────────────┘       │
│           │                     │                                   │
└───────────┼─────────────────────┼───────────────────────────────────┘
            │                     │
┌───────────┼─────────────────────┼────────────────────────────────────┐
│      DATA & MESSAGING LAYER     │                                    │
│           │                     │                                    │
│    ┌──────▼──────┐       ┌──────▼──────┐                             │
│    │ PostgreSQL  │       │  RabbitMQ   │                             │
│    │ Port: 5432  │       │ Port: 5672  │                             │
│    │             │       │ Mgmt: 15672 │                             │
│    └─────────────┘       └─────────────┘                             │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Service Decomposition

The system is decomposed into the following microservices, each deployed as an independent Docker container:

### Infrastructure Services

| Service | Port | Responsibility |
|:--------|:-----|:---------------|
| **Eureka Server** | 8761 | Service registry and discovery; all microservices register here on startup |
| **API Gateway** | 8080 | Centralized entry point; routes requests to services via Eureka load balancing (`lb://`); handles CORS |

### Business Services

| Service | Port | Responsibility | Key Entities |
|:--------|:-----|:---------------|:-------------|
| **User Service** | 8081 | Registration, login, JWT authentication, user profile management | User, Role, Address |
| **Restaurant Service** | 8082 | Restaurant CRUD, menu management, availability control | Restaurant, Menu, MenuItem |
| **Order Service** | 8083 | Order creation, status tracking, order lifecycle management | Order, OrderItem, OrderStatus |
| **Payment Service** | 8084 | Payment processing, refund handling, transaction records | Payment, Transaction |
| **Delivery Service** | 8085 | Driver assignment, real-time location tracking, delivery status | Delivery, Driver, DeliveryStatus |
| **Notification Service** | 8086 | Push notifications, email/SMS alerts for order updates (internal only, not exposed via Gateway) | Notification, NotificationType |

---

## Communication Patterns

### Service Discovery (Eureka)
All microservices register with the Eureka Server on startup. The API Gateway uses Eureka to resolve service instances dynamically via `lb://` (load-balanced) URIs, enabling:
- Automatic service registration and deregistration
- Client-side load balancing
- No hardcoded service URLs

### Synchronous (REST API via Gateway)
All external requests flow through the API Gateway:
```
Frontend → Nginx (/api proxy) → API Gateway (8080) → lb://target-service → Service Instance
```

### API Gateway Routing

| Path Pattern | Target Service |
|:-------------|:---------------|
| `/api/auth/**` | `lb://user-service` |
| `/api/users/**` | `lb://user-service` |
| `/api/restaurants/**` | `lb://restaurant-service` |
| `/api/orders/**` | `lb://order-service` |
| `/api/payments/**` | `lb://payment-service` |
| `/api/deliveries/**` | `lb://delivery-service` |

### Asynchronous (RabbitMQ)
RabbitMQ is provisioned as infrastructure for event-driven, eventually-consistent operations:
- Order placement → Payment processing → Restaurant notification
- Delivery status updates → Order status sync
- Notification triggers

```
Order Placed ──► [RabbitMQ] ──► Payment Service
                    │
                    ├──► Restaurant Service (Notify new order)
                    │
                    └──► Notification Service (Confirm to user)
```

---

## Saga Pattern for Distributed Transactions

The system employs the **Choreography-based Saga** pattern (via RabbitMQ) to maintain data consistency across services without distributed locks or a central orchestrator. Each service reacts to events and publishes its own events; no service calls another directly for state changes.

### RabbitMQ Exchange & Routing Keys

All events are published to the `cs4135.exchange` topic exchange:

| Routing Key | Published By | Consumed By |
|:------------|:-------------|:------------|
| `order.created` | Order Service | Payment, Delivery, Notification |
| `payment.completed` | Payment Service | Order (ACL), Notification |
| `payment.failed` | Payment Service | Order (ACL), Notification |
| `delivery.updated` | Delivery Service | Order (ACL), Notification |

### Order Lifecycle Saga

```
1. Customer places order
      └─► Order Service: Order created (PENDING) → publishes order.created
               │
               ├─► Payment Service: processes payment
               │       ├── Success → publishes payment.completed
               │       │       └─► Order ACL: Order → CONFIRMED
               │       └── Failure → publishes payment.failed
               │               └─► Order ACL: Order → CANCELLED
               │
               └─► Delivery Service: creates delivery record
                       └─► Assigns driver → publishes delivery.updated (ASSIGNED)
                               └─► Driver picks up → publishes delivery.updated (PICKED_UP)
                                       └─► Order ACL: Order → DELIVERING
                                               └─► Driver delivers → publishes delivery.updated (DELIVERED)
                                                       └─► Order ACL: Order → DELIVERED
```

### Resilience: Message Queue Durability

Because services communicate via RabbitMQ queues, if a service is temporarily unavailable, messages remain in the queue and are processed on recovery — no messages are lost.

```
1. Stop payment-service container
2. Place a new order → Order created (PENDING)
3. order.created message queued in RabbitMQ
4. Restart payment-service → Message consumed; payment processed normally
```

### Compensating Transactions

| Step Failure | Compensation Action |
|:-------------|:-------------------|
| Payment fails | Order ACL cancels order (`payment.failed` → `OrderCancelled`) |
| Delivery cancelled | Notify customer; driver reassignment if possible |
| Delivery unavailable | Order stays `CONFIRMED`; retried when a driver becomes available |

---

## Resilience Patterns

### Circuit Breaker (Resilience4j)

The API Gateway applies Resilience4j circuit breaker filters to protect against downstream service failures. If a service exceeds the failure threshold, the circuit opens and requests are routed to a fallback endpoint.

```yaml
# API Gateway route with Circuit Breaker
- id: order-service
  uri: lb://order-service
  predicates:
    - Path=/api/orders/**
  filters:
    - name: CircuitBreaker
      args:
        name: orderServiceCircuitBreaker
        fallbackUri: forward:/fallback/orders
```

**Resilience4j Configuration:**

```yaml
resilience4j:
  circuitbreaker:
    instances:
      orderServiceCircuitBreaker:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

The `FallbackController` returns a `503 Service Unavailable` with a user-friendly message when the circuit is open.

### Timeout

Spring Cloud Gateway applies global timeout settings to prevent hanging connections:

```yaml
spring:
  cloud:
    gateway:
      httpclient:
        connect-timeout: 3000
        response-timeout: 10s
```

### Retry

Retry logic is configured for transient failures on read operations:

```yaml
resilience4j:
  retry:
    instances:
      orderServiceRetry:
        maxAttempts: 3
        waitDuration: 500ms
        retryExceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
```

---

## Data Architecture

### Database Strategy
Each service logically owns its data within a shared PostgreSQL instance (single-database approach for simplicity in this academic project). All database-backed services connect to the same PostgreSQL instance (`cs4135db`) with `spring.jpa.hibernate.ddl-auto: update` for automatic schema management.

| Owner Service | Key Tables |
|:-------------|:-----------|
| User Service | users, roles, addresses |
| Restaurant Service | restaurants, menus, menu_items |
| Order Service | orders, order_items |
| Payment Service | payments, transactions |
| Delivery Service | deliveries, drivers |

> **Note:** Notification Service does not use a database.

### Entity Relationship Overview

```
User ──< Order >── Restaurant
           │
      OrderItem ──> MenuItem
           │
        Payment
           │
       Delivery ──> Driver
```

---

## Infrastructure & Deployment

### Technology Stack

| Layer | Technology | Version |
|:------|:-----------|:--------|
| Frontend | React + Vite + Tailwind CSS | React 19, Vite 7, Tailwind 3.4 |
| API Gateway | Spring Cloud Gateway | Spring Boot (Java 21) |
| Backend Services | Spring Boot | Java 21 |
| Service Discovery | Netflix Eureka | Spring Cloud |
| Build Tool | Maven | Multi-module project |
| Database | PostgreSQL | 15 |
| Message Broker | RabbitMQ | 3  |
| Containerization | Docker + Docker Compose | Multi-stage builds |

### Docker Compose Services

| Service | Image / Build | Port(s) | Purpose |
|:--------|:-------------|:--------|:--------|
| `eureka-server` | Custom (Dockerfile) | 8761 | Service discovery registry |
| `api-gateway` | Custom (Dockerfile) | 8080 | Centralized API routing & CORS |
| `user-service` | Custom (Dockerfile) | (internal) | User management & authentication |
| `restaurant-service` | Custom (Dockerfile) | (internal) | Restaurant & menu management |
| `order-service` | Custom (Dockerfile) | (internal) | Order lifecycle management |
| `payment-service` | Custom (Dockerfile) | (internal) | Payment processing |
| `delivery-service` | Custom (Dockerfile) | (internal) | Delivery & driver management |
| `notification-service` | Custom (Dockerfile) | (internal) | Notification dispatch |
| `frontend` | Custom (Dockerfile) | 5173 | React SPA via Nginx |
| `postgres` | postgres:15-alpine | 5432 | Relational database |
| `rabbitmq` | rabbitmq:3-management-alpine | 5672 / 15672 | Message broker |

### Docker Build Strategy
All backend services use identical multi-stage Dockerfiles:
1. **Build stage:** `maven:3-eclipse-temurin-21` — compiles the specific module with `mvn package -pl <service> -am`
2. **Runtime stage:** `eclipse-temurin:21-jre` — runs the JAR with `java -jar app.jar`

Frontend uses a multi-stage build:
1. **Build stage:** `node:24-alpine` — runs `npm ci && npm run build`
2. **Runtime stage:** `nginx:alpine` — serves static files with custom `nginx.conf`

### Network
All services are connected via a Docker bridge network (`cs4135-network`) for internal communication. Only the following ports are exposed to the host:
- API Gateway: `8080`
- Frontend (Nginx): `5173`
- Eureka Dashboard: `8761`
- PostgreSQL: `5432`
- RabbitMQ Management: `15672`

### Startup Dependencies

```
postgres ────┐
             ├──► user-service ───────┐
             ├──► restaurant-service  │
             ├──► order-service       ├──► (ready)
             ├──► payment-service     │
             └──► delivery-service   ─┘
                                      
eureka-server ──► api-gateway
              ──► all microservices
              ──► notification-service

api-gateway ──► frontend (depends_on)
```

### Environment Variables
Configuration is externalized via `.env` file and Docker Compose environment blocks:

| Variable | Description |
|:---------|:------------|
| `EUREKA_PORT` | Eureka Server exposed port (default: 8761) |
| `GATEWAY_PORT` | API Gateway exposed port (default: 8080) |
| `FRONTEND_PORT` | Frontend exposed port (default: 5173) |
| `EUREKA_URL` | Eureka registry URL for service registration |
| `CORS_ALLOWED_ORIGINS` | Allowed origins for CORS (default: http://localhost:5173) |
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | DB username |
| `SPRING_DATASOURCE_PASSWORD` | DB password |
| `JWT_SECRET` | JWT signing secret (User Service) |
| `POSTGRES_USER` | PostgreSQL user (default: postgres) |
| `POSTGRES_PASSWORD` | PostgreSQL password (default: postgres) |
| `POSTGRES_DB` | PostgreSQL database name (default: cs4135db) |
| `POSTGRES_PORT` | PostgreSQL exposed port (default: 5432) |
| `RABBITMQ_PORT` | RabbitMQ exposed port (default: 5672) |
| `RABBITMQ_MANAGEMENT_PORT` | RabbitMQ management UI port (default: 15672) |

---

## Frontend Architecture

### Technology
- **React 19** with **Vite 7** as the build tool
- **Tailwind CSS** for styling
- **React Router** for client-side routing
- **Axios** for HTTP requests with JWT interceptor

### API Communication
- Base URL: `/api` (relative path)
- **Development:** Vite dev server proxies `/api/*` to `http://localhost:8080` (API Gateway)
- **Production:** Nginx proxies `/api` to `http://api-gateway:8080` (Docker internal)

### Key Pages
| Page | Role | Description |
|:-----|:-----|:------------|
| Home, Login, Register | All | Public pages |
| Restaurants, Menu, Cart, Checkout | Customer | Ordering flow |
| Orders | Customer | Order history & tracking |
| Merchant | Restaurant Owner | Restaurant management |
| Rider | Delivery Driver | Delivery management |

---

## Security Architecture

### Authentication & Authorization
- **JWT (JSON Web Token)** based stateless authentication managed by User Service
- Token issued on login, validated on each API request
- Axios interceptor automatically attaches `Bearer` token from `localStorage`
- Auto-redirect to `/login` on 401 Unauthorized responses
- Role-based access control (RBAC): `CUSTOMER`, `RESTAURANT_OWNER`, `DELIVERY_DRIVER`, `ADMIN`

### API Security
- All endpoints require valid JWT (except `/api/auth/**`)
- CORS configured at API Gateway level for frontend origin
- Password hashing with BCrypt
- Nginx security headers: `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`
