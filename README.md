# LIF - Landing con juego de expectativa

Abrir `index.html` en el navegador.

## Variantes

- Modo expectativa: `index.html`
- Modo reveal interno: `index.html?reveal=1`

## Que incluye

- Juego "Que no caiga el sabor" con canvas interactivo.
- Mecanica simple: atrapar 12 frutas antes de perder 3 vidas.
- Progreso por tres pistas de sabor.
- Pop-up de captura al ganar o perder, guardado simulado en `localStorage`.
- Seccion de reto social con `@lifstevia`.
- Assets del brief reutilizados como logo, hoja, citrico y patron.

## QA realizada

- JavaScript revisado con `node --check`.
- HTML parseado correctamente.
- No se pudo generar screenshot automatizado porque el navegador local quedo bloqueado por el sandbox de esta sesion.


## Ajustes aplicados - versión responsive

- Reestructura desktop: el tablero queda con el canvas como área principal, pistas debajo y panel de score/instrucciones/sabores a la derecha.
- Panel de score ajustado para evitar que `0/12` se salga del cuadro.
- Sabores que caen reordenados en grilla para lectura más limpia.
- Ajuste de copy: `Desbloqueá teorías` cambia a `Desbloqueá pistas`; `meta` cambia a `4 frutas atrapadas`.
- Rediseño del bloque social sin mención contextual a TikTok; se agregan accesos a Instagram, Facebook y TikTok de la marca.
- CSS responsive reforzado para desktop, tablet y móvil.
