# API Documentation

> Base URL: `http://localhost:8080/api`
> All requests/responses use `Content-Type: application/json`

---

## Authentication

All protected endpoints require:
```
Authorization: Bearer <JWT_TOKEN>
```

---

## User Service (`/api/auth`, `/api/users`)

### Auth

| Method | Endpoint | Description | Auth |
|:-------|:---------|:------------|:----:|
| POST | `/auth/register` | Register new user | No |
| POST | `/auth/login` | Login & get JWT | No |

### Users

| Method | Endpoint | Description | Auth |
|:-------|:---------|:------------|:----:|
| GET | `/users/me` | Get current user profile | Yes |
| PUT | `/users/me` | Update profile | Yes |

---

## Restaurant Service (`/api/restaurants`)

| Method | Endpoint | Description | Auth |
|:-------|:---------|:------------|:----:|
| GET | `/restaurants` | List all restaurants | No |
| GET | `/restaurants/{id}` | Get restaurant detail | No |
| POST | `/restaurants` | Create restaurant | Yes (Owner) |
| PUT | `/restaurants/{id}` | Update restaurant | Yes (Owner) |
| DELETE | `/restaurants/{id}` | Delete restaurant | Yes (Owner) |
| GET | `/restaurants/{id}/menu` | Get menu items | No |
| POST | `/restaurants/{id}/menu` | Add menu item | Yes (Owner) |
| PUT | `/restaurants/{id}/menu/{itemId}` | Update menu item | Yes (Owner) |
| DELETE | `/restaurants/{id}/menu/{itemId}` | Delete menu item | Yes (Owner) |

---

## Order Service (`/api/orders`)

| Method | Endpoint | Description | Auth |
|:-------|:---------|:------------|:----:|
| POST | `/orders` | Place new order | Yes |
| GET | `/orders/my` | Get my orders | Yes |
| GET | `/orders/{id}` | Get order detail | Yes |
| PUT | `/orders/{id}/cancel` | Cancel order | Yes |

---

## Payment Service (`/api/payments`)

| Method | Endpoint | Description | Auth |
|:-------|:---------|:------------|:----:|
| POST | `/payments` | Process payment | Yes |
| GET | `/payments/order/{orderId}` | Get payment by order | Yes |

---

## Delivery Service (`/api/deliveries`)

| Method | Endpoint | Description | Auth |
|:-------|:---------|:------------|:----:|
| GET | `/deliveries/order/{orderId}` | Get delivery status | Yes |
| PUT | `/deliveries/{id}/status` | Update delivery status | Yes (Driver) |
| PUT | `/deliveries/{id}/assign` | Assign driver | Yes (Admin) |

---

## Error Handling

### HTTP Status Codes

| Code | Meaning | Usage |
|:-----|:--------|:------|
| 200 | OK | Successful GET/PUT |
| 201 | Created | Successful POST |
| 400 | Bad Request | Validation error |
| 401 | Unauthorized | Missing/invalid JWT |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Duplicate resource |
| 500 | Internal Server Error | Unexpected error |

---
