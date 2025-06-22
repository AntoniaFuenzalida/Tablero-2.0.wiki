# Deployment & Configuration

## Relevant source files

This document covers the deployment infrastructure and configuration management for the Tablero-2.0 system. It includes Docker containerization setup, environment variable configuration, database initialization, and MQTT broker deployment. For information about the system architecture overview, see System Architecture. For API deployment details, see API Documentation.

## Docker Infrastructure

The Tablero-2.0 system uses Docker Compose to orchestrate multiple services including MySQL database, Adminer web interface, and Mosquitto MQTT broker.

### Docker Service Architecture

- **mysql_container** (mysql:8.0)
- **adminer_container** (adminer)
- **mysql_data** (Volume)
- **mosquitto** (eclipse-mosquitto)
- `mosquitto.conf`
- `./data`, `./log`
- `db.sql` (Schema Init)
- Ports:
  - **3306**: MySQL
  - **8080**: Adminer UI
  - **1883**: MQTT
  - **9001**: WebSocket

**Sources:** `docker-compose.yaml` 1-41

### Service Configuration

| Service   | Image              | Container Name      | Ports                  | Purpose                         |
|----------|--------------------|----------------------|------------------------|----------------------------------|
| mysql    | mysql:8.0          | mysql_container      | 3306:3306              | Primary database                 |
| adminer  | adminer            | adminer_container    | 8080:8080              | Database management UI           |
| mosquitto| eclipse-mosquitto  | mosquitto            | 1883:1883, 9001:9001   | MQTT broker for real-time messaging |

**Sources:** `docker-compose.yaml` 4-37

## MySQL Database Service

Includes env vars for database init:

- `MYSQL_ROOT_PASSWORD`: admin
- `MYSQL_DATABASE`: tablero
- `MYSQL_USER`: admin
- `MYSQL_PASSWORD`: admin

Schema initialized via `db.sql` at `/docker-entrypoint-initdb.d/db.sql`.

**Sources:** `docker-compose.yaml` 8-17

## Environment Configuration

### Frontend Environment Variables

Example connection:

```js
const res = await fetch("http://localhost:3001/api/me", {
  method: "GET",
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

**Sources:** `frontend/src/context/UserContext.jsx` 19-24

### Env File Management

Ignored via `.gitignore`:

```txt
.env
.env.production
```

**Sources:** `.gitignore` 11-12

## Database Schema Initialization

### Initialization Flow

1. Start MySQL container
2. Create database "tablero"
3. Execute init script:
   - CREATE TABLE Usuario
   - CREATE TABLE Tablero
   - CREATE TABLE TableroCadenasTexto
   - CREATE TABLE TableroInfoConexion
   - CREATE TABLE DiaAtencion
   - CREATE TABLE Notificacion

**Sources:** `docker-compose.yaml` 17, `db.sql` 1-58

### Database Tables

| Table Name            | Primary Key | Foreign Keys                        | Purpose                              |
|----------------------|-------------|-------------------------------------|--------------------------------------|
| Usuario              | id          | -                                   | User accounts and authentication     |
| Tablero              | id          | usuario_id → Usuario(id)            | LED display board assignments        |
| TableroCadenasTexto  | id          | tablero_id → Tablero(id)            | Message content for displays         |
| TableroInfoConexion  | id          | tablero_id → Tablero(id)            | Device connection information        |
| DiaAtencion          | id          | usuario_id → Usuario(id)            | Teacher office hours                 |
| Notificacion         | id          | usuarioId → Usuario(id)             | System notifications                 |

## MQTT Broker Configuration

### Broker Setup

Defined in `mosquitto.conf` with dual protocol:

- Port **1883**: Standard MQTT (IoT Devices)
- Port **9001**: WebSocket MQTT (Web Browsers)
- allow_anonymous **true**
- Persistence: `/mosquitto/data/`
- Logs: `/mosquitto/log/mosquitto.log`

**Sources:** `mosquitto.conf` 2-12

## Deployment Considerations

### Development Setup

- Requirements: Docker & Docker Compose
- Startup: `docker-compose up -d`
- Adminer: `http://localhost:8080`
- MQTT: `localhost:1883`, `localhost:9001`

### Production Suggestions

- Replace hardcoded credentials
- Configure SSL/TLS
- Set up volume backup
- Use reverse proxy
- Enable logging & monitoring

### Port Mapping

| Service               | Internal Port | External Port | Protocol   |
|-----------------------|----------------|----------------|------------|
| MySQL                 | 3306           | 3306           | TCP        |
| Adminer               | 8080           | 8080           | HTTP       |
| Mosquitto MQTT        | 1883           | 1883           | MQTT       |
| Mosquitto WebSocket   | 9001           | 9001           | WebSocket  |

### Volume Management

- `mysql_data`: Volume for MySQL data
- `./data`: MQTT persistence
- `./log`: MQTT broker logs