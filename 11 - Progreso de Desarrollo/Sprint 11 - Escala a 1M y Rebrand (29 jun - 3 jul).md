---
sprint: 11
nombre: Escala a 1M concurrentes y Rebrand
fecha_inicio: 2026-06-29
fecha_fin: 2026-07-03
estado: ✅ Cerrado y desplegado a develop
duración: semana laboral (29 jun al 3 jul — lunes a viernes)
---

# Sprint 11 — Escala a 1M concurrentes y Rebrand 🌍📈🎨

> _"Antes de abrir al público hay que responder la pregunta #1 (¿aguanta 10x el tráfico?) y verse como una marca de verdad."_

**Estado (2026-07-03):** sprint de dos frentes: **(1)** dejar sentado el plan y el endurecimiento para escalar a ~1M concurrentes (separar el plano interactivo RTC del plano de difusión CDN), y **(2)** el **rebrand** — nuevo logo, wordmark y eslogan integrados en la app. Todo desplegado a develop.

> **Nota de bitácora:** el grueso del trabajo se commiteó el **lunes 29 jun** (21 commits). Los ajustes de pulido de marca/perfil se ordenan a lo largo de la semana laboral **hasta el vie 3 jul**, fecha de corte de esta actualización. No hubo nuevos commits de código después del 29 jun; la ventana del sprint se extiende al 3 jul como cierre formal del periodo.

---

## 🎯 Objetivo

| Frente | Qué resuelve |
|---|---|
| **Escala 1M** | Bajar el costo estructural del video (1 suscripción Agora por viewer) y dejar el plan P0/P1 documentado detrás de feature flag. |
| **Endurecimiento MVP** | Lanzar con Agora pero con topes y alarmas para migrar por señal, no por fecha. |
| **Rebrand** | Nuevo logo (globo azul) + wordmark + eslogan "live", integrados en nav, home y perfil. |

---

## 🛠 Lo que se construyó (por bloque)

### 📈 Bloque A — Arquitectura de escala a 1M (29 jun)

Diseño completo en `Globeliv/docs/scale-architecture.md`. Decisión: separar **plano interactivo (RTC: host + co-hosts)** del **plano de difusión (CDN LL-HLS: audiencia masiva)**; un viewer sube a RTC solo para interactuar.

- **Plan P0/P1 documentado** — `docs/scale-architecture.md` con umbrales de alarma (🟢 <300–500 conc./stream y <$200/mes → quedarse; 🟡 ~1.000 conc. o $500/mes → construir; 🔴 ~3.000–5.000 o $1.500/mes → activar Cloudflare). `5f692be`.
- **Viewer count O(1)** — INCR/DECR atómico en Redis + flusher throttled cada 2 s (antes: `fetchSockets` + broadcast por cada join/leave = cuadrático). `28a6017`.
- **Miniatura del feed cacheable en edge** — URL estable (sin `?t=`) + `Cache-Control s-maxage`. Falta el paso de infra (Cache Rule en Cloudflare). `28a6017`.

### 🛡️ Bloque B — Endurecimiento MVP (estrategia Agora-MVP) (29 jun)

- **Feed en vivo 6→2 cards** de video RTC (cada card en vivo es una suscripción Agora paga). `fdf5b06`.
- **Alarma de concurrencia al ADMIN por Telegram** (no al usuario) cuando un stream cruza el umbral (~800 concurrentes). `e494750`, `fdf5b06`.
- **`bitrateMin` del encoder del host 1500→600** para no acumular lag bajo congestión. `81cdf2b`.
- **Eliminar `UID_CONFLICT`** por carrera de la pre-unión + reintento en `joinAsHost`. `fff47a0`, `1ed8671`.

### 🎨 Bloque C — Rebrand: logo, wordmark y eslogan (29 jun → 3 jul)

- **Nuevo logo (globo azul)** como SVG vectorial + asset `.svg`. `07642b3`.
- **Logo refinado** — punto "live" a la derecha con glow + pulso; parpadeo más marcado. `0a569ae`, `ada5574`.
- **Wordmark "GlobeLiv" a 28px** (balance con el globo). `12aa825`.
- **Eslogan integrado** en el logo del sidebar (desktop), en el AppTopBar móvil de Explorar, y como bloque de marca en el perfil (varias iteraciones de layout móvil/desktop). `c176ec2`, `8f054ab`, `538a20c`, `2ada300`, `db0e608`, `6830857`, `61c5a57`.
- **Idioma por ubicación** (detectar y proponer idioma según ubicación). `ada5574`.

### 📱 Bloque D — Pulido responsive del perfil / feed (29 jun → 3 jul)

- **Grilla responsive del feed** con breakpoints explícitos (desktop llena el ancho). `bfd4bc6`.
- **Perfil móvil** — "cerrar sesión" al fondo (fuera de la cabecera) y **campana de notificaciones al extremo derecho** de la cabecera. `200c2a4`, `2c5e9f6`.

---

## 🔬 Verificación

- `typecheck` / `lint` / `build` verdes antes de cada push.
- Endurecimiento MVP validado en develop (feed con 2 cards RTC, alarma de concurrencia).
- Rebrand revisado en dev.globeliv.com (logo, eslogan, perfil móvil y desktop).

## 🚀 Deploy (✅ a develop)

- Dual-push a `danii-bot/globeliv-app` (Railway/API) + Vercel/web.
- Último commit del rango: `2c5e9f6` (29 jun) — último commit de código del periodo.

## 🧾 Deuda técnica / pendientes

- **P0 pendiente (cuando suene la alarma):** audiencia por LL-HLS (Cloudflare Stream WHIP); cards del feed sin WebRTC → solo miniatura CDN; `listLive` con edge cache + paginación.
- **Paso de infra:** crear la Cache Rule en Cloudflare sobre `/streams/*/preview`.
- Siguen abiertos: **S4 pagos** (proveedor para Perú), activar M5/M6 de moderación con creds reales.

## 🔗 Conexiones

- Viene de: [[Sprint 10 - Flujo Invitado, Chat Inmersivo y Filtro (22-26 jun)]]
- Construye sobre: [[Sprint 2 - Streaming Core (27-29 may)]], [[Sprint 9 - Player Inmersivo, Ratings y Moderación B (16-19 jun)]]
- Estado en memoria: [[globeliv_scale_architecture]], [[scale_first_criterion]]
- Próximo: **arranque de apps móviles nativas (iOS + Android)** a partir del lun 8 jul.
