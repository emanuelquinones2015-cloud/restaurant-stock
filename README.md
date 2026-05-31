# 🍽️ RestaurantStock

Aplicación para gestión de stock de restaurante, construida con React.

---

## 🚀 Cómo correrla localmente

### Requisitos
- Node.js 16 o superior → https://nodejs.org

### Pasos

```bash
# 1. Instalar dependencias
npm install

# 2. Iniciar la app
npm start
```

Se abre automáticamente en: **http://localhost:3000**

---

## 🌐 Deploy gratuito en Vercel (recomendado)

1. Creá una cuenta en https://vercel.com (con tu cuenta de GitHub)
2. Subí esta carpeta a un repositorio de GitHub
3. En Vercel → "Add New Project" → importá el repositorio
4. Hacé clic en **Deploy** — ¡listo!

Vercel detecta automáticamente que es un proyecto React (Create React App).

---

## 📱 Agregar a la pantalla de inicio (PWA)

Una vez publicada en Vercel:
- **iPhone (Safari)**: botón compartir → "Agregar a pantalla de inicio"
- **Android (Chrome)**: menú → "Agregar a pantalla de inicio"

---

## 🌐 Deploy en Netlify (alternativa)

1. Ejecutá `npm run build` → genera la carpeta `/build`
2. Entrá a https://netlify.com → arrastrá la carpeta `/build`
3. ¡Tu app queda publicada al instante!

---

## 📦 Funcionalidades

- **Stock**: tabla completa con filtros por categoría y búsqueda
- **Movimientos**: historial de entradas y salidas
- **Alertas**: productos por debajo del stock mínimo
- Agregar, editar y eliminar productos
- Registrar movimientos (entrada/salida) con nota

---

## 🗂️ Estructura del proyecto

```
restaurant-stock/
├── public/
│   ├── index.html
│   └── manifest.json      ← configuración PWA
├── src/
│   ├── App.js             ← componente principal
│   ├── index.js           ← punto de entrada
│   └── index.css          ← estilos globales
├── package.json
└── README.md
```
