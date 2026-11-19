# Venta Gamer – API REST

API backend para una tienda online de videojuegos. Permite registrar usuarios, iniciar sesión, administrar productos (con imagen) y crear pedidos, con control de acceso por roles (administrador y cliente).

## Tecnologías

- Node.js + Express
- MongoDB Atlas + Mongoose
- Autenticación con JWT (jsonwebtoken) y contraseñas cifradas con bcryptjs
- Multer para subir imágenes
- dotenv, CORS

## Funcionalidades

- Registro e inicio de sesión de usuarios (token válido por 24 horas)
- Roles: `admin` y `client`
- Productos: listado y detalle público; alta, edición y baja solo para administradores, con subida de imagen
- Pedidos: crear pedido y consultar pedidos (requiere estar logueado)
- Scripts de carga inicial (seed) de usuarios y productos de ejemplo

## Endpoints principales

| Método | Ruta | Acceso |
| --- | --- | --- |
| POST | `/api/users/login` | Público |
| POST | `/api/users` | Público (registro) |
| GET | `/api/users` | Admin |
| GET / PUT | `/api/users/:id` | Usuario logueado |
| DELETE | `/api/users/:id` | Admin |
| GET | `/api/products`, `/api/products/:id` | Público |
| POST / PUT / DELETE | `/api/products` | Admin |
| GET / POST | `/api/orders` | Usuario logueado |

## Cómo ejecutarlo

1. Clonar el repositorio e instalar dependencias:
   ```bash
   npm install
   ```
2. Crear un archivo `.env` en la raíz con:
   ```
   MONGO_URI=tu_cadena_de_conexion_de_mongodb
   JWT_SECRET=una_clave_secreta_larga
   PORT=3001
   ```
3. (Opcional) Cargar datos de ejemplo:
   ```bash
   npm run seed
   node seedProducts.js
   ```
4. Iniciar el servidor:
   ```bash
   npm run dev
   ```

El seed crea dos usuarios de prueba (administrador y cliente) con contraseña de desarrollo. No usar en producción.

## Estructura

```
controllers/   lógica de usuarios, productos y pedidos
middleware/    autenticación (JWT) y subida de archivos
models/        esquemas de User, Product y Order
routes/        definición de rutas
server.js      punto de entrada
```

## Autor

Agustín Mora · Técnico en Informática · Full Stack en formación
