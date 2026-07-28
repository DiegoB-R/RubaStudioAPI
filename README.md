# 🔒 RubaStudio Auth & Mail API

[![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://api-blue-psi-87.vercel.app)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)

API Serverless propia desarrollada en TypeScript para la gestión de autenticación, control de sesiones (JWT firmado con RSA) e integración híbrida (Mashup) con servicios externos para **RubaStudio**.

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
- [Seguridad](#-seguridad)

---

## 🚀 Características

- ⚡ **Arquitectura Serverless:** alojada y optimizada para la infraestructura de Vercel.
- 🔗 **Integración Híbrida (Mashup):** consumo concurrente y asíncrono (`Promise.all`) de la API propia junto con servicios de terceros.
- 🛡️ **Seguridad avanzada:** firmado de tokens mediante claves RSA/JWT (`private.key` / `public.key`, nunca subidas al repositorio).
- 🔄 **Gestión de sesiones:** login, verificación de perfil, renovación silenciosa (`/refresh`) y cierre de sesión seguro (`/logout`).
- ✅ **Validación de esquemas con Zod:** rechazo *fail-fast* de datos malformados antes de llegar a la lógica de negocio.
- 🔷 **Tipado estricto:** desarrollado íntegramente en TypeScript.

---

## 📂 Estructura del Proyecto

```
RubaStudioAPI/
├── src/
│   ├── config/            # Configuración de servicios y entorno
│   ├── middlewares/        # Middlewares de Express (Auth, Validación)
│   ├── modules/
│   │   └── auth/            # AuthController, AuthService, rutas y schemas
│   └── server.ts            # Punto de entrada principal (TypeScript)
├── evidence/                 # Capturas de pantalla del reporte de pruebas
├── .env.example               # Variables de entorno requeridas (sin valores reales)
├── .gitignore
├── package.json
├── tsconfig.json
├── vercel.json                # Configuración del motor Serverless de Vercel
└── README.md
```

> ⚠️ `.env`, `private.key` y `public.key` **no** se versionan — ver [Seguridad](#-seguridad).

---

## 📑 Endpoints de la API

Todos los endpoints viven bajo el prefijo `/api/v1/auth`.

### 1. Iniciar sesión

- **Ruta:** `/api/v1/auth/login`
- **Método:** `POST`
- **Body:** `{ "email": "usuario@dominio.com", "password": "********" }`

```json
{
  "ok": true,
  "message": "Autenticación exitosa.",
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "usuario": { "uid": "...", "email": "usuario@dominio.com", "rol": "admin" }
  }
}
```

### 2. Consultar perfil autenticado

- **Ruta:** `/api/v1/auth/me`
- **Método:** `GET`
- **Headers:** `Authorization: Bearer <accessToken>`

Sin token → `401 Unauthorized`. Con token válido → `200 OK` con los datos decodificados del JWT (`sub`, `email`, `rol`, `iat`, `exp`).

### 3. Renovar token (refresh silencioso)

- **Ruta:** `/api/v1/auth/refresh`
- **Método:** `POST`
- **Requiere:** cookie de sesión `httpOnly` válida

```json
{
  "ok": true,
  "data": { "accessToken": "eyJhbGciOiJSUzI1NiIs..." }
}
```

### 4. Cerrar sesión

- **Ruta:** `/api/v1/auth/logout`
- **Método:** `POST`

```json
{
  "ok": true,
  "message": "Sesión cerrada correctamente."
}
```

Tras el logout, cualquier intento posterior a `/refresh` responde `401 Unauthorized` (cookie ya revocada).

---

## 🧪 Reporte de Pruebas de Integración

Pruebas ejecutadas con Postman contra el entorno de producción (`https://api-blue-psi-87.vercel.app/api/v1/auth`).

### Flujo completo de autenticación

| Caso | Descripción | Evidencia |
|---|---|---|
| 1 | Login exitoso (`200 OK`) | ![Login 200](evidence/04-caso1-login-200-ok.png) |
| 2 | `/auth/me` sin token (`401`) | ![Sin token](evidence/04-caso2-auth-me-sin-token-401.png) |
| 3 | `/auth/me` con Bearer Token (`200 OK`) | ![Con token](evidence/04-caso3-auth-me-con-token-200.png) |
| 4 | Renovación de token — script post-response | ![Refresh script](evidence/04-caso4a-refresh-200-script.png) ![Nuevo token](evidence/04-caso4b-refresh-200-nuevo-token.png) |
| 5 | Cierre de sesión (`200 OK`) | ![Logout](evidence/04-caso5a-logout-200.png) ![Logout sidebar](evidence/04-caso5b-logout-200-sidebar.png) |
| 6 | `/refresh` post-logout (`401`, cookie revocada) | ![Post logout](evidence/04-caso6-refresh-post-logout-401.png) |

### Validación de esquemas (Zod)

| Caso | Descripción | Evidencia |
|---|---|---|
| — | Contraseña por debajo del mínimo (`400`) | ![Password corta](evidence/04-extra-login-400-password-corta.png) |
| — | Typo en el campo `email` (`400`) | ![Email typo](evidence/04-extra-login-400-email-typo.png) |

### Casos adicionales (errores de token)

<details>
<summary>Ver evidencia adicional</summary>

| Caso | Evidencia |
|---|---|
| Login OK en local | ![Local](evidence/04-extra-login-200-local-ok.png) |
| Login OK en producción | ![Producción](evidence/04-extra-login-200-produccion.png) |
| JWT malformado (401) | ![Malformed 1](evidence/04-extra-auth-me-401-jwt-malformed.png) ![Malformed 2](evidence/04-extra-auth-me-401-jwt-malformed-2.png) |
| Error de llave (401) | ![Key error](evidence/04-extra-auth-me-401-key-error.png) |
| Sin token (401) | ![No token](evidence/04-extra-auth-me-401-no-token.png) |

</details>

### Despliegue en Vercel

| Paso | Evidencia |
|---|---|
| Autenticación de la CLI | ![Login CLI](evidence/03-terminal-vercel-login-signed-in.png) ![Authorize device](evidence/03-browser-vercel-authorize-device.png) |
| Selección de proyecto | ![Seleccionar proyecto](evidence/03-terminal-vercel-seleccionar-proyecto.png) |
| Importación vía panel web | ![Import Git Repo](evidence/03-browser-vercel-new-import-git-repo.png) |
| `git push` a GitHub | ![Git push](evidence/03-terminal-git-push-exitoso-github.png) |
| Deploy de vista previa | ![Preview deploy](evidence/03-terminal-vercel-preview-deploy.png) |
| Instalación de dependencias en Vercel | ![npm install](evidence/03-terminal-git-push-npm-install-vercel.png) |
| Deploy exitoso a producción | ![Prod deploy](evidence/03-terminal-vercel-prod-deploy-exitoso.png) |

### Variables de entorno y `.gitignore`

| Descripción | Evidencia |
|---|---|
| `.gitignore` protegiendo archivos sensibles | ![gitignore](evidence/02-gitignore-archivos-protegidos.png) |
| Variable `JWT_PUBLIC_KEYBASE64` marcada como *Sensitive* en Vercel | ![Env var](evidence/02-env-var-jwt-public-key-sensitive.png) |

---

## 💻 Instalación y Uso Local

1. **Clona el repositorio:**

```bash
git clone https://github.com/DiegoB-R/RubaStudioAPI.git
cd RubaStudioAPI
```

2. **Instala las dependencias:**

```bash
npm install
```

3. **Configura las variables de entorno:**

Copia `.env.example` a `.env` y completa los valores (llaves JWT en Base64, credenciales de Firebase, etc.).

4. **Inicia el servidor en desarrollo:**

```bash
npm run dev
```

---

## 📦 Despliegue

El proyecto se despliega en **Vercel** con detección zero-config de Express. Para desplegar directo a producción desde la CLI:

```bash
vercel --prod
```

Las variables de entorno (llaves JWT en Base64, secretos de Firebase, etc.) se configuran desde el panel de Vercel (Project → Settings → Environment Variables), nunca en el código fuente.

---

## 🔐 Seguridad

- Las llaves RSA (`private.key`, `public.key`) y el archivo `.env` **nunca se suben al repositorio** — están listados en `.gitignore` y excluidos del control de versiones.
- Las claves PEM se codifican en Base64 antes de guardarse como variable de entorno, y se decodifican en tiempo de ejecución.
- CORS restringe los orígenes permitidos a una lista blanca explícita, con soporte de credenciales (cookies `httpOnly`).
- Todo el input de las rutas de autenticación se valida con **Zod** antes de tocar la lógica de negocio.

---

Desarrollado con ❤️ por [DiegoB-R](https://github.com/DiegoB-R).
