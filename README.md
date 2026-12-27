# 🧠 Mindpath Neuro — Plataforma de Telemedicina & Gestión Clínica

[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.3-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8?style=flat-square&logo=pwa&logoColor=white)](https://vite-pwa-org.netlify.app/)
[![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=node.js&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/DB-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Groq AI](https://img.shields.io/badge/AI-Groq_SDK-F55036?style=flat-square)](https://groq.com/)

> **Arquitectura:** Full-Stack PWA (SPA React 19 + API REST Express 5 + MySQL)  
> **Enfoque:** Telemedicina en tiempo real (WebRTC / ZegoCloud) para salud mental y neurología con asistencia de IA para notas clínicas SOAP  
> **Seguridad:** JWT, bcryptjs, Google OAuth 2.0 y rutas protegidas por rol

**Mindpath Neuro** es una plataforma integral de telemedicina y gestión clínica diseñada para profesionales de la salud mental y neurología. Conecta pacientes con especialistas, habilita **videoconsultas en tiempo real** y centraliza historiales clínicos, citas, reportes PDF y administración operativa.

---

## 🌟 Características Principales

### 🩺 Telemedicina y Gestión Clínica
- **Videoconsultas en tiempo real:** integración con **ZegoCloud UIKit (WebRTC)** para sesiones remotas entre médico y paciente.
- **Asistente de IA clínico:** integración con **Groq SDK** para apoyar la generación de resúmenes clínicos estructurados (**SOAP**).
- **Historiales, citas y recordatorios:** gestión de agenda clínica, categorías/historial de notas y seguimiento de pacientes.
- **Exportación documental:** generación de documentos PDF desde frontend (`@react-pdf/renderer`) y backend (`pdfkit`).

### 📱 Experiencia PWA y Panel Administrativo
- **Aplicación instalable (PWA):** soporte de instalación en móvil y escritorio con `vite-plugin-pwa` y `workbox-window`.
- **Analítica y theming:** dashboard con gráficos (`recharts`), modo oscuro nativo y personalización dinámica con variables CSS.
- **Control por roles:** navegación protegida en cliente (`ProtectedRoute`) y validación en backend con JWT.

### 🔐 Autenticación y Seguridad
- **Inicio de sesión dual:** credenciales locales cifradas con `bcryptjs` (10 rondas) o **Google OAuth 2.0** (`google-auth-library`).
- **Tokens stateless (JWT):** sesiones firmadas con expiración controlada e interceptores Axios en frontend.
- **Recuperación de cuentas:** envío de correos vía `nodemailer`.

---

## 🏗️ Arquitectura

```mermaid
graph LR
    SPA["Frontend PWA - React 19 + Zustand"] -->|Axios + JWT| API["Backend API - Express 5"]
    SPA -->|WebRTC| ZEGO["ZegoCloud UIKit"]
    ZEGO -->|WebRTC| SPA
    API --> DB[("MySQL - mysql2")]
    API --> GROQ["Groq SDK - Resumenes SOAP"]
    API --> MAIL["Nodemailer"]
```

---

## 🛠️ Stack Tecnológico

### Frontend (`frontend/`)
- **Framework:** React 19 + Vite 7 + PWA (`vite-plugin-pwa`).
- **Estado y enrutamiento:** Zustand 5, React Router DOM 7.
- **Estilos e iconos:** Tailwind CSS 3, `lucide-react`.
- **Funcionalidades clave:** `@zegocloud/zego-uikit-prebuilt`, `@react-pdf/renderer`, `@react-oauth/google`, `recharts`, `react-datepicker`, `axios`.

### Backend (`backend/`)
- **Runtime y Framework:** Node.js (CommonJS) + Express 5.
- **Base de Datos:** MySQL (`mysql2`).
- **Seguridad:** `jsonwebtoken`, `bcryptjs`, `google-auth-library`, `cors`.
- **Servicios y utilidades:** `groq-sdk`, `nodemailer`, `multer`, `pdfkit`, `axios`, `dotenv`.

---

## 📁 Estructura del Repositorio

```text
mindpath-neuro/
├── frontend/                   # SPA/PWA en React 19 + Vite + Zustand
│   └── src/
│       ├── api/                # Clientes HTTP con interceptores JWT
│       ├── components/         # Componentes UI y videoconsulta
│       ├── hooks/              # Hooks personalizados
│       ├── layouts/            # Estructuras protegidas por rol
│       ├── pages/              # Vistas de paciente, doctor y admin
│       └── store/              # Estado global (Zustand)
├── backend/                    # API REST en Express 5 + MySQL
│   ├── config/                 # Configuración de BD y servicios
│   ├── controllers/            # Lógica de negocio por módulo
│   ├── middlewares/            # Autenticación JWT y roles
│   ├── migrations/             # Migraciones de esquema
│   ├── routes/                 # Endpoints REST
│   ├── services/               # Integraciones (IA, correo, etc.)
│   ├── setupDB.js              # Inicialización automática de la BD
│   ├── verify_and_sync_db.js   # Sincronización de esquema (npm run sync-db)
│   └── server.js               # Punto de entrada (puerto 3000)
├── docs/                       # Documentación técnica, manuales y SQL
│   ├── sql/                    # Scripts SQL de actualización incremental
│   ├── GUIA_EXPLICATIVA_SISTEMA.md
│   └── SPRINT_42_MODELO_REEMBOLSO.md
└── scripts/                    # Utilidades de diagnóstico y migración (JS)
```

---

## 🚀 Guía Rápida de Inicio

### Requisitos previos
- **Node.js** (`v18+`, `v20+` o `v22+`) y **npm**.
- **MySQL** (puerto por defecto `3306`).
- Credenciales de **Google Cloud OAuth** y **Groq API** (opcional si no se usa IA en local).

### 1. Clonar el repositorio
```bash
git clone https://github.com/Jesus64000/mindpath-neuro.git
cd mindpath-neuro
```

### 2. Backend (`http://localhost:3000`)
```bash
cd backend
npm install
# Configura backend/.env (ver tabla inferior)
node setupDB.js       # Crea mindpath_db, tablas e índices iniciales
npm run dev           # Arranca el servidor en desarrollo
```

> Para sincronizar cambios posteriores de esquema: `npm run sync-db`

### 3. Frontend (`http://localhost:5173`)
```bash
cd ../frontend
npm install
# Configura frontend/.env con VITE_API_URL y llaves públicas requeridas
npm run dev
```

---

## ⚙️ Variables de Entorno (`backend/.env`)

| Variable | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `PORT` | Puerto del servidor backend | `3000` |
| `NODE_ENV` | Entorno de ejecución | `development` |
| `DB_HOST` | Host de MySQL | `localhost` |
| `DB_USER` | Usuario de MySQL | `root` |
| `DB_PASSWORD` | Contraseña de MySQL | `tu_password` |
| `DB_NAME` | Nombre de la base de datos | `mindpath_db` |
| `DB_PORT` | Puerto de MySQL | `3306` |
| `JWT_SECRET` | Secreto para firmar JWT (mín. 32 caracteres) | `tu_secreto_seguro` |
| `ENCRYPTION_KEY` | Clave para cifrado interno de datos | `tu_clave_de_cifrado_segura` |
| `GROQ_API_KEY` | API key de Groq para resúmenes SOAP | `tu_api_key_de_groq` |
| `GOOGLE_CLIENT_ID` | Client ID de Google OAuth 2.0 | `xxxx.apps.googleusercontent.com` |

---

## 📖 Directorio de Documentación

| Documento | Descripción |
| :--- | :--- |
| [`docs/DOCUMENTACION_COMPLETA.md`](docs/DOCUMENTACION_COMPLETA.md) | Documentación técnica integral del sistema. |
| [`docs/architecture_summary.md`](docs/architecture_summary.md) | Resumen de arquitectura y decisiones de diseño. |
| [`docs/manual_instalacion.md`](docs/manual_instalacion.md) | Guía detallada de instalación. |
| [`docs/guia_actualizacion.md`](docs/guia_actualizacion.md) | Procedimiento de actualización y migraciones. |
| [`docs/db_mindpath.sql`](docs/db_mindpath.sql) | Esquema SQL de referencia. |
| [`docs/GUIA_EXPLICATIVA_SISTEMA.md`](docs/GUIA_EXPLICATIVA_SISTEMA.md) | Explicación funcional de módulos y flujos. |
| [`docs/SPRINT_42_MODELO_REEMBOLSO.md`](docs/SPRINT_42_MODELO_REEMBOLSO.md) | Especificación del modelo de reembolso. |

---

<p align="center">
  <b>Jesus Paz</b> · <a href="https://github.com/Jesus64000">GitHub</a> · <a href="https://www.linkedin.com/in/jesus-paz-32b69b204/">LinkedIn</a>
</p>
