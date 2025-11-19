# DevTree 🌳

Plataforma para crear tu página de perfil personalizada con todos tus enlaces sociales en un solo lugar, similar a Linktree.

## ✨ Características

- 🔐 Sistema de autenticación completo (registro, login, JWT)
- 👤 Perfil personalizable con foto y descripción
- 🔗 Gestión de enlaces a redes sociales (GitHub, LinkedIn, YouTube, etc.)
- 📱 URL única personalizada para cada usuario (`devtree.app/tu-handle`)
- 🎨 Drag & drop para reordenar enlaces
- 👥 Sistema de seguimiento entre usuarios (followers/following)
- 🔍 Búsqueda de usuarios por handle
- ☁️ Subida de imágenes de perfil a Cloudinary
- 📊 Preview en tiempo real de tu perfil

## 🚀 Inicio Rápido

### Prerrequisitos

- Node.js v18+ 
- npm o yarn
- MongoDB (local o Atlas)
- Cuenta de Cloudinary (para subida de imágenes)

### Instalación

1. **Clonar el repositorio:**
```bash
git clone https://github.com/tu-usuario/devtree.git
cd devtree
```

2. **Configurar Backend:**
```bash
cd backend
npm install
```

Crear archivo `.env` en `backend/`:
```env
DATABASE_URL=mongodb://localhost:27017/devtree
# o MongoDB Atlas: mongodb+srv://user:pass@cluster.mongodb.net/devtree

FRONTEND_URL=http://localhost:5173
JWT_SECRET=tu_clave_secreta_muy_segura

CLOUDINARY_NAME=tu_cloudinary_name
CLOUDINARY_API_KEY=tu_api_key
CLOUDINARY_API_SECRET=tu_api_secret
```

3. **Configurar Frontend:**
```bash
cd ../frontend
npm install
```

Crear archivo `.env` en `frontend/`:
```env
VITE_API_URL=http://localhost:4000/api
```

### Ejecución en Desarrollo

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
# Servidor corriendo en http://localhost:4000
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
# App corriendo en http://localhost:5173
```

## 📦 Build para Producción

### Backend
```bash
cd backend
npm run build
npm start
```

### Frontend
```bash
cd frontend
npm run build
# Los archivos estáticos quedan en dist/
```

## 🛠️ Stack Tecnológico

### Backend
- **Node.js** + **TypeScript**
- **Express** - Framework web
- **MongoDB** + **Mongoose** - Base de datos
- **JWT** - Autenticación
- **Cloudinary** - Almacenamiento de imágenes
- **bcrypt** - Hash de contraseñas
- **Express Validator** - Validación de datos

### Frontend
- **React 18** + **TypeScript**
- **Vite** - Build tool y dev server
- **React Router DOM** - Enrutamiento
- **TanStack Query** (React Query) - Manejo de estado del servidor
- **React Hook Form** - Formularios
- **Tailwind CSS** - Estilos
- **Headless UI** - Componentes accesibles
- **DND Kit** - Drag and drop
- **Axios** - Cliente HTTP
- **Sonner** - Notificaciones toast
