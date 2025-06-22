
# 🖥️ Tablero-2.0 - Descripción Técnica General

## 🎯 Propósito y Alcance

Este documento ofrece una visión general de alto nivel del sistema **Tablero-2.0**, una plataforma de gestión de pantallas LED para universidades diseñada para manejar la disponibilidad de docentes y el envío de mensajes a estudiantes en tiempo real. 

El sistema permite a los docentes actualizar su estado de disponibilidad y enviar mensajes a pantallas físicas LED en tiempo real, mientras que los administradores gestionan usuarios y dispositivos.

Para más detalles sobre subsistemas específicos, ver:

- Arquitectura del frontend (2.1)
- API backend (2.2)
- Interfaz docente (3)
- Interfaz administrativa (4)
- Autenticación (5)

---

## 🧭 Propósito del Sistema

Tablero-2.0 funciona como un hub de comunicación digital en entornos universitarios, diseñado específicamente para la **Universidad de Talca**. El sistema reemplaza los antiguos tablones de anuncios estáticos por pantallas dinámicas y en tiempo real que muestran la disponibilidad de docentes y mensajes relevantes para los estudiantes.

---

## 🧱 Tecnologías Principales y Arquitectura

### 📦 Pila Tecnológica General

#### Capa de Comunicación
- MQTT (v5.11.1)
- eclipse-mosquitto
- Puerto 1883 (dispositivos IoT)
- Puerto 9001 (WebSocket)

#### Capa de Datos
- MySQL 8.0
  - Tabla `Usuario`
  - Tabla `Tablero`
  - Tabla `Notificacion`

#### Capa Backend
- Express 5.1.0
- jsonwebtoken 9.0.2
- bcrypt 5.1.1

#### Capa Frontend
- React 19.1.0
- TailwindCSS 3.4.17
- react-router-dom 7.5.3
- axios 1.9.0

---

## 🧩 Componentes de Arquitectura

| Capa        | Componentes Principales                                     | Archivos Clave                            |
|-------------|--------------------------------------------------------------|-------------------------------------------|
| Frontend    | SPA React con ruteo por rol                                  | `UserContext`, `MainDocente`, `MainAdmin` |
| Backend     | API REST con Express.js                                      | `usuariosController`, `mensajesController`, `tablerosController` |
| Base de Datos | Esquema relacional en MySQL                               | Tablas: `Usuario`, `Tablero`, `TableroCadenasTexto`, `Notificacion` |
| Mensajería  | MQTT broker con configuración dual de puerto                | Mosquitto                                 |

---

## 👥 Roles de Usuario y Patrones de Acceso

### Acceso Basado en Roles

- **Administrador** → `MainAdmin` → `usuariosController`, `tablerosController`
- **Docente (Teacher)** → `MainDocente` → `mensajesController`
- **Estudiante (Viewer)** → Visualización en pantallas LED

### Asociaciones de Tablas y Controladores

- `usuariosController` ↔ `Usuario table`
- `tablerosController` ↔ `Tablero table`
- `mensajesController` ↔ `TableroCadenasTexto table`

---

## 🔄 Flujo de Datos y Comunicación

### HTTP + MQTT

- Petición de login: `POST /api/login` → Verificación en base de datos → Token JWT
- Token se guarda en `localStorage`
- Mensajes enviados autenticados → Insert en tabla `TableroCadenasTexto` → Publicación MQTT
- Dispositivos escuchan y actualizan su display

### Diagrama de Secuencia
![Diagrama de Secuencia](5b438b74-91e3-4701-bc76-37cdd1285848.png)

---

## ⚙️ Infraestructura y Despliegue

### Docker Compose

El sistema utiliza `docker-compose.yaml` para definir 4 servicios:

| Servicio   | Imagen               | Puertos     | Propósito                                          |
|------------|----------------------|-------------|---------------------------------------------------|
| mysql      | mysql:8.0            | 3306        | Base de datos con esquema de `tablero`           |
| adminer    | adminer              | 8080        | Interfaz visual para administrar la base de datos |
| mosquitto  | eclipse-mosquitto    | 1883, 9001  | Broker MQTT con soporte dual de protocolos        |

---

## 🔑 Puntos Clave de Integración

### 🔐 Autenticación y Gestión de Estado

- **Frontend:** `UserContext` gestiona el estado del usuario con persistencia del JWT
- **Backend:** Middleware para verificar JWT y proteger rutas
- **DB:** Relaciones con claves foráneas entre `Usuario` y tablas dependientes

### 📡 Mensajería en Tiempo Real

- MQTT para comunicación bidireccional entre clientes web y dispositivos LED
- Configuración dual de puertos para soporte IoT (1883) y WebSocket (9001)
- Persistencia del mensaje en tabla `TableroCadenasTexto`

---

## 🖼 Diagramas

### 📤 Flujo de Comunicación

![image](https://github.com/user-attachments/assets/5a61e96b-6030-4ecc-8398-858507fa7790)


### 🧑‍💻 Accesos por Rol

![image](https://github.com/user-attachments/assets/31868a08-7446-4fb6-bd8d-87361c01e154)


### 🧱 Arquitectura General

![image](https://github.com/user-attachments/assets/a6363644-80c7-481e-804d-fd85cf05866e)



