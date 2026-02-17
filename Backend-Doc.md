# Backend Documentation

## Overview

The backend adopts a **true microservice architecture** — each business domain runs as an **independent Spring Boot application** with its own codebase, configuration, database schema, and Docker container. Services communicate asynchronously via **RabbitMQ** and synchronously through REST APIs when needed. An **API Gateway** provides a unified entry point for the frontend.

---

## Technology Stack

| Technology | Version | Purpose |
|:-----------|:--------|:--------|
| Java | 21 | Programming language |
| Spring Boot | 3.5.10 | Application framework |
| Spring Cloud Gateway | - | API Gateway / routing |
| Spring Data JPA | - | ORM / Data access |
| Spring Web | - | REST API |
| Spring AMQP | - | RabbitMQ messaging |
| JWT | - | Authentication & Authorization |
| PostgreSQL | 15 | Database |
| Lombok | - | Boilerplate reduction |
| Maven | 3.x | Build tool |
| Docker | - | Container |

---

## Microservice Overview

| Service | Port | Database Schema | Responsibility |
|:--------|:----:|:---------------:|:---------------|
| **api-gateway** | 8080 | — | Request routing, JWT validation, rate limiting |
| **user-service** | 8081 | `users` | Registration, login, profile, JWT issuing |
| **restaurant-service** | 8082 | `restaurants` | Restaurant & menu CRUD, availability |
| **order-service** | 8083 | `orders` | Order lifecycle, status tracking |
| **payment-service** | 8084 | `payments` | Payment processing, refunds |
| **delivery-service** | 8085 | `deliveries` | Driver assignment, delivery tracking |
| **notification-service** | 8086 | — | Email/SMS/push notifications |

---

## Project Structure (Multi-Module Maven)

```
backend/
├── pom.xml                          # Parent POM (multi-module)
├── docker-compose.yaml              # Orchestrates all services
│
├── api-gateway/                     # API Gateway (Port: 8080)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/gateway/
│       ├── GatewayApplication.java
│       ├── config/RouteConfig.java
│       └── filter/JwtAuthFilter.java
│
├── user-service/                    # User & Auth (Port: 8081)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/userservice/
│       ├── controller/   (AuthController, UserController)
│       ├── service/      (UserService)
│       ├── repository/   (UserRepository)
│       ├── model/        (User, UserRole)
│       ├── dto/          (LoginRequest, RegisterRequest, AuthResponse)
│       └── security/     (JwtTokenProvider, SecurityConfig)
│
├── restaurant-service/              # Restaurant & Menu (Port: 8082)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/restaurantservice/
│       ├── controller/   (RestaurantController, MenuController)
│       ├── service/      (RestaurantService)
│       ├── repository/   (RestaurantRepository, MenuItemRepository)
│       ├── model/        (Restaurant, MenuItem)
│       └── messaging/    (OrderEventListener)
│
├── order-service/                   # Order Management (Port: 8083)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/orderservice/
│       ├── controller/   (OrderController)
│       ├── service/      (OrderService)
│       ├── repository/   (OrderRepository)
│       ├── model/        (Order, OrderItem, OrderStatus)
│       ├── messaging/    (OrderEventPublisher, PaymentEventListener)
│       └── saga/         (OrderSagaOrchestrator)
│
├── payment-service/                 # Payment (Port: 8084)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/paymentservice/
│       ├── controller/   (PaymentController)
│       ├── service/      (PaymentService)
│       ├── model/        (Payment, PaymentStatus)
│       └── messaging/    (OrderEventListener, PaymentEventPublisher)
│
├── delivery-service/                # Delivery (Port: 8085)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/deliveryservice/
│       ├── controller/   (DeliveryController)
│       ├── service/      (DeliveryService)
│       ├── model/        (Delivery, Driver, DeliveryStatus)
│       └── messaging/    (OrderEventListener, DeliveryEventPublisher)
│
├── notification-service/            # Notification (Port: 8086)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/notificationservice/
│       ├── service/      (NotificationService)
│       └── messaging/    (EventListener)
│
└── common/                          # Shared Library
    ├── pom.xml
    └── src/main/java/com/example/common/
        ├── dto/          (OrderEvent, PaymentEvent, DeliveryEvent)
        ├── exception/    (BaseException, ErrorResponse)
        └── util/         (JwtUtil)
```

> Each service follows the same layered pattern: **Controller → Service → Repository → Model**, with its own `Dockerfile`, `pom.xml`, and `application.yml`.

### Key Microservice Characteristics

| Principle | Implementation |
|:----------|:--------------|
| **Independent Deployment** | Each service has its own `Dockerfile` and can be built/deployed separately |
| **Database-per-Service** | Each service owns its schema in PostgreSQL |
| **Separate Process** | Each service runs on its own port (8081–8086) |
| **Decentralized Data** | Services never directly access another service's database |
| **Async Communication** | RabbitMQ for event-driven inter-service messaging |
| **API Gateway** | Single entry point (port 8080) routes requests to appropriate services |

---

## Event-Driven Messaging (RabbitMQ)

### Event Flow Example

```
[Customer Places Order]
        │
        ▼
Order Service ──publish──► order.created
        │                       │
        │                       ├──► Payment Service (process payment)
        │                       │         │
        │                       │         ├── payment.completed ──► Restaurant Service
        │                       │         │                              │
        │                       │         │                         order.confirmed
        │                       │         │                              │
        │                       │         │                    Delivery Service (assign driver)
        │                       │         │
        │                       │         └── payment.failed ──► Order Service (cancel)
        │                       │
        │                       └──► Notification Service (order received email)
```

---

## Configuration

Each microservice has its own `application.yml`. Below are examples:

### api-gateway/application.yml
```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: http://user-service:8081
          predicates:
            - Path=/api/auth/**, /api/users/**
        - id: restaurant-service
          uri: http://restaurant-service:8082
          predicates:
            - Path=/api/restaurants/**
        - id: order-service
          uri: http://order-service:8083
          predicates:
            - Path=/api/orders/**
        - id: payment-service
          uri: http://payment-service:8084
          predicates:
            - Path=/api/payments/**
        - id: delivery-service
          uri: http://delivery-service:8085
          predicates:
            - Path=/api/deliveries/**

jwt:
  secret: ${JWT_SECRET:default-secret-key}
```
