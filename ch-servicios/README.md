# CH Servicios — Catálogo Online

## Cómo subir a Vercel (paso a paso)

### Opción A — Sin instalar nada (más fácil)

1. Entrá a https://vercel.com y creá una cuenta gratis (podés usar tu cuenta de Google)
2. Desde el dashboard, hacé clic en **"Add New Project"**
3. Elegí **"Upload"** (subir archivos)
4. Comprimí esta carpeta entera en un .zip y subila
5. Vercel detecta automáticamente que es un proyecto Vite/React
6. Hacé clic en **"Deploy"**
7. En 2 minutos te da un link como: `ch-servicios.vercel.app`

### Opción B — Con GitHub (recomendado para actualizaciones fáciles)

1. Creá cuenta en https://github.com
2. Creá un repositorio nuevo y subí estos archivos
3. En Vercel, conectá tu cuenta de GitHub
4. Seleccioná el repositorio → Deploy
5. Cada vez que actualices el código en GitHub, Vercel se actualiza solo

---

## Para actualizar productos o precios

Abrí el archivo `src/App.jsx` con cualquier editor de texto (o el Bloc de Notas) y buscá la sección `const productos = [...]`. Ahí podés cambiar nombres, precios y medidas.

## Dominio personalizado (opcional)

En Vercel podés conectar un dominio propio como `catalogo.chservicios.com.ar` de forma gratuita.
