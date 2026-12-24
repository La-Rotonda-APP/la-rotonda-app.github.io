# La Rotonda APP

App web (PWA) de administración del Residencial La Rotonda. Desarrollo por Roberto Lama.

## Estructura
- index.html: toda la app en un solo archivo (HTML, CSS y JS). Logo incrustado en base64.
- sw.js: service worker (solo notificaciones push, sin caché).
- Publicación: GitHub Pages, https://la-rotonda-app.github.io (push a main = publicar, tarda 1 a 3 min).
- No existe código fuente aparte: se trabaja directo sobre index.html.

## Backend
- Supabase, proyecto "La Rotonda APP", id cpoqweaeehrwvktahtps. Nunca usar el proyecto KAZA.
- Edge functions: usuarios, push, respaldo.
- Procesos diarios (pg_cron): cuotas, mantenimientos recurrentes, mora (apagada), resumen de pagos, respaldo.
- Roles: superadmin, admin, operador, seguridad, propietario, inquilino.

## Reglas al cambiar la app
- Subir APP_VER y APP_FECHA en cada versión (formato 1.14.8 y DD/MM/AAAA).
- Todo el texto en español. Nunca usar guion largo; usar comas, puntos o paréntesis.
- Probar antes de publicar y explicar los cambios en lista numerada, con OJO para lo crítico.
- Cambios en la base de datos: explicar antes de aplicar.

## Reglas del negocio
- Concepto de la cuota: "Cuota mensual", fecha el día 1 y límite el 10.
- Un recibo por mes o concepto. Lo pagado de más es "Pago adelantado", sin mes.
- Deuda anterior a 2026: cargo "Deuda histórica" al 31/12/2025, nota que empieza con "Histórico" (no genera mora).
- Recibos de la administración anterior: origen "Histórico", número H-; bajan la deuda pero no suman a la caja.
- Los pagos se aplican a la deuda más vieja primero.
