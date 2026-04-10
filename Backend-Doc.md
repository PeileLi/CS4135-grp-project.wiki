# Backend Documentation

## Overview

The backend adopts a **true microservice architecture** — each business domain runs as an **independent Spring Boot application** with its own codebase, configuration, and Docker container. All services register with a centralized **Eureka Server** for service discovery, and external requests are routed through a **Spring Cloud Gateway** (API Gateway) that uses Eureka-based load balancing (`lb://`). Services share a single PostgreSQL instance but logically own their data.

---

## Technology Stack

| Technology | Version | Purpose |
|:-----------|:--------|:--------|
| Java | 21 (Eclipse Temurin) | Programming language |
| Spring Boot | 3.5.11 | Application framework |
| Spring Cloud | 2025.0.0 | Microservice infrastructure |
| Spring Cloud Gateway | — | API Gateway / routing |
| Netflix Eureka | — | Service discovery & registration |
| Spring Cloud LoadBalancer | — | Client-side load balancing |
| Spring Data JPA | — | ORM / Data access |
| Spring Web | — | REST API |
| Spring Security | — | Authentication & authorization (User Service) |
| JJWT | 0.12.6 | JWT token generation & validation |
| PostgreSQL | 15 | Primary database |
| H2 | — | Fallback / dev database (restaurant, order, payment, delivery) |
| Lombok | — | Boilerplate reduction |
| Maven | 3.x | Multi-module build tool |
| Docker | — | Multi-stage container builds |

---

## Microservice Overview

### Infrastructure Services

| Service | Port | Responsibility |
|:--------|:----:|:---------------|
| **eureka-server** | 8761 | Service registry; all microservices register here on startup |
| **api-gateway** | 8080 | Request routing via Eureka `lb://`, CORS handling, discovery locator |

### Business Services

| Service | Port | Database | Responsibility |
|:--------|:----:|:--------:|:---------------|
| **user-service** | 8081 | PostgreSQL | Registration, login, JWT issuing, profile management |
| **restaurant-service** | 8082 | PostgreSQL | Restaurant & menu CRUD, soft delete, availability |
| **order-service** | 8083 | PostgreSQL | Order creation, status tracking, cancellation |
| **payment-service** | 8084 | PostgreSQL | Payment processing, lookup by order |
| **delivery-service** | 8085 | PostgreSQL | Delivery lookup, status update, driver assignment |
| **notification-service** | 8086 | None | Notification logging (scaffolded, no external integration) |

### Shared Module

| Module | Purpose |
|:-------|:--------|
| **common** | Shared DTOs (`OrderEvent`, `PaymentEvent`, `DeliveryEvent`), base exception classes |

---

## Project Structure (Multi-Module Maven)

```
backend/
├── pom.xml                          # Parent POM (Spring Boot 3.5.11, Spring Cloud 2025.0.0)
│
├── eureka-server/                   # Service Discovery (Port: 8761)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/eurekaserver/
│       └── EurekaServerApplication.java          @EnableEurekaServer
│
├── api-gateway/                     # API Gateway (Port: 8080)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/gateway/
│       ├── GatewayApplication.java               @EnableDiscoveryClient
│       ├── config/       RateLimiterConfig, CircuitBreakerConfig
│       └── fallback/     FallbackController
│
├── user-service/                    # Identity & Access Context (Port: 8081)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/userservice/
│       ├── controller/   AuthController
│       ├── service/      UserService, CustomUserDetailsService
│       ├── repository/   UserRepository
│       ├── model/        User, UserRole
│       ├── dto/          LoginRequest, RegisterRequest, AuthResponse
│       ├── util/         JwtUtil
│       ├── security/     JwtAuthenticationFilter
│       ├── config/       SecurityConfig, JwtConfig
│       └── exception/    GlobalExceptionHandler, UserNotFoundException,
│                         InvalidPasswordException, DuplicateEmailException
│
├── restaurant-service/              # Restaurant Context (Port: 8082)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/restaurantservice/
│       ├── controller/   RestaurantController, MenuController
│       ├── service/      RestaurantService
│       ├── repository/   RestaurantRepository, MenuItemRepository
│       └── model/        Restaurant, MenuItem
│
├── order-service/                   # Order Context (Port: 8083)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/orderservice/
│       ├── controller/   OrderController
│       ├── service/      OrderService
│       ├── repository/   OrderRepository
│       ├── model/        Order, OrderItem, OrderStatus, Rating, Discount
│       ├── messaging/    OrderEventProducer, OrderEventConsumer (ACL)
│       └── config/       RabbitMQConfig
│
├── payment-service/                 # Payment Context (Port: 8084)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/paymentservice/
│       ├── controller/   PaymentController
│       ├── service/      PaymentService
│       ├── repository/   PaymentRepository
│       ├── model/        Payment, PaymentStatus
│       ├── messaging/    PaymentEventProducer, PaymentEventConsumer
│       └── config/       RabbitMQConfig
│
├── delivery-service/                # Delivery Context (Port: 8085)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/deliveryservice/
│       ├── controller/   DeliveryController
│       ├── service/      DeliveryService
│       ├── repository/   DeliveryRepository, DriverRepository
│       ├── model/        Delivery, Driver, DeliveryStatus
│       ├── messaging/    DeliveryEventProducer, DeliveryEventConsumer
│       └── config/       RabbitMQConfig
│
├── notification-service/            # Notification Context (Port: 8086)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/java/com/example/notificationservice/
│       ├── model/        Notification, NotificationType
│       ├── repository/   NotificationRepository
│       ├── service/      NotificationService
│       ├── messaging/    NotificationEventConsumer (ACL)
│       └── config/       RabbitMQConfig
│
└── common/                          # Shared Library
    ├── pom.xml
    └── src/main/java/com/example/common/
        ├── dto/          OrderEvent, PaymentEvent, DeliveryEvent
        └── exception/    BaseException, ErrorResponse
```

