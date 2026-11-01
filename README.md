# abrir

Página lanzadora de la planilla de compras: abre las 3 opciones de un renglón en pestañas, en orden de recomendación.

- Uso: `https://juromeroagd.github.io/abrir/#<link1>|<link2>|<link3>` (cada link con `encodeURIComponent`).
- Los links van después del `#`, así que no se envían a ningún servidor.
- Solo abre solas las tiendas de la lista `TIENDAS` de `index.html`; si aparece otro dominio, muestra los links para abrirlos a mano.
- La primera vez Chrome bloquea las ventanas emergentes: hay que permitirlas para `juromeroagd.github.io`.

## ficha.html: la ficha del producto en Notif (01/11/2026)

- Uso: `https://juromeroagd.github.io/abrir/ficha.html#notif://producto?id=<id del catálogo>[&link=…][&nombre=…][&foto=…]`.
- Google Sheets no deja clicable un HYPERLINK `notif://`: la columna 🔍 de la planilla apunta acá y la página pasa al `notif://` que va después del `#` (no llega a ningún servidor). Windows lo abre con Notif W y el celular con Notif M.
- Solo acepta `notif://producto?…` y `notif://abrir…`; cualquier otra cosa no se abre.
- La primera vez Chrome pregunta «¿Abrir Notif?»: tildar «Permitir siempre».
