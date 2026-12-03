---
sprint: 9
nombre: Player Inmersivo, Ratings y Moderación Parte B
fecha_inicio: 2026-06-16
fecha_fin: 2026-06-19
estado: ✅ Cerrado y desplegado a develop
duración: 4 días (16, 17, 18 y 19 jun — martes a viernes)
---

# Sprint 9 — Player Inmersivo, Ratings y Moderación Parte B 🎬⭐🛡️

> _"Con el motor ya desplegado, esta semana se hizo que ver un stream se sintiera como TikTok, que el viewer pudiera calificar al streamer, y se cerró la Parte B de Moderación que quedó esperando credenciales."_

**Estado (2026-06-19):** sprint de tres frentes sobre lo ya construido (S2 Streaming, S7 Moderación, S8 Previews). Todo desplegado a develop por bloques.

> **Nota de bitácora:** el trabajo del **domingo 14 jun** (arranque de la campaña anti-pantalla-borrosa: `b0b0af5`, `64c23e7`, `c6f7877`, `9bcf0f0`) se pliega al **lunes 15/martes 16** para respetar la regla de solo días laborables. Este sprint arranca el **martes 16 jun**, después del cierre del Sprint 8.

---

## 🎯 Objetivo

| Frente | Qué resuelve |
|---|---|
| **Player inmersivo** | Ver un stream a pantalla completa estilo TikTok, con propina siempre a mano y arranque casi instantáneo. |
| **Ratings** | El viewer puede calificar (1–5★) al streamer; el promedio real se ve en cards, player y perfil. |
| **Moderación Parte B** | Cerrar M5 (NSFW automático) y M6 (alertas Telegram al admin) que quedaron pendientes de creds en S7. |
| **Realtime del feed** | Misiones, agenda y eventos nuevos aparecen en vivo; el feed llena el ancho en desktop. |

---

## 🛠 Lo que se construyó (por bloque)

### 🛡️ Bloque A — Cierre técnico: Auth refresh + Panel Admin (16 jun)

Arrastres del cierre del Sprint 8 que se consolidaron esta semana.

- **Refresh token real** — access corto (15 min) + refresh con `jti` en allowlist Redis y rotación; el link tRPC refresca al 401. `c0234ff`.
- **Matar sesiones activas** al suspender/banear un usuario (`revokeAllUserSessions`). `f499977`.
- **Moderación en el sidebar** (solo admins) + pestañas del panel enlazables por URL; se ocultó Go Live para admins; **FAB "Moderar" + selector de sección en móvil**. `d326c7a`, `0a3059c`, `a059830`.

### 🛡️ Bloque B — Moderación Parte B: NSFW + Telegram (17 jun) — cierra S7

- **Detección NSFW automática (M5)** — versión **GRATIS, mock-first**: analiza frames del propio host, sin costo de Agora/R2. `57dea04`.
- **Alertas al admin por Telegram (M6)** — mock-first, se activa con bot de @BotFather. `41021c9`.
- **Advertencia de moderación al streamer EN VIVO** (antes no se mostraba en tiempo real). `3f3985c`.

### 🎬 Bloque C — Player inmersivo del viewer (17 jun)

- **Rediseño inmersivo estilo TikTok** del player del viewer. `735564c`.
- **Viewer en alta resolución** + botón de propina siempre visible. `ab4d2ad`.
- **Publicación del host a 720p** (subida de 540p) para que el viewer se vea nítido. `ea57a8a`.
- **Desplegable compacto de propina** con monto personalizado; rediseño del "+" que se veía huérfano. `1040d25`, `a152b20`.
- **Sonido sin botón visible** — desktop auto, móvil al primer toque; y fix del viewer que moría al activar sonido en móvil. `ba7ba85`, `ccd2f78`.

### ⚡ Bloque D — Performance del arranque del viewer (18 jun)

- **Arranque instantáneo** — token del viewer en paralelo con `streams.byId`, arrancar SDK antes, capa baja→alta. `f63c41c`, `5e0b386`.
- **Pre-unir el viewer a Agora en paralelo** durante el handoff feed→player. `8bdf454`.
- **Revertir la capa baja** que causaba borrosidad + telemetría del arranque para medir el delay real. `457b700`, `34ca075`.

