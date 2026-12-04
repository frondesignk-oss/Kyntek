# Costos LED & Regulares

Aplicación móvil-first (SPA en `index.html`) para gestionar costos de insumos, recetas de productos y control de ventas frente al tope de **Monotributo Categoría B** ($17.595.182,74 anuales).

## Estructura del repositorio

- `index.html`: Aplicación completa con 4 pestañas (**Catálogo**, **Insumos**, **ARCA/Métr.**, **Exp./Imp.**) y persistencia en `localStorage`.
- `manifest.json`, `icon-192.png`, `icon-512.png`: Metadatos y recursos para acceso directo / instalación web.
- `.github/workflows/build-apk.yml`: Workflow de GitHub Actions que compila automáticamente `app-debug.apk` en cada push o ejecución manual (`workflow_dispatch`) y lo sube como artefacto `costos-led-regulares-apk`.

## Cómo usar en GitHub

1. Creá un repositorio nuevo en GitHub y subí todos los archivos de esta carpeta (manteniendo `.github/workflows/build-apk.yml`).
2. **GitHub Pages (opcional para abrir en navegador):** Andá a *Settings → Pages*, elegí la rama `main` y la carpeta `/ (root)`.
3. **Compilar APK:** Entrá a la pestaña *Actions* del repositorio, seleccioná **Build Android APK**, tocá *Run workflow* (o hacé un *push*) y descargá el `.apk` desde *Artifacts*.
