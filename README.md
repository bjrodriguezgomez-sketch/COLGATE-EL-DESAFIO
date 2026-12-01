# Colgate El Desafío — Súper Sánchez

Web App progresiva (PWA) para la activación en los **14 mostradores de Súper Sánchez**.

## Archivos incluidos
- `index.html`: Aplicación completa (carátula, acceso con PIN por sucursal, bloqueo de folios duplicados, cronómetro a ciegas con ventana dorada cada 20 intentos y exportación de bitácora `.csv`).
- `manifest.json`: Configuración para instalar como app en pantalla de inicio en Android e iOS.
- `sw.js`: Service Worker para funcionamiento sin conexión una vez abierta en tienda.

## Cómo publicar gratis en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo: `colgate-el-desafio`).
2. Sube los archivos `index.html`, `manifest.json` y `sw.js` a la raíz del repositorio.
3. Ve a **Settings → Pages → Build and deployment → Source: Deploy from a branch**, selecciona la rama `main` y carpeta `/ (root)`, y guarda.
4. En menos de 1 minuto tendrás tu URL pública lista para enviar por WhatsApp a los 14 gerentes.
