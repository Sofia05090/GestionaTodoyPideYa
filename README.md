# Gestiona Todo / Pida Ya

Plataforma web para restaurantes con dos partes: un panel de administración para gestionar el menú y los pedidos, y una vista para clientes que se abre al escanear un código QR en la mesa para hacer su pedido y seguirlo en tiempo real.

## Funcionalidades

**Panel de administración (Gestiona Todo)**
- Inicio de sesión seguro con sesión de 8 horas.
- Dashboard con gráficas de ventas y pedidos (Recharts).
- Gestión del menú: crear, editar, eliminar platos y subir una imagen por plato.
- Activar o desactivar la disponibilidad de un plato sin borrarlo.
- Vista de pedidos activos con actualización automática cada 30 segundos y cambio de estado (pendiente, preparando, listo, entregado).
- Edición del perfil del administrador.

**Vista del cliente (Pida Ya)**
- Menú filtrado por categorías, con solo los platos disponibles.
- Carrito de compras con estado global (Context API).
- Creación de pedido con nombre y número de mesa.
- Seguimiento del estado del pedido con actualización cada 3 segundos. El cliente conserva su acceso mediante un token válido por 7 días.

## Tecnologías

| Capa | Tecnologías |
|------|-------------|
| Frontend | React 19, Vite, React Router DOM v7, Recharts, Lucide React, CSS nativo |
| Backend | Node.js, Express.js v5, JSON Web Token, Bcrypt.js, Multer, Express Rate Limit |
| Base de datos | MySQL 8, diseño normalizado en 3FN |
| Infraestructura | Docker, Docker Compose, Nginx (servidor de estáticos y proxy inverso), Certbot (HTTPS), Hostinger |

## Arquitectura

La aplicación corre en un VPS de Hostinger con servicios orquestados por Docker Compose:

```
Navegador
   │ HTTPS (443)
   ▼
Nginx ── sirve los archivos estáticos de React
   │ proxy /api y /uploads
   ▼
Backend (Node.js + Express 5, :5000)
   │ red interna de Docker
   ▼
MySQL 8

Certbot renueva automáticamente los certificados SSL.
Volumen Docker: imágenes de los platos (/uploads/platos/)
```

La carpeta `backend/src/modulos/` sigue el patrón *screaming architecture*: cada módulo agrupa sus rutas, controlador, servicio y repositorio.

## Estructura del proyecto

```
proyecto/
├── .github/
├── backend/
│   ├── datos-soporte/
│   ├── imagenes/
│   ├── node_modules/        # dependencias instaladas con npm
│   └── src/
│       ├── configuracion/
│       ├── imagenes\platos/
│       ├── middleware/      # funciones intermedias de Express
│       └── modulos/
│           ├── autenticacion/   # login y registro de administradores, perfil del admin
│           ├── inventario/
│           ├── menu/            # CRUD de platos, disponibilidad y menú público para clientes
│           ├── pedidos/         # crear pedidos, consultar por token, listar y cambiar estado
│           └── soporte/
├── db/                      # scripts SQL (01-esquema.sql, 02-datos.sql)
├── frontend/
│   ├── dist/                # build generado por Vite
│   ├── node_modules/        # dependencias instaladas con npm
│   ├── public/              # archivos estáticos
│   └── src/
│       ├── assets/          # recursos estáticos (imágenes, íconos)
│       ├── componentes/     # componentes reutilizables
│       ├── configuracion/
│       ├── contexto/        # Context API (por ejemplo, CarritoContext)
│       ├── hooks/           # hooks personalizados
│       └── servicios/       # llamadas a la API
├── nginx/
└── scripts/
```

## Autor

[Laura Cardona y Ana Rueda]