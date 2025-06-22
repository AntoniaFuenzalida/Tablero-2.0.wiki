## 📄 Purpose and Scope

Este documento cubre los aspectos técnicos de configuración del sistema **MascotasID**, incluyendo:

- Gestión de dependencias (frontend)
- Configuración del entorno de desarrollo
- Herramientas de construcción (build tools)
- Framework de estilos
- Framework de testing
- Estructura de archivos relevantes

---

## 📁 Project Structure Overview

El sistema MascotasID se divide en dos aplicaciones separadas: **frontend** y **backend**.

- Cada aplicación tiene su propia gestión de dependencias (`package.json`)
- Separación de entorno (env)
- Servicios externos como Leaflet y MapBox para mapas

---

## 🔧 Frontend Configuration

### Archivos Relevantes

- `frontend/package.json`
- `frontend/package-lock.json`
- `frontend/src/index.css`
- `tailwind.config.js`
- `postcss.config.js`

---

## 🔗 API Endpoints y Conexiones

- Comunicación HTTP mediante **Axios**
- Endpoints definidos en `services/`
- Conexión a backend en `localhost:3001` (en dev)

---

## 📦 Frontend Dependencies

| Paquete                  | Versión   | Propósito                                   |
|--------------------------|-----------|---------------------------------------------|
| react                    | ^19.1.0   | Framework principal                         |
| react-dom                | ^19.1.0   | Renderizado DOM                             |
| react-router-dom         | ^7.5.3    | Enrutamiento cliente                        |
| react-scripts            | ^5.0.1    | Sistema de construcción CRA                 |
| axios                    | ^1.9.0    | Cliente HTTP                                |
| jwt-decode               | ^4.0.0    | Decodificación de tokens JWT                |
| leaflet                  | ^1.9.4    | Librería de mapas                           |
| react-leaflet            | ^5.0.0    | Componentes React para Leaflet              |
| mapbox-gl                | ^3.12.0   | Mapas interactivos (Mapbox)                 |
| maplibre-gl              | ^2.4.0    | Alternativa open-source a Mapbox            |
| react-map-gl             | ^8.0.4    | Wrapper React para Mapbox GL                |
| qrcode.react             | ^4.2.0    | Generación de QR en React                   |
| react-qr-code            | ^2.0.15   | Alternativa QR                              |
| mqtt                     | ^5.12.1   | Comunicación en tiempo real (MQTT)          |

---

## 🧪 Testing Configuration

| Paquete                          | Versión   | Propósito                                    |
|----------------------------------|-----------|----------------------------------------------|
| @testing-library/react           | ^16.3.0   | Testing de componentes React                 |
| @testing-library/jest-dom        | ^6.6.3    | Matchers personalizados para Jest            |
| @testing-library/dom             | ^10.4.0   | Utilidades de prueba DOM                     |
| @testing-library/user-event      | ^13.5.0   | Simulación de eventos del usuario            |
| jest                             | CRA       | Test Runner principal (CRA)                  |

---

## 🎨 Styling y Asset Configuration

### Herramientas

| Herramienta      | Propósito                    |
|------------------|------------------------------|
| tailwindcss      | Framework de CSS             |
| postcss          | Procesamiento CSS            |
| autoprefixer     | Prefijos CSS automáticos     |

### Importación en `index.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
@import "leaflet/dist/leaflet.css";

body {
  font-family: 'Inter', sans-serif;
}
```

---

## 🏗️ Build and Development Configuration

```json
"scripts": {
  "start": "react-scripts start",
  "build": "react-scripts build",
  "test": "react-scripts test",
  "eject": "react-scripts eject"
}
```

---

## 🌐 Browser Support (browserslist)

- **Producción**: `>0.2%, not dead, not op_mini all`
- **Desarrollo**: últimas versiones de Chrome, Firefox, Safari

---

## 🛠️ Specialized Libraries and Utilities

| Paquete             | Propósito                                       |
|---------------------|-------------------------------------------------|
| html-to-image       | Exportar DOM como imagen (QRs)                  |
| web-vitals          | Métricas de rendimiento                        |
| tablero2.0 (local)  | Dependencia autoreferenciada en desarrollo     |

---


Application Entry Point and Routing

![image](https://github.com/user-attachments/assets/8364b894-fc91-4d7d-89ae-ad19cd905128)


Main Application Flow

![image](https://github.com/user-attachments/assets/a0bbd7c8-a5f1-4f9a-ad13-3f73529b7e40)

Context provider structure

![image](https://github.com/user-attachments/assets/869c6282-c8db-4a15-bb2b-b2f3df4f2845)

Dependences

![image](https://github.com/user-attachments/assets/8ca553ac-e4e9-444c-bd28-9454ea7e1e91)