### ⭐ Bloque E — Sistema de Ratings (18–19 jun)

- **Core de calificaciones del streamer** — tabla `ratings` (1 voto activo por viewer por stream, índice único parcial) + `users.rating_sum`/`rating_count` denormalizados (avg O(1) por voto). Migración aditiva auto-aplicada en boot. `2c2a1a8`.
- **Auto-pedir la calificación** al cerrar el player o terminar el stream; botón Calificar visible en la barra de acciones. `f99640b`, `d951a0b`, `cd74c38`.
- **Umbral bajado** para poder calificar: de 2 min → 30 s. `d924a0b`.
- **Promedio auto-correctivo** — recalcular el promedio del streamer desde la tabla de votos + backfill. `fd3cb27`, `8427dfd`, `c4ff5db`.
- **⭐ en vivo en las cards del Home** sin recargar — `ratings.rate` emite evento global y el hook cliente parchea la caché de TanStack Query en sitio (sin refetch: un voto no dispara N refetches). `44219d1`.

### 🌐 Bloque F — Realtime del feed + responsive desktop + i18n (16–19 jun)

- **Misiones, agenda y eventos nuevos en vivo para todos** + resaltado amarillo al aparecer. `c6d2853`, `3db1ed6`.
- **Feed, Misiones y Agenda llenan el ancho en desktop** (grid `auto-fill`, breakpoints explícitos). `460d752`, `941ff14`, `8da4fd0`.
- **Feed "Cerca" limitado a 32 km (20 millas)**; autocompletar ubicación detectada en Go Live; resincronizar el feed al reconectar el socket / volver a primer plano. `c09348f`, `cf68d33`, `0c57530`.
- **Banderas de idioma PE/US** junto al logo + bandera de España (no Perú) para el español. `c76d0c4`, `7cde3a5`, `d557721` (revert de posición).
- **Reveal del preview casi al instante** + miniatura casi-en-vivo refrescada cada ~1.2 s para tapar el arranque del WebRTC; fix del bug donde no se pintaba. `76bd329`, `952cb9f`, `03df3ca`, `5597ad4`.
- **Re-autenticar el socket** al conocer/cambiar la sesión; reintentar join del viewer ante `UID_CONFLICT`. `d5d9662`, `6cb63a5`.
- **Foco desbalanceado** quitado de la card de stats del perfil. `657f30c`.

---

## 🔬 Verificación

- `typecheck` / `lint` / `build` verdes por bloque antes de cada push.
- Ratings validado en vivo en develop (votar, ver promedio en card/player/perfil, re-calificar).
- Player inmersivo probado en desktop y móvil (sonido, propina, arranque).

## 🚀 Deploy (✅ a develop)

- Dual-push por bloque a `danii-bot/globeliv-app` (Railway/API) + Vercel/web.
- Último commit del rango: `03df3ca` (19 jun).

## 🧾 Deuda técnica / pendientes

- **Moderación Parte B** corre mock-first: activar M5 con `NSFW_USE_MOCK=false` y M6 con bot real de @BotFather.
- **Ratings** — el core está; siguen pendientes: prioridad de feed por rating, gate pay-per-view (≥4.5★ + 20 streams), badge "Top Streamer", ⭐ en perfiles públicos `/u/[username]`, penalización por incumplir agenda. Ver [[globeliv_ratings_state]].
- Sigue abierto: **S4 pagos** (proveedor para Perú).

## 🔗 Conexiones

- Viene de: [[Sprint 8 - Pulido, i18n y Previews del Feed (10-15 jun)]]
- Construye sobre: [[Sprint 7 - Moderación (8 jun)]], [[Sprint 2 - Streaming Core (27-29 may)]]
- Estado en memoria: [[globeliv_ratings_state]], [[globeliv_s7_moderation_state]], [[globeliv_auth_no_refresh_flow]]
- Próximo: [[Sprint 10 - Flujo Invitado, Chat Inmersivo y Filtro (22-26 jun)]]
