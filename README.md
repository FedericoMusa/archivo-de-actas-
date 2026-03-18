# Actas App

Sistema web para el registro, gestión y consulta de actas de inspección ambiental. Desarrollado para uso interno de organismos públicos de la provincia de Mendoza.

## Contexto

Los inspectores de la Dirección de Protección Ambiental labran actas de inspección/constatación en campo. Hasta ahora ese registro era físico o disperso. Este sistema centraliza la información, permite búsquedas por identificador GEDO y controla el acceso por roles.

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | React 18 + Vite + Tailwind CSS |
| Backend | Node.js + Express |
| Base de datos | PostgreSQL vía Supabase |
| Autenticación | JWT implementado a mano |
| Deploy frontend | Vercel |
| Deploy backend | Render |

## Estructura del repositorio

```
actas-app/
├── client/        # React app (Vite)
├── server/        # API REST (Express)
├── shared/        # Validadores y constantes compartidos
└── README.md
```

Cada subcarpeta tiene su propio README con detalle de setup, variables de entorno y decisiones técnicas.

## Decisiones de arquitectura

**¿Por qué JWT propio y no Supabase Auth?**
El backend controla el ciclo de vida completo del token: emisión, validación, expiración y revocación. Esto permite agregar lógica de negocio específica (como el estado de aprobación del usuario) sin depender de la configuración de un servicio externo.

**¿Por qué no hay almacenamiento de archivos?**
El sistema no sube fotos ni PDFs. La vinculación con documentos físicos se resuelve a través del identificador GEDO, que referencia el expediente o IF correspondiente en el sistema documental del gobierno provincial. Esto elimina una capa de complejidad, reduce costos a cero y evita problemas de seguridad asociados al almacenamiento de archivos sensibles en servicios externos.

**¿Por qué separar client, server y shared?**
Monorepo sin herramientas de monorepo. Cada capa se puede deployar, versionar y escalar de forma independiente. `shared/` garantiza que la validación del formato GEDO sea idéntica en frontend y backend sin duplicar código.

**¿Por qué validar el dominio del correo en el backend y no solo en el frontend?**
La validación del frontend es UX, no seguridad. El backend rechaza cualquier registro cuyo correo no termine en `@rcmail.mendoza.gov.ar` independientemente de lo que llegue desde el cliente.

## Roles y acceso

| Rol | Permisos |
|---|---|
| `superadmin` | Todo. Aprueba usuarios, asigna roles, accede a logs |
| `admin` | Crear, editar y eliminar cualquier acta |
| `inspector` | Crear y editar sus propias actas |
| `readonly` | Solo consulta y búsqueda |

El superadmin se crea directamente en base de datos durante el deploy inicial. No existe un flujo de registro para este rol.

## Flujo de registro de usuarios

1. El usuario se registra con su correo `@rcmail.mendoza.gov.ar`
2. La cuenta queda en estado `pendiente`
3. El superadmin aprueba la cuenta y asigna un rol desde el panel de administración
4. El usuario puede ingresar al sistema

## Identificador GEDO

Cada acta puede vincularse a un expediente del sistema GEDO (Sistema de Gestión Documental Electrónica) del Gobierno de Mendoza. El formato esperado es:

```
EX-YYYY-NNNNN-GDEMZA
```

Ejemplo: `EX-2025-00342-GDEMZA`

La validación de este formato se encuentra en `shared/validators/gedo.js` y se aplica tanto en el formulario del cliente como en el endpoint de creación del servidor.

## Setup rápido

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/actas-app.git
cd actas-app

# Instalar dependencias de cada capa
cd client && npm install
cd ../server && npm install

# Configurar variables de entorno
cp client/.env.example client/.env
cp server/.env.example server/.env
# Completar los valores en ambos archivos

# Iniciar en desarrollo
cd server && npm run dev    # Puerto 3001
cd client && npm run dev    # Puerto 5173
```

Ver `client/README.md` y `server/README.md` para el detalle completo de configuración.

## Variables de entorno requeridas

Ver `.env.example` en cada subcarpeta. Las variables críticas son:

- `SUPABASE_URL` y `SUPABASE_KEY` — conexión a la base de datos
- `JWT_SECRET` — clave para firmar los tokens (mínimo 32 caracteres, generada con `openssl rand -hex 32`)
- `ALLOWED_EMAIL_DOMAIN` — dominio permitido para registro (valor: `rcmail.mendoza.gov.ar`)

## Estado del proyecto

- [x] Arquitectura y estructura de carpetas
- [ ] Fase 1: Autenticación y gestión de usuarios
- [ ] Fase 2: CRUD de actas
- [ ] Fase 3: Buscador con filtros
- [ ] Fase 4: Exportación a PDF

## Autor

Desarrollado por [tu nombre] como proyecto técnico personal. El sistema replica un caso de uso real de la administración pública provincial.