> Each service follows the same layered pattern: **Controller → Service → Repository → Model**, with dedicated `messaging/` and `config/` packages for event-driven communication via RabbitMQ.

---

## Service Details

### Eureka Server
- Standalone service discovery registry
- Self-preservation disabled for faster eviction in development
- Other services register via `EUREKA_URL` environment variable

### API Gateway
- Routes requests based on URL path prefixes to backend services via Eureka load balancing
- Discovery locator enabled with lowercase service IDs
- CORS configured globally: allows `http://localhost:5173` (configurable via `CORS_ALLOWED_ORIGINS`)
- Deduplicates CORS response headers
- No JWT validation at gateway level (authentication handled by individual services)

### User Service
- **Endpoints:** `POST /api/auth/register`, `POST /api/auth/login`
- JWT-based stateless authentication with Spring Security
- `JwtAuthenticationFilter` validates tokens on every request (except `/api/auth/**`)
- Password hashing with BCrypt
- Role-based access: `CUSTOMER`, `RESTAURANT_OWNER`, `DELIVERY_DRIVER`, `ADMIN`
- Validation annotations on request DTOs
- Custom exception handling with `@RestControllerAdvice`
- Internal methods `getCurrentUser()` and `updateUser()` exist in service layer but are not yet exposed via controller

### Restaurant Service
- **Endpoints:** `GET/POST /api/restaurants`, `GET/PUT/DELETE /api/restaurants/{id}`
- **Menu endpoints:** `GET/POST /api/restaurants/{restaurantId}/menu`, `PUT/DELETE /api/restaurants/{restaurantId}/menu/{itemId}`
- Supports soft delete for restaurants and menu items
- `findByActiveTrue()` and `findByOwnerId()` queries
- `findByRestaurantIdAndAvailableTrue()` for menu filtering

### Order Service
- **Endpoints:** `POST /api/orders`, `GET /api/orders/my` (via `X-User-Id` header), `GET /api/orders/{id}`, `PUT /api/orders/{id}/cancel`
- Order statuses: `PENDING → CONFIRMED → PREPARING → READY → DELIVERING → DELIVERED` or `CANCELLED`
- Internal `updateOrderStatus()` method for status transitions
- Orders queried by user ID (descending by creation time) or restaurant ID

### Payment Service
- **Endpoints:** `POST /api/payments`, `GET /api/payments/order/{orderId}`
- Payment statuses: `PENDING → COMPLETED → FAILED → REFUNDED`
- `processPayment()` immediately sets status to `COMPLETED`
- `refund()` method exists in service layer but is not exposed via controller

### Delivery Service
- **Endpoints:** `GET /api/deliveries/order/{orderId}`, `PUT /api/deliveries/{id}/status`, `PUT /api/deliveries/{id}/assign`
- Delivery statuses: `PENDING → ASSIGNED → PICKED_UP → IN_TRANSIT → DELIVERED`
- `assignDriver()` sets driver and changes status to `ASSIGNED`
- `findByAvailableTrue()` to find available drivers
- No API to create delivery records (creation not yet integrated with order flow)

### Notification Service
- No REST controller; not exposed via API Gateway
- `NotificationEventConsumer` subscribes to all upstream events and translates `OrderEvent`, `PaymentEvent`, and `DeliveryEvent` into `NotificationType` values before creating `Notification` records
- Manages `Notification` entities in PostgreSQL (`NotificationRepository`)
- `NotificationService` exposes methods: `notifyOrderPlaced()`, `notifyPaymentResult()`, `notifyDeliveryUpdate()`, `notifyOrderStatusChange()`

### Common Module
- Shared event DTOs: `OrderEvent`, `PaymentEvent`, `DeliveryEvent` — consumed by all services as the shared event vocabulary
- `BaseException` (RuntimeException with error code) and `ErrorResponse` DTO

---

## Event-Driven Messaging (RabbitMQ)

All asynchronous inter-service communication uses RabbitMQ with a single topic exchange: `cs4135.exchange`.

### Event Schemas (defined in `common` module)

