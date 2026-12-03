---
sprint: 10
nombre: Flujo Invitado, Chat Inmersivo y Filtro de Groserías
fecha_inicio: 2026-06-22
fecha_fin: 2026-06-26
estado: ✅ Cerrado y desplegado a develop
duración: semana laboral (22 al 26 jun — lunes a viernes)
---

# Sprint 10 — Flujo Invitado, Chat Inmersivo y Filtro de Groserías 👤💬🚫

> _"Que un curioso pueda explorar sin registrarse (como TikTok), que el chat viva sobre el video sin tapar la experiencia, y que las groserías no pasen el filtro."_

**Estado (2026-06-26):** sprint centrado en bajar la fricción de entrada (flujo invitado) y pulir el chat in-stream. Todo desplegado a develop.

> **Nota de bitácora:** el bloque de chat + fixes de viewer se trabajó y commiteó el **sábado 27 jun**; por la regla de solo días laborables se registra dentro de esta semana (**23–26 jun**). El commit del flujo invitado es del **lunes 22 jun** (`6f07d17`).

---

## 🎯 Objetivo

| Frente | Qué resuelve |
|---|---|
| **Flujo invitado** | Explorar streams sin cuenta; el registro se pide solo cuando el usuario quiere interactuar (gate diferido tipo TikTok). |
| **Chat inmersivo** | Chat colapsable/efímero sobre el video, que no compita con la imagen. |
| **Filtro de groserías** | Ampliar el diccionario y bloquear antes del anti-spam. |
| **Estabilidad del viewer** | Eliminar los `UID_CONFLICT` de Agora y el video negro por carreras del handoff. |

---

## 🛠 Lo que se construyó (por bloque)

### 👤 Bloque A — Flujo invitado tipo TikTok (22 jun)

- **Explorar directo sin registro** + **gate de registro diferido** — el visitante entra al feed y ve streams; solo se le pide crear cuenta al intentar interactuar (chat, propina, seguir, Go Live). `6f07d17`.

### 💬 Bloque B — Chat inmersivo sobre el video (23–26 jun)

- **Chat colapsable** sobre el video (minimizar/maximizar). `915cd68`.
- **Chat efímero** + alternar tocando el propio diálogo. `6309d15`.
- **Restaurar el historial del chat** al ingresar (contexto) + **refetch al entrar** para no mostrar vacío cacheado. `7f3af98`, `f17f9d4`.

### 🚫 Bloque C — Filtro de groserías ampliado (23–26 jun)

- **Filtro ampliado** + **bloqueo antes del anti-spam** (para que la grosería no se cuele por la rama de spam). `659ecc7`.
- **Palabras añadidas**: variantes de "joder" ("jodanse", "no me jodas"), "coño"/"conyo". `0eab8a5`, `3062cec`.
- **Mensaje de bloqueo** dice "lenguaje inapropiado". `662284b`.

### ⚡ Bloque D — Estabilidad del viewer / Agora (23–26 jun)

- **UID de Agora único por conexión** → elimina `UID_CONFLICT` del viewer. `174430c`.
- **Fix del video negro con audio** en `/watch` por carrera del handoff de pre-unión. `0c11a05`.
- **Fallback a capa 320p** cuando el dispositivo no decodifica 720p. `714f6d4`.

---

## 🔬 Verificación

- `typecheck` / `lint` / `build` verdes antes de cada push.
- Flujo invitado probado en develop (explorar sin sesión, gate al interactuar).
- Filtro de groserías probado con las variantes nuevas.

## 🚀 Deploy (✅ a develop)

- Dual-push a `danii-bot/globeliv-app` (Railway/API) + Vercel/web.
- Último commit del rango: `f17f9d4`.

## 🧾 Deuda técnica / pendientes

- El **diccionario de groserías** es manual; evaluar una lista mantenible o un servicio si crece el volumen de moderación de chat.
- El **gate de registro diferido** cubre las interacciones actuales; auditar que toda acción nueva pase por el gate.
- Sigue abierto: **S4 pagos** (proveedor para Perú), activar M5/M6 de moderación con creds reales.

## 🔗 Conexiones

- Viene de: [[Sprint 9 - Player Inmersivo, Ratings y Moderación B (16-19 jun)]]
- Construye sobre: [[Sprint 3 - Realtime (30 may - 1 jun)]], [[Sprint 7 - Moderación (8 jun)]]
- Próximo: [[Sprint 11 - Escala a 1M y Rebrand (29 jun - 3 jul)]]
