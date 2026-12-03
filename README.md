# ROM Icon Studio

Herramienta para personalizar el banner (nombre e ícono) de ROM de Nintendo DS. Los archivos se procesan localmente en el navegador.

## Uso

Abre `dist/index.html` en un navegador, selecciona una ROM `.nds` y cambia el nombre, el ícono o ambos. Descarga la copia generada y conserva la ROM original y una copia de tu partida.

Admite versiones de banner 1, 2, 3 y 0x103 (DSi). Algunos emuladores o accesos directos muestran sus propios metadatos. No es compatible con ROM de otras consolas. No se garantiza compatibilidad con todos los juegos o hardware.

## Publicación con GitHub Pages

El workflow `.github/workflows/deploy.yml` publica `dist/` en GitHub Pages al hacer push a `main` o al ejecutarlo manualmente. En el repositorio, configura **Settings → Pages → Build and deployment → Source: GitHub Actions**. Después revisa la ejecución en **Actions** para obtener la URL publicada.