```java
// OrderEvent — published by Order Service on order.created
public class OrderEvent {
    Long orderId;
    Long userId;
    Long restaurantId;
    BigDecimal totalAmount;
    String deliveryAddress;
}

// PaymentEvent — published by Payment Service on payment.completed / payment.failed
public class PaymentEvent {
    Long paymentId;
    Long orderId;
    Long userId;
    BigDecimal amount;
    String status;   // "COMPLETED" or "FAILED"
    String reason;   // populated on failure
}

// DeliveryEvent — published by Delivery Service on delivery.updated
public class DeliveryEvent {
    Long deliveryId;
    Long orderId;
    Long userId;
    String status;   // "ASSIGNED", "PICKED_UP", "DELIVERED", "CANCELLED"
    String driverName;
}
```

### Routing Keys

| Routing Key | Publisher | Consumers |
|:------------|:----------|:----------|
| `order.created` | Order Service | Payment, Delivery, Notification |
| `payment.completed` | Payment Service | Order (ACL), Notification |
| `payment.failed` | Payment Service | Order (ACL), Notification |
| `delivery.updated` | Delivery Service | Order (ACL), Notification |

### RabbitMQ Configuration (shared pattern)

```yaml
spring:
  rabbitmq:
    host: ${SPRING_RABBITMQ_HOST:localhost}
    port: 5672
    username: guest
    password: guest
```

```java
@Configuration
public class RabbitMQConfig {
    public static final String EXCHANGE = "cs4135.exchange";
    public static final String ORDER_QUEUE = "order.queue";

    @Bean
    public TopicExchange exchange() {
        return new TopicExchange(EXCHANGE);
    }

    @Bean
    public Queue orderQueue() {
        return new Queue(ORDER_QUEUE, true);
    }

    @Bean
    public Binding binding(Queue orderQueue, TopicExchange exchange) {
        return BindingBuilder.bind(orderQueue).to(exchange).with("order.created");
    }
}
```

---

## Key Microservice Characteristics

| Principle | Implementation |
|:----------|:--------------|
| **Independent Deployment** | Each service has its own `Dockerfile` with multi-stage build (Maven → JRE) |
| **Service Discovery** | All services register with Eureka; Gateway resolves via `lb://` |
| **Separate Process** | Each service runs on its own port (8081–8086) in its own container |
| **Shared Database** | Single PostgreSQL instance; services logically own their tables |
| **API Gateway** | Single entry point (port 8080) routes requests by path prefix |
| **CORS** | Handled centrally at API Gateway level |

---

## Configuration

Each microservice has its own `application.yml`. Key configurations:

### eureka-server/application.yml
```yaml
server:
  port: 8761

spring:
  application:
    name: eureka-server

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
    service-url:
      defaultZone: http://localhost:8761/eureka/
  server:
    enable-self-preservation: false
    eviction-interval-timer-in-ms: 5000
```

### api-gateway/application.yml
```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true
          lower-case-service-id: true
      default-filters:
        - DedupeResponseHeader=Access-Control-Allow-Origin Access-Control-Allow-Credentials, RETAIN_UNIQUE
      globalcors:
        corsConfigurations:
          '[/**]':
            allowedOrigins: ${CORS_ALLOWED_ORIGINS:http://localhost:5173}
            allowedMethods: "*"
            allowedHeaders: "*"
            allowCredentials: true
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/auth/**, /api/users/**
        - id: restaurant-service
          uri: lb://restaurant-service
          predicates:
            - Path=/api/restaurants/**
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
        - id: payment-service
          uri: lb://payment-service
          predicates:
            - Path=/api/payments/**
        - id: delivery-service
          uri: lb://delivery-service
          predicates:
            - Path=/api/deliveries/**

eureka:
  client:
    service-url:
      defaultZone: ${EUREKA_URL:http://localhost:8761/eureka/}
```

### Business service application.yml (common pattern)
```yaml
server:
  port: <8081-8086>

spring:
  application:
    name: <service-name>
  datasource:
    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/cs4135db}
    username: ${SPRING_DATASOURCE_USERNAME:postgres}
    password: ${SPRING_DATASOURCE_PASSWORD:postgres}
    driver-class-name: ${SPRING_DATASOURCE_DRIVER:org.postgresql.Driver}
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

eureka:
  client:
    service-url:
      defaultZone: ${EUREKA_URL:http://localhost:8761/eureka/}
```

> User Service additionally includes JWT configuration (`jwt.secret`, `jwt.expiration`, `jwt.token-prefix`, `jwt.header-string`).

---

## Docker Build Strategy

All backend services use identical multi-stage Dockerfiles:

```dockerfile
# Build stage
FROM maven:3-eclipse-temurin-21 AS build
WORKDIR /app
COPY . .
RUN mvn package -pl <service-name> -am -DskipTests -q

# Runtime stage
FROM eclipse-temurin:21-jre
COPY --from=build /app/<service-name>/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

The Docker build context is set to `./backend` (parent directory) so that Maven can resolve the `common` module dependency during the build.
