DJ MICHU STUDIO V1.0 — GUÍA DE PUBLICACIÓN E INSTALACIÓN

QUÉ ES
Es una PWA (aplicación web instalable) compatible con Safari en iPad y navegadores modernos en Windows. No es un archivo IPA ni una app nativa de App Store.

PUBLICAR EN GITHUB PAGES (GRATIS)
1. Entra en https://github.com e inicia sesión (o crea una cuenta).
2. Pulsa el botón + de arriba a la derecha y elige New repository.
3. Nombre: dj-michu-studio
4. Selecciona Public (para GitHub Pages gratuito) y pulsa Create repository.
5. Dentro del repositorio, pulsa Add file > Upload files.
6. Descomprime DJ_MICHU_Studio_V1.zip en tu dispositivo/ordenador.
7. Sube TODO lo que hay dentro de la carpeta DJ_MICHU_Studio_V1, no el ZIP:
   - index.html
   - manifest.webmanifest
   - sw.js
   - carpeta icons (con icon-192.png e icon-512.png)
   - README_GITHUB_Y_INSTALACION.txt (opcional)
8. Arrastra los archivos y la carpeta icons a GitHub.
9. Abajo, pulsa Commit changes.
10. En el repositorio, abre Settings > Pages.
11. En Build and deployment, selecciona Deploy from a branch.
12. Branch: main. Folder: /(root). Pulsa Save.
13. Espera un minuto. GitHub mostrará una URL parecida a:
    https://TU-USUARIO.github.io/dj-michu-studio/
14. Abre esa URL en Safari en tu iPad.

INSTALAR EN IPAD
1. Abre la URL publicada usando Safari (no un navegador dentro de otra app).
2. Pulsa Compartir (cuadrado con flecha hacia arriba).
3. Elige Añadir a pantalla de inicio.
4. Si aparece, activa Abrir como app web.
5. Pulsa Añadir. Aparecerá el icono DJ MICHU Studio en tu pantalla de inicio.

USAR EN WINDOWS
Abre la misma URL en Chrome o Edge. Busca el icono de instalar aplicación en la barra de direcciones o menú del navegador y selecciona Instalar.

IMPORTANTE SOBRE DATOS Y MÚSICA
- La app guarda proyectos y metadatos localmente en el navegador/dispositivo.
- Exporta periódicamente una copia JSON desde Proyectos para no perder trabajo.
- La música no se sube a GitHub ni a Internet. La app guarda datos de catálogo; los archivos originales siguen en Archivos.
- Al importar audios, Safari puede limitar la lectura de metadatos según el formato. Completa BPM y tonalidad manualmente si hace falta.
- Esta versión no mezcla ni exporta el audio final; para pinchar/grabar usa djay Pro o Serato.
- Si actualizas los archivos de GitHub, recarga la web instalada. Si ves una versión antigua, cierra la app y vuelve a abrirla o borra los datos/caché del sitio.
