# LABIN COBRA AI (Gestión 360)

Plataforma de créditos y cobros de Labindustrias, S.A.

## Estado
Prototipo funcional de una sola página (`index.html`). Pendiente: ajustes de diseño.

## Cómo ejecutarlo
Abrir `index.html` en el navegador (doble clic), o publicarlo con GitHub Pages.

## Notas técnicas
- Un solo archivo HTML con CSS y JavaScript incluidos.
- Lectura de Excel con SheetJS (CDN) y fuente Plus Jakarta Sans (Google Fonts): requiere internet.
- Los datos (usuarios, carteras, clientes, pagos) se guardan en el `localStorage` del navegador; **no** se guardan en este repositorio.
- Las rutas `/api/...` solo funcionan con el servidor local (fases siguientes).

## Seguridad
- El repositorio debe ser **privado**: el código incluye usuarios y contraseña iniciales de demostración.
- Cambiar esas contraseñas antes de usarlo con datos reales.
- Nunca subir archivos Excel de cartera ni datos de clientes al repositorio.
