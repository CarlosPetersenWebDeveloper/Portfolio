# Portafolio de Carlos Petersen Calderón

Página única, bilingüe (ES/EN), sin dependencias externas.

## Publicar con GitHub Pages
1. Subí el contenido de esta carpeta a la raíz del repositorio `Portfolio`.
2. En **Settings > Pages**, elegí **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. Dirección esperada: https://carlospetersenwebdeveloper.github.io/Portfolio/
   (versión en inglés: agregá `?lang=en`).

## Capturas
Colocalas en `assets/` con los nombres indicados en `assets/LEEME.md`.
Revisá que no muestren datos de clientes o usuarios. Mientras falten, se ve el nombre del proyecto.

## Seguridad
- Incluye Content-Security-Policy con hashes. Si editás el CSS o el JavaScript dentro de
  `index.html`, hay que recalcular el hash SHA-256 o el navegador los bloqueará.
  Los cambios de texto en el HTML no lo requieren.
- El código de una página web siempre es visible para quien la visita. La protección aquí
  es legal (`LICENSE`), no técnica.
- El correo y WhatsApp se arman con JavaScript para dificultar el rastreo automático,
  pero siguen siendo datos públicos.
