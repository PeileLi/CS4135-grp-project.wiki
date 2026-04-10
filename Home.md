# CS4135 Group Project Wiki

CS4135 Group Project Wiki

---

## Project Overview

**Course:** CS4135 SOFTWARE ARCHITECTURES

### Food Order & Delivery System

A online food order and delivery system development with React and Spring Boot. 
This project implements a distributed online food order & delivery system designed to simulate real-world interactions between customers, restaurants, delivery agents, and payment services.
Online food delivery system typically involve multiple independent participants operating simultaneously. Payment providers, restaurant and delivery drivers function as separate systems rather than as a single tightly integrated application. Due to this inherent separation of responsibilities, the domain is particularly suitable for studying distributed architecture and asynchronous coordination between services.
The system aims to demonstrate modern distributed system principles, including microservice-based architecture, event-driven communication, and the Saga pattern for managing distributed transactions.

**Key Features:**
- Menu browsing and shopping cart
- User authentication and authorization
- Restaurant management
- Order processing and tracking
- Real-time delivery status updates

---

## Team Members

| # | Name | Student ID | Role | Description |
|:-:|:-----|:----------:|:-----|:------------|
| 1 | Peile Li | 22305319 | Project Manager | System Architecture / Database / Project Integration |
| 2 | Tianxing Fan | 20100035 | Frontend Dev  | UI / Interaction / Front-end Logic |
| 3 | Hongtao Zhu | 20282958 | Backend Dev | Backend Logic / Core Function Modules & Testing |

### Role Responsibilities

**Peile Li – Project Manager**  
Primarily responsible for overall project coordination, system planning, task allocation, and component integration. Participates in front-end and back-end integration as well as database design to ensure consistency among system modules.

**Tianxing Fan – Frontend Developer**  
Primarily responsible for frontend development, including user interface design and interactive page implementation. Focuses on building the React-based interface while also collaborating on feature integration and testing.

**Hongtao Zhu – Backend Developer**  
Primarily responsible for backend development, including service logic implementation, core functionality, and system testing. Focuses on implementing business logic while working closely with other members to ensure smooth integration.

---

## Tech Stack

### Frontend
- **Framework**: React
- **Build Tool**: Vite
- **Linting**: ESLint
- **Port**: 5173

### Backend
- **Framework**: Spring Boot 3.5.x 
- **Language**: Java 21
- **ORM**: Spring Data JPA
- **Database**: PostgreSQL
- **Port**: 8080

### DevOps & Deployment
- **Containerization**: Docker & Docker Compose
- **Version Control**: Git & GitHub

---

## Project Structure

```
CS4135-grp-project/
├── docker-compose.yaml       # Postgres, RabbitMQ, Eureka, gateway, services, frontend
├── README.md
├── backend/                  # Maven multi-module (microservices)
│   ├── pom.xml               # Parent POM: common, eureka-server, api-gateway, *-service
│   ├── common/
│   ├── eureka-server/
│   ├── api-gateway/
│   ├── user-service/
│   ├── restaurant-service/
│   ├── order-service/
│   ├── payment-service/
│   ├── delivery-service/
│   └── notification-service/
├── frontend/                 # React + Vite
└── docs/                     # Assignments & documentation
```

---

## Getting Started

### Prerequisites
- Node.js >= 18
- Java 21
- Maven 3.x
- Docker & Docker Compose

### Local Development

#### Option 1: Using Docker Compose (Recommended)
```bash
# Run from project root
docker-compose up --build
```
- Frontend: http://localhost:5173
- Backend: http://localhost:8080

#### Option 2: Run Separately

**Backend**
```bash
cd backend
./mvnw spring-boot:run
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

---

## Documentation

- [System Architecture](https://github.com/PeileLi/CS4135-grp-project/wiki/System-Architecture)
- [Frontend Documentation](https://github.com/PeileLi/CS4135-grp-project/wiki/Frontend-Doc)
- [Backend Documentation](https://github.com/PeileLi/CS4135-grp-project/wiki/Backend-Doc)
- [API Documentation](https://github.com/PeileLi/CS4135-grp-project/wiki/API-Doc)

---

## Project Timeline & Progress

| Week | Task | Deadline | Status |
|:----:|------|:--------:|:------:|
| 2-3 | Project Setup | 13/02/2026 | ✅ |
| 4-5 | Requirements and UML documentation | 27/02/2026 | ✅ |
| 6-10 | Strategic architecture development | 10/04/2026 | 🔄 |
| 10-12 | Evaluation and Peer review | 24/04/2026 | ⬜ |
| 13-14 | Deployment and documentation | 08/05/2026 | ⬜ |

**Legend:** ✅ Completed | 🔄 In Progress | ⬜ Not Started

---

## Useful Links

- **GitHub Repository**: [[Repository](https://github.com/PeileLi/CS4135-grp-project)]
- **Project Board**: [GitHub Projects Link]

---

## Guidelines

1. **Before committing**, ensure all tests pass
2. **Commit messages** should follow the format: `type: description`
   - `feat:` New feature
   - `fix:` Bug fix
   - `docs:` Documentation update
   - `backend:` Backend-related changes
   - `frontend:` Frontend-related changes
3. **Branch management**:
   - `main` - Main branch, keep stable
   - `backend` - Backend development branch
   - `frontend` - Frontend development branch

---
