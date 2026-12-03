# ROM Icon Studio

Herramienta para personalizar el banner (nombre e ícono) de ROM de Nintendo DS. Los archivos se procesan localmente en el navegador.

## Uso

Abre `dist/index.html` en un navegador, selecciona una ROM `.nds` y cambia el nombre, el ícono o ambos. Descarga la copia generada y conserva la ROM original y una copia de tu partida.

Admite versiones de banner 1, 2, 3 y 0x103 (DSi). Algunos emuladores o accesos directos muestran sus propios metadatos. No es compatible con ROM de otras consolas. No se garantiza compatibilidad con todos los juegos o hardware.

## Publicación con GitHub Pages

El workflow `.github/workflows/deploy.yml` publica `dist/` en GitHub Pages al hacer push a `main` o al ejecutarlo manualmente. En el repositorio, configura **Settings → Pages → Build and deployment → Source: GitHub Actions**. Después revisa la ejecución en **Actions** para obtener la URL publicada.

## Crear un parche combinado

Selecciona **Crear parche combinado**, carga la ROM original y su parche `.xdelta` y aplica este último. Después elige un ícono, un nombre o ambos y crea el parche combinado. El nuevo parche se verifica aplicándolo de nuevo a la ROM original y comparando el resultado completo con la ROM personalizada. El proceso ocurre en el navegador.

El decodificador incluido no admite parches VCDIFF con compresión secundaria ni tablas de códigos personalizadas; se muestra un error si se detectan. Algunos parches no incluyen una suma de comprobación que permita identificar una ROM base incorrecta. Consulta siempre el checksum y la versión indicados por el creador. Se necesita suficiente memoria disponible para cargar la ROM original y la modificada; prueba el parche en el equipo de destino.

Componentes externos y licencias: `dist/vendor/NOTICE.txt`.
