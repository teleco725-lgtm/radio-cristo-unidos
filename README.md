# 📻 Radio Cristo Unidos

> Tu Estación de Fe y Esperanza — Música cristiana, alabanzas y la palabra de Dios las 24 horas.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss)

## 🌐 Enlaces

- **YouTube**: [youtube.com/@cristounidos](https://www.youtube.com/@cristounidos)
- **Twitch**: [twitch.tv/cristounidos](https://www.twitch.tv/cristounidos)
- **Telegram**: [t.me/cristounidos](https://t.me/cristounidos)

## 🚀 Despliegue

### Opción 1: Vercel (Recomendado)

1. Ve a [vercel.com](https://vercel.com) e inicia sesión con tu cuenta de GitHub
2. Haz clic en **"Add New" → "Project"**
3. Selecciona el repositorio `radio-cristo-unidos`
4. Configura:
   - **Framework Preset**: Next.js
   - **Root Directory**: `.` (raíz)
5. Haz clic en **"Deploy"**

### Opción 2: Local

```bash
# Clonar el repositorio
git clone https://github.com/teleco725-lgtm/radio-cristo-unidos.git
cd radio-cristo-unidos

# Instalar dependencias
bun install

# Copiar variables de entorno
cp .env.example .env

# Iniciar base de datos
bun run db:push

# Ejecutar en desarrollo
bun run dev
```

## 📁 Estructura del Proyecto

```
src/
├── app/
│   ├── layout.tsx      # Layout principal (metadatos, fuentes)
│   ├── globals.css     # Estilos globales (tema azul/púrpura)
│   ├── page.tsx        # Página principal del sitio
│   └── api/            # API routes
├── components/
│   └── ui/             # Componentes shadcn/ui
├── hooks/              # Hooks personalizados
└── lib/                # Utilidades y conexión a DB
public/
├── radio-logo.png      # Logo oficial de la radio
└── radio-hero.png      # Imagen de fondo del hero
```

## 🎨 Secciones del Sitio

| Sección | Descripción |
|---------|-------------|
| **Hero** | Logo, título animado, badge "EN VIVO", botones de acción |
| **En Vivo** | Reproductor de Twitch embebido (@cristounidos) |
| **Video** | Video de YouTube embebido |
| **Nosotros** | Información sobre la radio |
| **Footer** | Enlaces a YouTube, Twitch y Telegram |

## 🛠️ Tecnologías

- **Next.js 16** con App Router
- **TypeScript 5**
- **Tailwind CSS 4** + shadcn/ui
- **Framer Motion** para animaciones
- **Prisma ORM** (SQLite)
- **Bun** como runtime de JavaScript

## 📄 Licencia

© 2025 Radio Cristo Unidos. Todos los derechos reservados.