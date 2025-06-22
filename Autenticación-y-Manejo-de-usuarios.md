# Autenticación y Gestión de Usuarios

## Archivos fuente relevantes
- `frontend/src/pages/Login.jsx`
- `frontend/src/pages/Registro.jsx`
- `backend/controllers/verificacionController.js`

## Propósito y Alcance
Este documento cubre el sistema de autenticación y gestión de usuarios de Tablero-2.0, incluyendo registro, inicio de sesión, manejo de tokens JWT y control de acceso basado en roles. El sistema está diseñado para usuarios de la Universidad de Talca, incluyendo verificación de correo institucional.

---

## Arquitectura de Autenticación

### Flujo de Autenticación
```
Usuario -> Registro.jsx/Login.jsx -> Backend API -> verificacionController -> Base de Datos MySQL
       -> SendGrid Email -> UserContext
```

---

### Flujo de Registro

1. Ingresar correo institucional (@alumnos.utalca.cl)
2. `POST /api/enviar-codigo` → `enviarCodigo()`
3. Validación de usuario existente
4. Envío de correo con código de verificación
5. Ingreso de código → `POST /api/verificar-codigo`
6. Verificación correcta
7. Completar formulario de registro → `POST /api/register`

---

### Flujo de Inicio de Sesión

1. Ingreso de credenciales → `POST /api/login`
2. Validación de credenciales
3. Recepción de token JWT
4. Almacenamiento del token: `localStorage.setItem("token")`
5. Llamada a `fetchUserData()`
6. Navegación basada en rol

---

## Sistema de Registro de Usuarios

- Componente: `Registro.jsx`
- Flags:
  - `codigoEnviado`: Muestra formulario de código
  - `verificado`: Muestra formulario de registro
- Validación: Las contraseñas deben coincidir

---

## Sistema de Inicio de Sesión

- Componente: `Login.jsx`
- Lógica:
  - `handleSubmit() → POST /api/login`
  - Almacena `token` y `rol` en `localStorage`
  - Redirección por rol (`admin → /admin`, `docente → /docente`)
- Decodificación:
  - `JSON.parse(atob(data.token.split(".")[1]))`

---

## Manejo del Token JWT

- Almacenamiento:
  - Token JWT en `localStorage["token"]`
  - Rol en `localStorage["rol"]`
- Población del contexto: `fetchUserData()`
- Decodificación client-side

---

## Control de Acceso Basado en Roles

| Rol        | Valor     | Ruta Dashboard | Permisos                             |
|------------|-----------|----------------|--------------------------------------|
| Docente    | "docente" | /docente       | Manejo de disponibilidad y mensajes  |
| Administrador | "admin"   | /admin         | Gestión de usuarios y dispositivos   |

- Selección de rol: dropdown en `Registro.jsx`

---

## Sistema de Verificación de Correo

- Verifica dominio: `@alumnos.utalca.cl`
- Biblioteca: `nodemailer` (SMTP SendGrid)
- Flujo:
  - `enviarCodigo()`: valida dominio, genera código, envía email
  - `verificarCodigo()`: valida código y lo elimina

---

### Implementación

```js
// Configuración SMTP
nodemailer.createTransport({
  host: "smtp.sendgrid.net",
  port: 587,
  auth: {
    user: "apikey",
    pass: process.env.SENDGRID_API_KEY
  }
});
```

- Código temporal almacenado en `codigos = {}`

---

## Características de Seguridad

### Restricción de Dominio

- Registro solo con `@alumnos.utalca.cl`
- Validación cliente + servidor

### Seguridad de Contraseña

- Validación de coincidencia (cliente)
- Hash con `bcrypt` (servidor)
- Transmisión segura (HTTPS)

### Seguridad de Token

- Implementación JWT (id, rol, correo)
- Almacenamiento local
- Expiración automática
- Validación de rol en rutas protegidas

