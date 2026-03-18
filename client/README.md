# client

Interfaz web de Actas App. React 18 con Vite como bundler y Tailwind CSS para estilos.

## Stack

- **React 18** con hooks y Context API para manejo de estado global
- **Vite** como bundler y servidor de desarrollo
- **Tailwind CSS** para estilos utilitarios
- **React Router v6** para navegación del lado del cliente
- **Axios** para llamadas a la API

## Estructura

```
src/
├── components/     # Piezas reutilizables de UI
│   ├── ui/         # Botones, inputs, badges, modales genéricos
│   └── actas/      # Componentes específicos del dominio
├── pages/          # Una por vista de la aplicación
│   ├── Login.jsx
│   ├── Dashboard.jsx
│   ├── NuevaActa.jsx
│   ├── DetalleActa.jsx
│   ├── Buscador.jsx
│   └── admin/
│       └── Usuarios.jsx
├── hooks/          # Custom hooks (useAuth, useActas, useSearch)
├── services/       # Llamadas a la API REST del servidor
│   ├── authService.js
│   ├── actasService.js
│   └── usuariosService.js
├── context/
│   └── AuthContext.jsx   # Usuario logueado, rol y JWT
└── utils/
    └── formatters.js     # Fechas, estados, formateo de GEDO
```

## Variables de entorno

Crear un archivo `.env` en esta carpeta con:

```env
VITE_API_URL=http://localhost:3001/api
```

En producción (Vercel) agregar la URL del backend desplegado en Render.

## Setup

```bash
npm install
npm run dev       # Servidor de desarrollo en http://localhost:5173
npm run build     # Build de producción en /dist
npm run preview   # Preview del build
```

## Manejo de autenticación

El JWT se almacena en memoria a través de `AuthContext`. No se usa `localStorage` para evitar vulnerabilidades XSS. Al recargar la página el usuario debe volver a autenticarse.

`AuthContext` expone:

```javascript
const { user, token, login, logout, isLoading } = useAuth()
```

Todas las llamadas a la API incluyen el token en el header `Authorization: Bearer <token>` a través de un interceptor de Axios configurado en `services/api.js`.

## Protección de rutas

Las rutas protegidas usan un componente `PrivateRoute` que redirige a `/login` si no hay sesión activa, y a `/unauthorized` si el rol del usuario no tiene permiso para esa vista.

```jsx
<Route path="/admin/usuarios" element={
  <PrivateRoute roles={['superadmin']}>
    <Usuarios />
  </PrivateRoute>
} />
```

## Validación del identificador GEDO

El formulario de nueva acta valida el campo GEDO usando la función compartida de `shared/validators/gedo.js`. El formato esperado es `EX-YYYY-NNNNN-GDEMZA`. Si el formato es incorrecto se muestra un error inline antes de permitir el envío.

## Deploy en Vercel

El deploy se hace automáticamente desde la rama `main`. Configurar en el dashboard de Vercel:

- **Root directory**: `client`
- **Build command**: `npm run build`
- **Output directory**: `dist`
- **Variable de entorno**: `VITE_API_URL` con la URL del backend en Render