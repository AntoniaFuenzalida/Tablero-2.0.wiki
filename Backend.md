
# 🧠 Backend Architecture - Tablero 2.0

## 📁 Relevant Source Files
This document describes the backend architecture of the Tablero-2.0 system, covering the Express.js API server structure, routing organization, middleware implementation, and external service integrations. The backend provides RESTful endpoints for user management, message handling, and device control, along with JWT-based authentication and MQTT messaging capabilities.

- For database schema and data relationships, see **Database Design**.
- For MQTT messaging details, see **MQTT Messaging System**.
- For API endpoint specifications, see **API Documentation**.

---

## 🧱 Application Structure Overview

The backend follows a layered architecture pattern with separation between the web server, routing, business logic, and data access layers.

### 🚀 Express Application Bootstrap

#### Files:
- `server.js`: Application Entry Point
- `app.js`: Express Configuration

#### Key Middleware:
- `cors()`: Cross-Origin Requests
- `express.json()`: JSON Body Parser
- `dotenv.config()`: Environment Variables

#### Route Mounting:
- `userRoutes`: `/api/*`
- `messageRoutes`: `/api/mensajes/*`
- `verificacionRoutes`: `/api/*`

📚 **Sources**:  
- `backend/server.js`: 1-6  
- `backend/app.js`: 1-19

---

## ⚙️ Core Dependencies and Services

### 📦 External Services:
- `nodemailer`: Email delivery
- `mqtt`: Real-time messaging

### 🧮 Data Layer:
- `mysql2`: MySQL driver with connection pooling

### 🔐 Authentication Services:
- `jsonwebtoken`: JWT management
- `bcrypt`: Password hashing

### 🖥️ Express Application:
- `app.js`: Express App
- `Controller Layer`: Business logic

📚 **Sources**:  
- `package.json`: 12–23  
- `backend/app.js`: 5

---

## 🔁 Routing Architecture

### 🧭 Route Organization:

| Route Group         | Mount Path           | Source File              | Purpose                                         |
|---------------------|----------------------|---------------------------|-------------------------------------------------|
| User Routes         | `/api`               | `./routes/usuarios`       | Authentication, registration, profile mgmt     |
| Message Routes      | `/api/mensajes`      | `./routes/mensajes`       | CRUD for messages, tablero content             |
| Verification Routes | `/api`               | `./routes/verificacionRoutes` | Email verification workflows              |

📚 **Source**: `backend/app.js`: 11–16

---

## 🔄 Request Processing Flow

```
Client → express.json() → cors → Route Handler → Controller → Database
→ Query Results → Response Data → Client
```

📚 **Sources**:  
- `backend/app.js`: 8-9, 14–16

---

## 🧩 Middleware and Configuration

### 🔄 Middleware Stack:
- **CORS Middleware** – Enables requests from frontend
- **JSON Body Parser** – Parses request bodies
- **dotenv** – Loads variables from `.env`

📚 **Sources**:  
- `backend/app.js`: 5, 8-9

---

## 🔐 Authentication Architecture

- **Token Generation**: `jsonwebtoken`
- **Password Security**: `bcrypt` with salting
- **Route Protection**: Middleware validates JWT

📚 **Sources**:  
- `package.json`: 13, 16–17

---

## 🌐 External Service Integrations

### 🗃️ Database Connectivity:
- `mysql2` driver
- Supports connection pooling and promises

📚 **Source**: `package.json`: 19

### 📡 Real-Time Messaging (MQTT):
- `mqtt` library for communication with LED boards
- Topics organized by device/location

📚 **Source**: `package.json`: 18

### ✉️ Email Services:
- `nodemailer` for SMTP email delivery
- Email verification templates and error handling

📚 **Source**: `package.json`: 20

---

## ⚙️ Server Configuration

### 🌍 Environment Setup
```js
const PORT = process.env.PORT || 3001;
```
📚 **Source**: `backend/server.js`: 2

### 🚀 Application Startup
```js
app.listen(PORT, () => {
  console.log(\`Servidor backend corriendo en http://localhost:${PORT} 🚀\`);
});
```
📚 **Source**: `backend/server.js`: 4–6


Express Application Bootstrap

![image](https://github.com/user-attachments/assets/e31a44c2-95f4-4103-8aeb-a514f6b36eb9)

Core Dependences and Services

![image](https://github.com/user-attachments/assets/848636a5-27f3-43f5-b1e6-a2d2ec7209f0)

Request processing flow

![image](https://github.com/user-attachments/assets/f1183dde-5b31-45a6-8b34-a65625efde1e)

