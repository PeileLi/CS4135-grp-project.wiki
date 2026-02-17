# System Architecture

## Overview

The Food Order & Delivery System follows a **microservice-based architecture**, where each business domain is encapsulated as an independent service. Services communicate asynchronously via a message broker (RabbitMQ) and synchronously through RESTful APIs when necessary.

This architecture promotes:
- **Loose coupling** between services
- **Independent deployment** and scaling
- **Fault isolation** across domains
- **Event-driven communication** via the Saga pattern

---

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
│                                                                 │
│    ┌──────────────────────────────────────────────────────┐     │
│    │             React Frontend (Vite)                    │     │
│    │              Port: 5173 / Nginx                      │     │
│    └──────────────────┬───────────────────────────────────┘     │
│                       │  HTTP / REST API                        │
└───────────────────────┼─────────────────────────────────────────┘
                        │
┌───────────────────────┼─────────────────────────────────────────┐
│                 API GATEWAY / BACKEND LAYER                     │
│                       │                                         │
│    ┌──────────────────▼───────────────────────────────────┐     │
│    │          Spring Boot Backend (Port: 8080)            │     │
│    │                                                      │     │
│    │  ┌─────────────┐ ┌─────────────┐ ┌───────────────┐   │     │
│    │  │ User Service│ │Order Service│ │Restaurant Svc │   │     │
│    │  └─────────────┘ └─────────────┘ └───────────────┘   │     │
│    │  ┌─────────────┐ ┌─────────────┐ ┌───────────────┐   │     │
│    │  │Payment Svc  │ │Delivery Svc │ │Notification   │   │     │
│    │  └─────────────┘ └─────────────┘ │   Service     │   │     │
│    │                                  └───────────────┘   │     │
│    └──────┬──────────────────┬────────────────────────────┘     │
│           │                  │                                  │
└───────────┼──────────────────┼──────────────────────────────────┘
            │                  │
┌───────────┼──────────────────┼──────────────────────────────────┐
│     DATA & MESSAGING LAYER   │                                  │
│           │                  │                                  │
│    ┌──────▼──────┐    ┌──────▼──────┐                           │
│    │ PostgreSQL  │    │  RabbitMQ   │                           │
│    │  Port: 5432 │    │ Port: 5672  │                           │
│    │             │    │ Mgmt: 15672 │                           │
│    └─────────────┘    └─────────────┘                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Service Decomposition

The system is decomposed into the following microservices / modules:

| Service | Responsibility | Key Entities |
|:--------|:---------------|:-------------|
| **User Service** | Registration, login, authentication (JWT), user profile management | User, Role, Address |
| **Restaurant Service** | Restaurant CRUD, menu management, availability control | Restaurant, Menu, MenuItem |
| **Order Service** | Order creation, status tracking, order lifecycle management | Order, OrderItem, OrderStatus |
| **Payment Service** | Payment processing, refund handling, transaction records | Payment, Transaction |
| **Delivery Service** | Driver assignment, real-time location tracking, delivery status | Delivery, Driver, DeliveryStatus |
| **Notification Service** | Push notifications, email/SMS alerts for order updates | Notification, NotificationType |

---

## Communication Patterns

### Synchronous (REST API)
Used for direct request-response interactions:
- Frontend ↔ Backend API calls
- Service-to-service queries requiring immediate response

### Asynchronous (RabbitMQ)
Used for event-driven, eventually-consistent operations:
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

The system employs the **Choreography-based Saga** pattern to maintain data consistency across services without distributed locks.

### Order Creation Saga

```
1. Order Service     → Creates order (PENDING)
2. Payment Service   → Processes payment
   ├── Success       → Publish "PaymentCompleted"
   └── Failure       → Publish "PaymentFailed" → Compensate Order
3. Restaurant Service→ Confirms order
   ├── Success       → Publish "OrderConfirmed"
   └── Failure       → Publish "OrderRejected" → Compensate Payment & Order
4. Delivery Service  → Assigns driver
5. Notification      → Sends confirmation to customer
```

### Compensating Transactions
| Step Failure | Compensation Action |
|:-------------|:-------------------|
| Payment fails | Cancel order |
| Restaurant rejects | Refund payment, cancel order |
| Delivery unavailable | Notify customer, allow retry |

---

## Data Architecture

### Database Strategy
Each service logically owns its data within a shared PostgreSQL instance (single-database, schema-per-service approach for simplicity in this academic project).

| Schema | Owner Service | Key Tables |
|:-------|:-------------|:-----------|
| `users` | User Service | users, roles, addresses |
| `restaurants` | Restaurant Service | restaurants, menus, menu_items |
| `orders` | Order Service | orders, order_items |
| `payments` | Payment Service | payments, transactions |
| `deliveries` | Delivery Service | deliveries, drivers |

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

### Docker Compose Services

| Service | Image | Port(s) | Purpose |
|:--------|:------|:--------|:--------|
| `backend` | Custom (Dockerfile) | 8080 | Spring Boot application |
| `frontend` | Custom (Dockerfile) | 5173 | React app via Nginx |
| `postgres` | postgres:15-alpine | 5432 | Relational database |
| `rabbitmq` | rabbitmq:3-management-alpine | 5672 / 15672 | Message broker |

### Network
All services are connected via a Docker bridge network (`cs4135-network`) for internal communication.

### Environment Variables
Configuration is externalized via `.env` file:

| Variable | Description |
|:---------|:------------|
| `BACKEND_PORT` | Backend exposed port |
| `FRONTEND_PORT` | Frontend exposed port |
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | DB username |
| `SPRING_DATASOURCE_PASSWORD` | DB password |
| `SPRING_RABBITMQ_HOST` | RabbitMQ hostname |
| `JWT_SECRET` | JWT signing secret |
| `POSTGRES_USER` | PostgreSQL user |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_DB` | PostgreSQL database name |

---

## Security Architecture

### Authentication & Authorization
- **JWT (JSON Web Token)** based stateless authentication
- Token issued on login, validated on each API request
- Role-based access control (RBAC): `CUSTOMER`, `RESTAURANT_OWNER`, `DELIVERY_DRIVER`, `ADMIN`

### API Security
- All endpoints require valid JWT (except `/auth/**`)
- CORS configured for frontend origin
- Password hashing with BCrypt

---

## Quality Attributes

| Attribute | Strategy |
|:----------|:---------|
| **Scalability** | Microservice decomposition allows independent scaling |
| **Reliability** | Saga pattern with compensating transactions |
| **Maintainability** | Domain-driven service boundaries, clean code |
| **Observability** | Centralized logging, RabbitMQ management console |
| **Deployability** | Docker Compose for one-command deployment |
| **Testability** | Unit tests per service, integration tests |

---
