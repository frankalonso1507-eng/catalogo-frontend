# Catálogo Front-End con Preact (Actividad 1 - ISD)

Prototipo de aplicación web **Catálogo** desarrollado con **Preact** y **Vite**, que consume una API pública, lista elementos, permite filtrar por texto y muestra el detalle en una ruta secundaria.

## 1. Investigación Técnica (Preact)

* **Modelo de componentes:** Componentes funcionales con JSX y hooks (`useState`, `useEffect`, `useMemo`, etc.), muy parecidos a React, más soporte para `@preact/signals`.
* **Manejo de estado:** Hooks locales, contexto, librerías compatibles con React (`preact/compat`) o Signals reactivos.
* **Enrutamiento:** Enrutadores ligeros como `preact-iso`, `wouter` o `react-router` (mediante `preact/compat`).
* **Renderizado:** CSR (con Vite), además de SSR y SSG en configuraciones o frameworks compatibles.
* **Herramientas de build y ecosistema:** Vite, Rollup o Webpack; ecosistema reducido en el núcleo, pero con capa de compatibilidad (`preact/compat`) para usar muchas librerías de React y comunidad activa.

## 2. Instrucciones de Instalación y Ejecución

```bash
# Clonar el repositorio
git clone [https://github.com/frankalonso1507-eng/catalogo-frontend.git](https://github.com/frankalonso1507-eng/catalogo-frontend.git)
cd catalogo-frontend

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev

# Generar build de producción
npm run build
