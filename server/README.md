# server

API REST de Actas App. Node.js con Express, autenticación JWT y conexión a Supabase (PostgreSQL).

## Stack

- **Node.js + Express** como servidor HTTP
- **Supabase JS Client** para queries a PostgreSQL
- **jsonwebtoken + bcryptjs** para autenticación
- **express-validator** para validación de inputs
- **helmet + cors** para seguridad básica de la API

## Estructura

```
src/
├── routes/
│   ├── auth.routes.js        # POST /auth/register, /auth/login
│   ├── actas.routes.js       # CRUD de actas
│   └── usuarios.routes.js    # Gestión de usuarios (admin)
├── controllers/
│   ├── auth.controller.js
│   ├── actas.controller.js
│   └── usuarios.controller.js
├── middleware/
│   ├── verifyToken.js        # Valida JWT en cada request protegida
│   ├── checkRole.js          # Verifica que el rol tenga permiso
│   └── validateDomain.js     # Rechaza correos fuera del dominio permitido
├── models/
│   ├── actas.model.js        # Queries de actas a Supabase
│   └── usuarios.model.js     # Queries de usuarios a Supabase
├── config/
│   └── supabase.js           # Cliente de Supabase inicializado
└── utils/
    └── jwt.js                # Generación y verificación de tokens
app.js                        # Express + middlewares globales
server.js                     # Entry point, escucha en puerto
```

## Variables de entorno

Crear un archivo `.env` en esta carpeta con:

```env
PORT=3001
NODE_ENV=development

# Base de datos
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_KEY=your-supabase-anon-key

# Autenticación
JWT_SECRET=genera-con-openssl-rand-hex-32
JWT_EXPIRES_IN=8h

# Seguridad
ALLOWED_EMAIL_DOMAIN=rcmail.mendoza.gov.ar
CLIENT_URL=http://localhost:5173
```

## Setup

```bash
npm install
npm run dev     # Servidor con nodemon en http://localhost:3001
npm start       # Producción
```

## Endpoints

### Auth

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| POST | `/api/auth/register` | Registra un nuevo usuario (estado: pendiente) | Público |
| POST | `/api/auth/login` | Login, devuelve JWT | Público |

### Actas

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| GET | `/api/actas` | Lista actas con filtros opcionales | Autenticado |
| GET | `/api/actas/:id` | Detalle de un acta | Autenticado |
| POST | `/api/actas` | Crea una nueva acta | inspector, admin, superadmin |
| PUT | `/api/actas/:id` | Edita un acta | inspector (propia), admin, superadmin |
| DELETE | `/api/actas/:id` | Elimina un acta | admin, superadmin |

### Usuarios

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| GET | `/api/usuarios` | Lista todos los usuarios | superadmin |
| PATCH | `/api/usuarios/:id/aprobar` | Aprueba un usuario pendiente | superadmin |
| PATCH | `/api/usuarios/:id/rol` | Cambia el rol de un usuario | superadmin |
| DELETE | `/api/usuarios/:id` | Desactiva una cuenta | superadmin |

## Flujo de autenticación

1. El cliente envía `POST /api/auth/login` con `{ email, password }`
2. El servidor verifica la contraseña con `bcrypt.compare`
3. Si el usuario está en estado `pendiente`, devuelve `403` con mensaje descriptivo
4. Si todo es válido, firma un JWT con `{ id, email, rol }` y lo devuelve
5. El cliente incluye el token en cada request posterior: `Authorization: Bearer <token>`
6. El middleware `verifyToken` valida la firma y adjunta el payload a `req.user`

## Seguridad

- **Helmet**: headers HTTP de seguridad en todas las respuestas
- **CORS**: solo acepta requests desde `CLIENT_URL`
- **Rate limiting**: máximo 100 requests por IP por 15 minutos (configurable)
- **Validación de dominio**: `validateDomain.js` rechaza registros fuera de `@rcmail.mendoza.gov.ar`
- **Passwords**: hasheados con `bcrypt` (salt rounds: 12)
- **JWT**: expira en 8 horas. No existe endpoint de refresh — al expirar el usuario vuelve a loguearse

## Deploy en Render

- **Build command**: `npm install`
- **Start command**: `npm start`
- **Variables de entorno**: cargar todas las del `.env` en el dashboard de Render
- El free tier de Render pone el servicio a dormir tras 15 minutos de inactividad. El primer request tarda ~30 segundos en despertar.