# Lácteos Rivera — Status Page

Página de estado pública del sistema Lácteos Rivera. Verifica cada 30 segundos
el endpoint `/api/health` del backend y muestra disponibilidad en tiempo real,
histórico de 24h y uptime calculado.

## Diseño

- Estática (1 sola página HTML, sin build).
- Tailwind via CDN.
- Histórico persistido en `localStorage` del visitante (no requiere backend).
- 100% client-side: si Railway/Supabase se caen, esta página sigue funcionando.

## Deploy

Hospedada en **GitHub Pages** desde la rama `main`. URL pública:
`https://bydasz.github.io/lacteos-rivera-status/`

## Configuración

El endpoint a chequear está hardcoded en `index.html` (constante `ENDPOINT`).
Si cambia el dominio del backend, editar esa línea y hacer push.

## CORS

Para que el browser pueda leer la respuesta del health-check sin error de
CORS, hay que agregar `https://bydasz.github.io` al `CORS_ORIGIN` del backend
(variable de entorno en Railway). Mientras tanto, la página detecta caídas
por timeout/error de red igual.
