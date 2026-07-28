# 🔒 RubaStudio Auth & Mail API

![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)

API Serverless propia desarrollada en TypeScript para la gestión de autenticación, control de sesiones y envío/procesamiento de datos para **RubaStudio**.

🌐 **URL Base de Producción:**  
`https://api-blue-psi-87.vercel.app`

---

## 📌 Tabla de Contenidos
- [Características](#-características)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Endpoints de la API](#-endpoints-de-la-api)
- [Reporte de Pruebas de Integración](#-reporte-de-pruebas-de-integración)
- [Instalación y Uso Local](#-instalación-y-uso-local)
- [Despliegue](#-despliegue)

---

## 🚀 Características
- ⚡ **Arquitectura Serverless:** Alojada y optimizada para la infraestructura de Vercel.
- 🛡️ **Seguridad Avanzada:** Firmado de tokens mediante claves RSA/JWT (`private.key` y `public.key`).
- 🔄 **Gestión de Sesiones:** Renovación de credenciales en `/refresh` y cierre de sesión seguro en `/logout`.
- 🔷 **Tipado Estricto:** Desarrollado íntegramente en **TypeScript**.

---

## 📂 Estructura del Proyecto

```text
RUBAAPI/
├── api/
│   ├── src/
│   │   ├── config/          # Configuración de servicios y entorno
│   │   ├── middlewares/     # Middlewares de Express (Auth, Validación)
│   │   ├── modules/
│   │   │   └── auth/        # Módulo de Autenticación (AuthController, etc.)
│   │   ├── utils/           # Helper functions y utilidades
│   │   └── server.ts        # Punto de entrada principal (TypeScript)
│   ├── .env                 # Variables de entorno locales
│   ├── .gitignore
│   ├── package.json
│   ├── private.key          # Clave privada RSA
│   ├── public.key           # Clave pública RSA
│   ├── tsconfig.json        # Configuración de TypeScript
│   └── vercel.json          # Configuración del motor Serverless de Vercel
└── docs/                    # Evidencia técnica y capturas de prueba
    └── images/
        ├── postman-refresh.png
        ├── postman-logout.png
        └── vercel-deploy.png
```

---

## 📑 Endpoints de la API

### 1. Refrescar Token / Sesión
Genera un nuevo token de acceso a partir de una sesión o *refresh token* válido.

- **Ruta:** `/refresh`
- **Método:** `POST`
- **Headers:** `Content-Type: application/json`

#### Ejemplo de Solicitud (cURL):
```bash
curl -X POST "[https://api-blue-psi-87.vercel.app/refresh](https://api-blue-psi-87.vercel.app/refresh)" \
     -H "Content-Type: application/json" \
     -d '{
       "refreshToken": "TU_REFRESH_TOKEN_AQUI"
     }'
```

#### Respuesta Esperada (`200 OK`):
```json
{
  "status": "success",
  "message": "Token actualizado correctamente",
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### 2. Cerrar Sesión (Logout)
Invalida la sesión actual del usuario final.

- **Ruta:** `/logout`
- **Método:** `POST`
- **Headers:** `Content-Type: application/json`

#### Ejemplo de Solicitud (cURL):
```bash
curl -X POST "[https://api-blue-psi-87.vercel.app/logout](https://api-blue-psi-87.vercel.app/logout)" \
     -H "Content-Type: application/json"
```

#### Respuesta Esperada (`200 OK`):
```json
{
  "status": "success",
  "message": "Sesión cerrada con éxito"
}
```

<details>
<summary>🔍 <b>Ver Respuestas de Error (401 / 500)</b></summary>

#### Error 401 Unauthorized
```json
{
  "status": "error",
  "message": "Token de refresco inválido o expirado"
}
```

#### Error 500 Internal Server Error
```json
{
  "status": "error",
  "message": "Error interno del servidor en AuthController"
}
```
</details>

---

## 🧪 Reporte de Pruebas de Integración

Demostración visual del correcto funcionamiento de las rutas expuestas por `AuthController`:

### 1. Consumo del Endpoint `/refresh` en Postman
![Prueba Refresh Token](./docs/images/postman-refresh.png)

### 2. Consumo del Endpoint `/logout` en Postman
![Prueba Logout](./docs/images/postman-logout.png)

<details>
<summary>📜 <b>Ver Logs de Consumo e Integración (HTTP Payload)</b></summary>

```http
POST /refresh HTTP/1.1
Host: api-blue-psi-87.vercel.app
Content-Type: application/json
User-Agent: PostmanRuntime/7.32.3

HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Access-Control-Allow-Origin: *
Date: Tue, 28 Jul 2026 12:14:00 GMT
Server: Vercel

{
  "status": "success",
  "message": "Token refreshed successfully"
}
```
</details>

### 3. Estado del Despliegue en Vercel
![Estado Vercel](./docs/images/vercel-deploy.png)

---

## 💻 Instalación y Uso Local

1. **Clona el repositorio:**
   ```bash
   git clone [https://github.com/DiegoB-R/RubaStudioAPI.git](https://github.com/DiegoB-R/RubaStudioAPI.git)
   cd RubaStudioAPI/api
   ```

2. **Instala las dependencias:**
   ```bash
   npm install
   ```

3. **Inicia el servidor en entorno de desarrollo:**
   ```bash
   npm run dev
   ```

---

## 📦 Despliegue

Para realizar un despliegue directo a producción en Vercel desde la CLI:

```bash
vercel --prod
```

---
Desarrollado con ❤️ por [DiegoB-R](https://github.com/DiegoB-R).
