# CS4135 Group Project Wiki

CS4135 Group Project Wiki

---

## Project Overview

| Project Name | Delivery System |
|-------------|----------------------|
| Course | CS4135 |
| Semester | Semester 2, 2025-2026 |

### Project Description
> A online delivery web application that enables users to browse Products, place orders, and track deliveries. The system includes user authentication, store management, shopping cart functionality, order processing, and real-time order tracking.

---

## Team Members

| # | First name | Surname | Student ID | Role |
|:-----:|:----|:----|:----:|:----:|
| 1 | Peile | Li | 22305319 |  |
| 2 | Tianxing | Fan |  |  |
| 3 | Hongtao | Zhu |  |  |

---

## Tech Stack

### Frontend
- **Framework**: React 19
- **Build Tool**: Vite 7
- **Linting**: ESLint
- **Port**: 5173

### Backend
- **Framework**: Spring Boot 3.5.10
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
├── docker-compose.yaml     # Docker orchestration config
├── README.md               # Project documentation
├── backend/                # Backend service
│   ├── Dockerfile
│   ├── pom.xml            # Maven configuration
│   └── src/
│       ├── main/java/     # Main source code
│       └── test/java/     # Test code
├── frontend/              # Frontend service
│   ├── Dockerfile
│   ├── package.json       # npm configuration
│   └── src/               # Source code
└── docs/                  # Project documentation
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

- [Frontend Documentation](https://github.com/PeileLi/CS4135-grp-project/wiki/Frontend-Doc)
- [Backend Documentation](https://github.com/PeileLi/CS4135-grp-project/wiki/Backend-Doc)

---

## Project Timeline & Progress

| Week | Task | Deadline | Status |
|:----:|------|:--------:|:------:|
| 2-3 | Project Setup | 13/02/2026 | 🔄 |
| 4-5 | Requirements and UML documentation | 27/02/2026 | ⬜ |
| 6-10 | Strategic architecture development | 10/04/2026 | ⬜ |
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

*Last updated: February 11, 2026*
