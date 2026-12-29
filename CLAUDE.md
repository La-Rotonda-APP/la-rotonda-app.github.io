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
- Seguridad: un dato dentro de onclick="f(...)" va siempre con jsq(valor), nunca con '${esc(valor)}'. Todo dato en HTML va con esc(). Firma y sello solo con imgOk(). Las rutas de archivos solo usan letras, números, _ . - y / (la base lo exige con ruta_ok).
- Librerías externas: cada una lleva su huella SRI (integrity, o la tabla SRI de loadScript). Un dominio nuevo (librería, API, imágenes) hay que agregarlo también a la política CSP del <meta> al inicio de index.html, si no el navegador lo bloquea. Única excepción a SRI: Turnstile de Cloudflare (challenges.cloudflare.com), que Cloudflare actualiza seguido.
- Claves: toda clave nueva pasa por la función usuarios (validarClave: 8 o más, letras y números, no común, no filtrada). Usuario creado o con clave puesta por un admin queda con cambiar_clave y la cambia al entrar. Al cambiar la propia clave, la actual se verifica en la base con verifica_clave (5 fallos cada 15 min, tabla intentos_clave).
- Sesión: se cierra sola por inactividad según el rol (INACT_MIN: oficina 60 min, garita 12 h, residentes 30 días). Salir borra todo lo lr_* del teléfono.
- Entrada: mensaje de error siempre genérico ("Usuario o clave incorrectos"), sin decir si el usuario existe. Freno local tras 5 fallos (lr_fallos) además del límite de Supabase. Usuario válido: USUARIO_OK (letras, números, . _ - o un correo).
- CAPTCHA: Cloudflare Turnstile en la entrada (CAP_KEY, iniciarCaptcha, capOpt, capReset). La clave secreta vive solo en Supabase (Auth, Attack Protection). Si se activa el CAPTCHA en Supabase, toda entrada con clave debe llevar captchaToken.

## Reglas del negocio
- Concepto de la cuota: "Cuota mensual", fecha el día 1 y límite el 10.
- Un recibo por mes o concepto. Lo pagado de más es "Pago adelantado", sin mes.
- Deuda anterior a 2026: cargo "Deuda histórica" al 31/12/2025, nota que empieza con "Histórico" (no genera mora).
- Recibos de la administración anterior: origen "Histórico", número H-; bajan la deuda pero no suman a la caja.
- Los pagos se aplican a la deuda más vieja primero.
- Un recibo emitido no se cambia en montos, casa, fechas ni conceptos: se anula y se emite otro. Solo admin y superadmin anulan, y lo anulado no vuelve atrás (lo impide el trigger "protege" en ingresos y gastos). Anular exige un motivo de 5 caracteres o más (columna anulado_motivo en ingresos, gastos y transferencias; lo exige el trigger "motivo_anulacion"), y se muestra en las listas y en el PDF.
- Un cargo con pagos aplicados no se borra ni cambia de monto, casa, período o fecha (trigger "protege" en cargos).
- El estado de una factura (Pendiente, Parcial, Pagada) lo calcula la base según sus pagos vivos.
- Una cuenta con movimientos no se borra; se marca inactiva.
- Todo cambio en ingresos, gastos, cargos, cuentas, transferencias, casas y presupuestos queda en la tabla auditoria.
- Presupuesto: monto mensual por categoría y año (tabla presupuestos), más una meta de ahorro (monto fijo o porcentaje de lo cobrado) que va al fondo de reserva. Un pago en una categoría sin monto propio se descuenta de la línea "Imprevistos" (si Imprevistos no tiene monto, se bloquea). Un pago que pase su línea o toque el ahorro queda bloqueado; solo admin y superadmin lo autorizan. Los propietarios lo ven, no lo editan.
- Privacidad: propietarios e inquilinos solo descargan completos los recibos y cargos de su casa. Lo del panel general, estados y presupuesto les llega por la función datos_panel(), sin banco, referencia, notas, RNC, NCF ni descripciones. No ven las tablas gastos, cuentas ni transferencias.
