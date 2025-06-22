# Interfaz del Docente (Teacher Interface)

## Archivos fuente relevantes

- `frontend/src/components/SidebarDocente.jsx`
- `frontend/src/pages/MainDocente.jsx`

## Propósito y alcance

La Interfaz del Docente proporciona un panel completo basado en la web para que los docentes universitarios gestionen su disponibilidad y envíen mensajes a las pantallas LED del campus. Incluye gestión de perfil, selección de dispositivo, mensajería en tiempo real, configuración de horarios de atención y manejo de notificaciones.

## Arquitectura general

La interfaz está construida como una SPA (Single Page Application) en React, compuesta por múltiples componentes que se comunican mediante props y contexto:

- `MainDocente.jsx`: contenedor principal del panel
- `SidebarDocente.jsx`: barra lateral para gestionar disponibilidad y dispositivos
- `PanelMensajes.jsx`: gestión de mensajes
- `HorarioAtencion.jsx`: configuración de horarios
- `ConfiguracionCuenta.jsx`: ajustes de cuenta
- `UserContext`: estado global del usuario
- `Backend API`
- `Broker MQTT`
- `localStorage`

---

## Componente principal del panel (`MainDocente.jsx`)

### Funcionalidades principales

| Funcionalidad | Implementación | Endpoint API |
|---------------|----------------|---------------|
| Carga del perfil | `fetchUsuario()` | GET `/api/me` |
| Notificaciones | `fetchNotificaciones()` | GET `/api/notificaciones` |
| Cierre de sesión | `cerrarSesion()` | POST `/api/logout` |
| Historial de notificaciones | `fetchHistorialNotificaciones()` | GET `/api/notificaciones/historial` |

Se implementa un sistema de actualización de notificaciones cada 10 segundos usando `setInterval`.

### Navegación por pestañas

Cuatro pestañas controladas por `pestanaActiva`:

1. **mensajes** – gestión de mensajes
2. **horario** – configuración de horarios de atención
3. **notificaciones** – historial de notificaciones
4. **configuracion** – ajustes de cuenta

---

## Barra lateral del docente (`SidebarDocente.jsx`)

### Gestión de disponibilidad

Sincroniza la disponibilidad entre:

- Componente SidebarDocente
- `UserContext`
- API backend (`PUT /api/update`)

Flujo: `onChange` → `setDisponible()` → API → `fetchUserData()` → actualización de notificaciones.

### Selección de dispositivo

Dos modos:
- **Automático**: selecciona el primer tablero disponible del backend
- **Manual**: permite ingresar un ID de tablero y una IP personalizada de MQTT

Claves guardadas en `localStorage`:

- `tableroManualId`
- `mqttIpPersonalizada`
- `usarIpPersonalizada`

---

## Gestión de sesión y almacenamiento

### Limpieza de sesión al cerrar:

```js
await fetch("/api/logout", { method: "POST", headers: { Authorization: `Bearer ${token}` } });
localStorage.setItem("logout-event", Date.now());
localStorage.removeItem("token");
localStorage.removeItem("tableroManualId");
```

### Persistencia entre sesiones:

- `tableroManualId` → ID del tablero
- `mqttIpPersonalizada` → IP del broker MQTT (WebSocket)
- `usarIpPersonalizada` → booleano

---

## Sistema de notificaciones en tiempo real

### Componentes de notificación:

| Componente | Ubicación | Función |
|------------|------------|----------|
| Campana | Encabezado | Muestra el contador de notificaciones |
| Dropdown | Overlay superior | Lista de notificaciones activas |
| Historial | Pestaña "notificaciones" | Lista completa de notificaciones |

### Estado y gestión de notificaciones

Se mantienen dos arreglos:

- `notificaciones`: activas y no leídas
- `historialNotificaciones`: historial completo

Al marcar como leída, se envía `PUT /api/notificaciones/:id/leida` y se elimina de la lista activa.

---

Este diseño permite a los docentes interactuar fácilmente con el sistema, manejar dispositivos LED, y mantenerse informados en tiempo real.
