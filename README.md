# 🌿 EcoData Solutions - Sistema de Indicadores de Sostenibilidad

Sistema integral de gestión de indicadores de digitalización y sostenibilidad para **EcoData Solutions S.L.**

## 📖 Descripción

Esta aplicación web permite monitorear, analizar y gestionar indicadores clave relacionados con la transformación digital y las iniciativas de sostenibilidad. Construida con Astro + React con un tema verde sostenible.

## ✨ Características

- 📊 **CRUD completo** de indicadores de sostenibilidad
- 🔍 **Filtros avanzados** por tipo, categoría, ámbito y búsqueda
- 📈 **Dashboard interactivo** con estadísticas y métricas
- 🖼️ **Galería de imágenes** sobre sostenibilidad
- 🎨 **Diseño responsive** con tema verde sostenibilidad
- 🚀 **Arquitectura limpia** con componentes reutilizables

## 🗂️ Estructura del Proyecto

```
src/
├── components/
│   ├── dashboard/        # Dashboard con estadísticas
│   ├── gallery/          # Galería de imágenes
│   ├── indicadores/      # Gestión de indicadores (CRUD)
│   └── ui/               # Componentes UI reutilizables
│       ├── Badge.tsx
│       ├── Button.tsx
│       ├── Card.tsx
│       ├── Feedback.tsx
│       ├── Input.tsx
│       └── Modal.tsx
├── layouts/
│   └── Layout.astro      # Layout principal con navbar y footer
├── pages/
│   ├── index.astro       # Página de inicio con dashboard
│   ├── indicadores.astro # Gestión de indicadores
│   └── galeria.astro     # Galería de imágenes
├── services/
│   └── api.ts            # Cliente API con fetch
└── styles/
    └── theme.ts          # Tema de colores verde sostenibilidad
```

## 🚀 Instalación

```sh
# Clonar el repositorio
git clone <repo-url>
cd sostenibilidad

# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev
```

## ⚙️ Configuración

### Variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
PUBLIC_API_URL=http://localhost:5000
```

### API Endpoints

El frontend se conecta a una API REST con los siguientes endpoints:

- `GET /api/Indicadores` - Listar todos los indicadores
- `GET /api/Indicadores?tipo=X&categoria=Y` - Filtrar indicadores
- `POST /api/Indicadores` - Crear indicador
- `PUT /api/Indicadores/{id}` - Actualizar indicador
- `DELETE /api/Indicadores/{id}` - Eliminar indicador

## 🧞 Comandos

| Comando           | Acción                                     |
| :---------------- | :----------------------------------------- |
| `npm install`     | Instala dependencias                       |
| `npm run dev`     | Inicia servidor en `localhost:4321`        |
| `npm run build`   | Construye para producción en `./dist/`     |
| `npm run preview` | Previsualiza la build localmente           |

## 🛠️ Tecnologías

- **Astro** - Framework principal
- **React** - Componentes interactivos
- **TypeScript** - Tipado estático
- **CSS-in-JS** - Estilos con objetos JS

## 📦 Tipos de Indicadores

- 🌱 **Ambiental** - Indicadores medioambientales
- 👥 **Social** - Indicadores sociales
- 💰 **Económico** - Indicadores económicos
- 💻 **Tecnológico** - Indicadores de digitalización

## 📁 Categorías

- ⚡ Energía
- 💧 Agua
- ♻️ Residuos
- 💨 Emisiones
- 🦋 Biodiversidad
- 🔌 Digitalización

---

Desarrollado para **EcoData Solutions S.L.** | 🌍 Comprometidos con el futuro
