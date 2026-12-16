# Integración del UI Kit y diseño responsive

Se integró el Design System existente en las tres páginas originales del sistema de rescate animal.

## Estructura
- `index.html`: Dashboard.
- `reportar.html`: formulario de reportes.
- `rescate.html`: registro de rescates.
- `design-systems/styles.css`: hoja de estilos compartida del UI Kit, con ajustes de integración, Flexbox, Grid y Media Queries.

## Visualización
Mantener la carpeta `design-systems` junto a los tres archivos HTML y abrir `index.html` en un navegador. La navegación permite visitar las otras páginas.

## Adaptabilidad
Se incluyen estilos para escritorio, tabletas y móviles. Por debajo de 768px, el menú se organiza verticalmente; los formularios y la tabla se ajustan al ancho disponible.

## Nota funcional
El formulario valida campos obligatorios en el navegador. No almacena ni envía datos a una base de datos porque el alcance de esta actividad es de estructura y presentación frontend.
