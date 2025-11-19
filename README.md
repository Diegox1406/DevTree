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
