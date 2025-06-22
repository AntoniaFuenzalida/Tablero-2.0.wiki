# Interfaz de Administrador

## Archivos fuente relevantes
- `frontend/src/pages/MainAdmin.jsx`
- `frontend/src/components/PanelGestionDocentes.jsx`
- `frontend/src/services/DocenteService.js`

## Propósito y Alcance
La Interfaz de Administrador proporciona un panel integral para que los administradores del sistema gestionen a los docentes y dispositivos LED dentro del sistema Tablero-2.0. Esta interfaz permite ver el estado de registro de los docentes, monitorear su disponibilidad en línea y gestionar asignaciones de dispositivos.

- Para más detalles sobre la gestión de dispositivos LED, ver **Gestión de Dispositivos**.
- Para contexto general sobre la arquitectura del sistema, ver **Arquitectura del Sistema**.

## Estructura Principal del Panel de Administración

La interfaz de administración se basa en el componente `MainAdmin`, que sirve como contenedor principal para todas las funciones administrativas. El dashboard usa un patrón de navegación lateral con paneles de contenido dinámicos.

### Componentes

| Sección       | Propósito                  | Componente                  |
|---------------|----------------------------|-----------------------------|
| `docentes`    | Gestión de docentes        | `PanelGestionDocentes`      |
| `dispositivos`| Gestión de dispositivos    | `PanelGestionDispositivos`  |
| `ayuda`       | Documentación estática     | Contenido estático          |

## Panel de Gestión de Docentes

El componente `PanelGestionDocentes` proporciona una interfaz tabular para ver y gestionar cuentas de docentes. Muestra información completa como:

- Nombre completo y correo electrónico
- Departamento académico
- Estado en línea/desconectado (con indicadores visuales)
- Oficina (si está disponible)
- Acciones

### Estado del Usuario

- 🔵 Verde: Disponible / En línea
- ⚪ Gris: No disponible / Desconectado

## Gestión de Datos e Integración con API

La interfaz de administrador utiliza `DocenteService` para todas las operaciones de datos relacionadas con docentes.

```js
GET /api/docentes // Obtener listado de docentes
```

### Actualización Automática

- **Carga Inicial**: al montar el componente
- **Refresco Periódico**: cada 5 segundos (`setInterval`)
- **Eventos de almacenamiento**: sincronización entre pestañas

## Gestión de Sesión

### Proceso de Cierre de Sesión

- `POST /api/logout`: Notificación al servidor
- `localStorage.setItem('logout-event')`: Coordinación entre pestañas
- `localStorage.removeItem('token')`: Limpieza de token
- `navigate('/login')`: Redirección

### Coordinación Multi-Pestaña

La interfaz escucha cambios en `localStorage` para mantener el estado sincronizado entre varias pestañas del navegador.
