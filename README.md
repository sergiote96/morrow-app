# Morrow

Aplicación PWA para gestionar suscripciones y visualizar renovaciones.

## Publicación

El workflow de GitHub Actions publica automáticamente el contenido de la raíz en GitHub Pages al hacer push a `main`.

1. En GitHub, abre **Settings → Pages**.
2. En **Build and deployment**, selecciona **GitHub Actions** como source.
3. Espera a que termine el workflow **Deploy Morrow to GitHub Pages**.
4. La URL será `https://sergiote96.github.io/morrow-app/`.

## Instalar en iPhone

Abre la URL con Safari → Compartir → Añadir a pantalla de inicio.

Los datos se guardan en localStorage del navegador. Exporta una copia JSON desde Ajustes antes de borrar datos o cambiar de dispositivo. La aplicación no tiene backend ni sincronización entre dispositivos.
