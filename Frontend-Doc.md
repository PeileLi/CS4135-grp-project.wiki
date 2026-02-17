# Frontend Documentation

## Overview

The frontend is a **Single Page Application (SPA)** built with **React 19** and **Vite 7**, providing the user interface for the Food Order & Delivery System. It communicates with the backend microservices through RESTful API calls and manages client-side state for a responsive user experience.

---

## Technology Stack

| Technology | Version | Purpose |
|:-----------|:--------|:--------|
| React | 19.2 | UI framework |
| Vite | 7.2 | Build tool & dev server |
| React Router | - | Client-side routing |
| Axios | - | HTTP client for API calls |
| ESLint | 9.x | Code linting |
| Nginx | - | Production static file serving |
| Docker | - | Containerization |

---

## Project Structure

```
frontend/
├── Dockerfile, nginx.conf, package.json, vite.config.js, index.html
├── public/
└── src/
    ├── main.jsx, App.jsx, App.css, index.css
    ├── assets/
    ├── components/
    │   ├── common/        (Navbar, Footer, Loading, ProtectedRoute)
    │   ├── restaurant/    (RestaurantCard, RestaurantList, MenuItem)
    │   ├── order/         (Cart, OrderSummary, OrderTracker)
    │   └── delivery/      (DeliveryStatus)
    ├── pages/             (Home, Login, Register, Restaurant, Menu, Cart, Order, OrderHistory, Profile, Dashboard)
    ├── hooks/             (useAuth, useCart, useOrders)
    ├── context/           (AuthContext, CartContext)
    ├── services/          (api, authService, restaurantService, orderService, deliveryService)
    └── utils/             (constants, helpers)
```

---

## Pages & Routes

| Route | Page | Description | Auth Required |
|:------|:-----|:------------|:------------:|
| `/` | HomePage | Landing page, restaurant listing | No |
| `/login` | LoginPage | User login | No |
| `/register` | RegisterPage | User registration | No |
| `/restaurants` | RestaurantPage | Browse all restaurants | No |
| `/restaurants/:id` | MenuPage | Restaurant menu & add to cart | No |
| `/cart` | CartPage | Shopping cart & checkout | Yes |
| `/orders` | OrderHistoryPage | View order history | Yes |
| `/orders/:id` | OrderPage | Order detail & live tracking | Yes |
| `/profile` | ProfilePage | User profile management | Yes |
| `/dashboard` | DashboardPage | Restaurant owner / driver dashboard | Yes (Role) |

---

## Core Features

### 1. Authentication
- JWT token stored in `localStorage`
- Axios interceptor auto-attaches `Authorization: Bearer <token>` header
- `ProtectedRoute` component guards authenticated pages
- Auto-redirect to login on 401 response

### 2. Restaurant Browsing
- List all active restaurants with search & filter
- View restaurant details and menu
- Display ratings and categories

### 3. Shopping Cart
- Add/remove items, adjust quantities
- Persisted via React Context (`CartContext`)
- Real-time price calculation
- Delivery address input

### 4. Order Management
- Place order from cart
- View order history with status
- Real-time order status tracking (polling)
- Cancel pending orders

### 5. Delivery Tracking
- Live delivery status updates
- Estimated delivery time display
- Driver information (when assigned)

---

## State Management

### AuthContext
```
AuthContext
├── user          (current user object)
├── token         (JWT token)
├── isAuthenticated (boolean)
├── login()       (login & store token)
├── logout()      (clear token & redirect)
└── register()    (register & auto-login)
```

### CartContext
```
CartContext
├── items[]       (cart items array)
├── totalPrice    (computed total)
├── addItem()     (add item to cart)
├── removeItem()  (remove item)
├── updateQuantity() (change quantity)
├── clearCart()   (empty cart)
└── itemCount     (total item count)
```

---

## Building & Running

### Development
```bash
cd frontend
npm install
npm run dev
```
App runs at `http://localhost:5173`

### Production Build
```bash
npm run build
```
Output in `dist/` folder, served by Nginx in Docker.

### Linting
```bash
npm run lint
```

### Docker
```bash
docker build -t cs4135-frontend .
docker run -p 5173:5173 cs4135-frontend
```

---

## Nginx Configuration

In production, the React SPA is served by Nginx with:
- Static file serving from `/usr/share/nginx/html`
- SPA fallback: all routes redirect to `index.html`
- Reverse proxy `/api` requests to the backend service

---