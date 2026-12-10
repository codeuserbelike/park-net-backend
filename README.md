# Park-Net API

API REST modular construida con **Python (FastAPI)** y **MongoDB** para la gestión y asignación por sorteo de parqueaderos en conjuntos residenciales (propiedad horizontal).

## Características principales

- **Autenticación y autorización por roles:** registro, login con **JWT (`HS256`)**, contraseñas cifradas con **bcrypt** y endpoints protegidos por rol (`admin` / `residente`).
- **Arquitectura modular con patrón Repository:** separación clara entre `router`, `schemas` (Pydantic), `models`, `service` y acceso a datos desacoplado en `app/shared/repository.py`.
- **Gestión integral de parqueaderos:** CRUD de residentes, gestión de solicitudes y módulo de **sorteo automatizado** por periodo con consulta de asignación individual.
- **Notificaciones por correo:** soporte para envío de notificaciones usando la API de Resend.
- **Seguridad desde el diseño:** incluye modelo de amenazas en `ThreatDragonModels/` creado con **OWASP Threat Dragon**.
- **Documentación interactiva:** Swagger UI (`/docs`) y ReDoc (`/redoc`) generados automáticamente por FastAPI.

## Arquitectura

```mermaid
flowchart LR
    FE[Frontend Vue.js] -->|HTTP / JWT| API[FastAPI Routers]
    API --> SVC[Services]
    SVC --> REPO[Shared Repository]
    REPO --> DB[(MongoDB / Motor Async)]
    SVC --> MAIL[Resend Email API]
```

## Stack tecnológico

- **Backend:** Python, FastAPI, Uvicorn, Pydantic v2 (`pydantic-settings`)
- **Base de datos:** MongoDB con driver asíncrono `Motor` / `PyMongo`
- **Seguridad:** `python-jose` (JWT), `bcrypt`, `passlib`, OWASP Threat Dragon
- **Frontend relacionado:** [park-net-frontend](https://github.com/codeuserbelike/park-net-frontend) (Vue.js)

## Endpoints principales

| Módulo | Método | Ruta | Descripción |
|---|---|---|---|
| **Auth** | `POST` | `/register`, `/token` | Registro de usuario y obtención de token JWT |
| **Auth** | `GET` | `/me`, `/admin-only` | Perfil autenticado y verificación de rol administrador |
| **Residentes** | `GET/POST/PUT/DELETE` | `/` · `/{identifier}` · `/me` | Gestión CRUD de residentes |
| **Solicitudes** | `GET/POST/PUT/DELETE` | `/` · `/me` · `/{request_id}/status` | Creación, consulta y cambio de estado de solicitudes |
| **Sorteo** | `POST/GET/DELETE` | `/execute` · `/{lottery_period}` · `/my-assignment/{lottery_period}` | Ejecución y consulta del sorteo de parqueaderos por periodo |

## Cómo ejecutarlo localmente

### 1. Clonar e instalar dependencias

```bash
git clone https://github.com/codeuserbelike/park-net-backend.git
cd park-net-backend
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configurar variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
MONGODB_URL=mongodb://localhost:27017/park-net
MONGODB_DB_NAME=park-net
SECRET_KEY=tu_clave_secreta_segura
```

### 3. Iniciar el servidor

```bash
uvicorn app.main:app --reload
```

La documentación interactiva quedará disponible en `http://127.0.0.1:8000/docs`.

## Estructura del proyecto

```text
park-net-backend/
├── app/
│   ├── core/            # Configuración, seguridad JWT/bcrypt y dependencias
│   ├── database/        # Conexión asíncrona a MongoDB (Motor)
│   ├── modules/         # Módulos: auth, residentes, solicitudes, sorteo
│   ├── shared/          # Patrón Repository genérico
│   ├── test/            # Scripts de prueba de módulos
│   └── main.py          # Punto de entrada FastAPI y CORS
├── ThreatDragonModels/  # Modelado de amenazas (OWASP Threat Dragon)
├── mongodb-playground/  # Consultas de prueba para MongoDB
└── requirements.txt
```
