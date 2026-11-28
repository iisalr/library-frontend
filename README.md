# 📚 Library Frontend

Interfaz web de un sistema personal de gestión de biblioteca: organiza tus libros, lleva el progreso de lectura y consulta estadísticas de lo que has leído.

Este repositorio es el **frontend** (React). El API REST vive en [library-backend](https://github.com/iisalr/library-backend).

🔗 Demo del frontend: https://iisalr.github.io/library-frontend/
> La demo en GitHub Pages solo sirve la interfaz. Los datos vienen del backend, que por defecto corre en `localhost:8080`, así que para verla funcionando debes levantar el backend localmente.

## ✨ Funcionalidades

- **Home**: página de bienvenida con accesos rápidos a las demás secciones.
- **Mi Biblioteca**: listado de todos los libros con búsqueda por título o autor y filtro por estado (`WISHLIST`, `READING`, `COMPLETED`, `DNF`).
- **Leyendo**: libros en curso con barra de progreso y actualización de la página actual.
- **Estadísticas**: totales por estado y páginas leídas, con gráficos (barras y circular).
- Agregar, editar y eliminar libros mediante modales (título, autor, ISBN, portada, género, páginas, rating, notas personales, etc.).

## 🛠️ Tecnologías

- [React](https://react.dev/) 19 (Create React App / `react-scripts` 5)
- [Postman](https://postman-http.com/) para el consumo del API
- [Recharts](https://recharts.org/) para los gráficos
- [lucide-react](https://lucide.dev/) para los íconos
- Despliegue con `gh-pages`

## 📁 Estructura

```
src/
├── components/     # Navigation, BookCard, AddBookModal, EditBookModal
├── pages/          # Home, MyLibrary, CurrentlyReading, Stats
├── services/
│   └── api.js      # Cliente Axios y funciones del API de libros
├── App.jsx         # Navegación entre páginas (estado local)
└── index.js
```

## 🚀 Cómo correrlo localmente

### Requisitos

- Node.js 18 o superior y npm
- El [backend](https://github.com/iisalr/library-backend) corriendo en `http://localhost:8080`

### Pasos

```bash
git clone https://github.com/iisalr/library-frontend.git
cd library-frontend
npm install
npm start
```

La app abre en http://localhost:3000.

> El backend solo acepta peticiones (CORS) desde `http://localhost:3000`, por lo que el frontend debe correr en ese puerto.

### Configurar la URL del API

La URL base está definida en `src/services/api.js`:

```js
const API_URL = 'http://localhost:8080/api';
```

Cámbiala si tu backend corre en otro host o puerto.

## 📜 Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm start` | Servidor de desarrollo en el puerto 3000 |
| `npm run build` | Build de producción en `build/` |
| `npm test` | Ejecuta los tests |
| `npm run deploy` | Publica el build en GitHub Pages |

## 🔌 Endpoints que consume

Todos bajo `/api/books` del backend:

| Método | Ruta | Uso |
| --- | --- | --- |
| GET | `/books` | Listar libros |
| POST | `/books` | Crear libro |
| PUT | `/books/{id}` | Editar libro |
| DELETE | `/books/{id}` | Eliminar libro |
| PATCH | `/books/{id}/status?status=` | Cambiar estado |
| PATCH | `/books/{id}/progress?currentPage=` | Actualizar progreso |
| GET | `/books/currently-reading` | Libros en lectura |
| GET | `/books/stats` | Estadísticas |

Consulta el README del backend para la lista completa.

## 👩‍💻 Autora

**Isabella** — [@iisalr](https://github.com/iisalr)
