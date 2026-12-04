---
sección: arquitectura
tema: estado-actual
actualizado: 2026-09-16
corte: develop @ e485e43
---

# Estado de la Arquitectura — 16 sep 2026

> [!warning] Foto vieja
> Describe el modelo de propinas de septiembre. Ver [[Estado del Proyecto — 3 dic 2026]].

> **Foto del sistema hoy**, contrastada contra el código en `develop` (commit `e485e43`, sin cambios locales). La cronología de cómo se llegó hasta acá está en [[00 - Índice de Progreso]]; acá está **qué existe y en qué estado**.
>
> 🎯 **Alcance del lanzamiento: solo la app web.** Las apps nativas siguen en el repo, pero no forman parte del lanzamiento ni bloquean nada.
>
> ⚠️ Regla de lectura: *implementado* ≠ *activo en producción*. Cada integración externa tiene un flag `*_USE_MOCK`. Esta nota distingue las dos cosas en la tabla de integraciones.

---

## 🧭 Resumen en una pantalla

| Superficie | Estado | Detalle |
|---|---|---|
| **Web** (`apps/web`) | Funcional, es la referencia del producto | Next.js 15 · App Router · Agora Web SDK · Stripe Elements |
| **API** (`apps/api`) | Funcional, 23 routers tRPC | NestJS 11 · Drizzle · 25 tablas · webhook de Stripe |
| **Workers** (`apps/workers`) | Funcional, mínimo | BullMQ: cron, notificaciones, purga por plazos |
| **iOS** (`apps/mobile-ios`) | Funcional según bitácora | 36 archivos Swift · Agora · consentimiento de ubicación |
| **Android** (`apps/mobile-android`) | Paridad de pantallas, **sin streaming completo** | 27 archivos Kotlin · falta cerrar la integración de emisión |
| **Pagos** | Cobro sí, salida del dinero **bloqueada** | Ver [[Costos de Operación y Flujo de Dinero]] |
| **Cumplimiento** | Controles construidos, **aprobaciones pendientes** | Falta configuración y validación operativa |

---

## 🧱 Mapa del sistema hoy

```mermaid
flowchart TB
    subgraph Clientes
        Web["🌐 apps/web<br/>Next.js 15 (Vercel)"]
        IOS["📱 apps/mobile-ios<br/>Swift/SwiftUI"]
        AND["🤖 apps/mobile-android<br/>Kotlin/Compose"]
    end

    subgraph Railway["🚂 Railway"]
        API["apps/api — NestJS 11<br/>23 routers tRPC + webhook Stripe"]
        WK["apps/workers — BullMQ<br/>cron · push · purga"]
        PG[("🐘 Postgres 17<br/>25 tablas · 36 migraciones")]
        RD[("🟥 Redis<br/>colas · sesiones · rate-limit · Socket.io adapter")]
    end

    subgraph Ext["🌐 Servicios externos"]
        Agora["🎥 Agora RTC<br/>+ Cloud Recording"]
        R2["📦 Cloudflare R2<br/>(replays, vendor 11)"]
        Stripe["💳 Stripe<br/>cobro + Connect"]
        Payo["🏦 Payoneer<br/>solo OAuth"]
        FCM["🔔 Firebase FCM"]
        Mail["✉️ Resend"]
        TG["📣 Telegram<br/>alertas admin"]
        Anth["🧠 Anthropic API"]
    end

    Web & IOS & AND -->|tRPC + JWT| API
    Web & IOS & AND -.->|RTC SDK| Agora
    API --> PG
    API --> RD
    API <-->|Socket.io| Web
    API --> Stripe
    API --> Payo
    API --> Anth
    API --> TG
    API --> Mail
    Agora -.->|sube replay| R2
    WK --> PG
    WK --> RD
    WK -.->|push| FCM
    WK -.->|borra replays vencidos| R2
    Stripe -->|webhook HMAC| API
```

Diferencias contra el diagrama de mayo ([[Visión General del Sistema]]): entraron las **dos apps nativas**, **Socket.io con adapter de Redis**, **Cloud Recording → R2**, **Payoneer**, **Resend**, **Telegram** y la **API de Anthropic**. R2 dejó de ser "archivos cuando se active billing" y pasó a ser el destino de grabaciones.

---

## 🗂 Qué hay construido, por dominio

### Streaming
- Tokens de Agora firmados server-side (host 4 h / viewer 1 h), `agora-token` en la API.
- **Gobernador térmico** en el cliente: escalera `720p30 → 720p24 → 540p24 → 480p20`, techo ~2.5 Mbps, piso 600 kbps.
- **Dual-stream** activado en desktop (capa baja 640×360@20, 450 kbps) para miniaturas del feed y player; desactivado en móvil por sobrecalentamiento.
- Detección de streams zombi (`realtime/zombie-streams.ts`).
- **Sin grabación.** Decisión del 16 sep: GlobeLiv no graba transmisiones de ningún tipo ([[Replays]]). El mismo día se retiró del código el replay opcional: toggle en Go Live, chip REC, sección y fallback de replays, `RecordingService`, job `replay-purge`, variables `AGORA_RECORDING_*` y las columnas de la tabla `streams` (migración `0036_drop_stream_replays`).

### Social y producto
Chat en tiempo real, corazones, seguidores, conteo de viewers, pasaporte del explorador, feed personalizado, eventos programados, ratings, webcams del mundo (Windy, 8 ubicaciones, reproducción dentro de GlobeLiv), replays, navegación como invitado, i18n es/en.

### Misiones (requests + escrow)
- Tablas `requests`, `request_escrows`, `mission_attempts`.
- Desde el **12 de septiembre** el pago inicial es una **reserva de tarjeta con captura manual**: se autoriza al crear la misión y se captura al completarse los 10 minutos acumulados; si no se cumple en 24 h, la reserva se libera.
- Reparto documentado 80 / 20 (`PLATFORM_FEE_MISSIONS_BPS=2000`), recompensa mínima $1.

### Pagos
- Propinas con Stripe Elements, habilitadas **a los 3 minutos** de transmisión, mínimo **$1** (`STRIPE_MIN_TIP_CENTS=100`).
- Reparto 90 / 10 (`STRIPE_PLATFORM_FEE_BPS=1000`) con la comisión de Stripe **compartida mitad y mitad** con el streamer (`STRIPE_FEE_STREAMER_SHARE_BPS=5000`) y dos topes que impiden que la plataforma ponga dinero de su bolsillo en propinas chicas.
- El webhook lee la comisión **real** del `balance_transaction` y reescribe el reparto; la estimación 2.9 % + $0.30 solo se usa al crear el cobro.
- Retiro desde el perfil con validación de destino por país (Perú: datos bancarios + documento), cifrado en reposo, auditoría de acceso, mínimo **$50** (`PAYOUT_MIN_CENTS=5000`), procesamiento **manual** por el admin y exportación CSV en formato Payoneer.
- De Payoneer solo existe la **conexión OAuth** (`/auth/payoneer/callback`). La lógica de pagos está deliberadamente parada.

### Moderación, privacidad y cumplimiento
Reportes de streams/perfiles/mensajes, bloqueo de usuarios, filtros de chat, NSFW.js sobre los frames de miniatura (corte ≥0.95, aviso ≥0.85, cada 10 s), apelaciones, acciones de moderación con motivo y prioridad, alertas por Telegram, señales AML (`lib/aml-signals.ts`), consentimiento de ubicación revocable con aproximación a ~100 m, validación 18+, aceptación legal con fecha y versión, eliminación real de cuenta, Libro de Reclamaciones con cómputo de 15 días hábiles y feriados peruanos, política de copyright con agente DMCA designado, publicado e **inscrito en la U.S. Copyright Office**, y buzón `dmca@`.

### Móvil
`packages/mobile-contract` genera el contrato compartido con el backend; iOS y Android consumen tRPC con el mismo esquema. iOS tiene sesión Agora, consentimiento de ubicación, permisos de cámara e i18n; Android tiene las pantallas principales y auth, pero **la emisión en vivo sigue sin cerrarse**.

---

## 🔌 Integraciones externas y su estado real

| Servicio | Para qué | Flag | Estado al 16 sep |
|---|---|---|---|
| **Agora RTC** | Video en vivo | `AGORA_USE_MOCK` | Integración real en uso |
| ~~Agora Cloud Recording~~ · ~~Cloudflare R2~~ | — | — | **Retirados el 16 sep**: no se graban transmisiones |
| **Stripe** | Cobro al viewer | `STRIPE_USE_MOCK` | Claves live en `develop`; formulario estabilizado |
| **Stripe Connect** | Reparto en origen | — | Diseñado; **no elegible para Perú** → decisión abierta |
| **Payoneer** | Pago al streamer | `PAYONEER_USE_MOCK` | Solo OAuth; espera respuesta legal |
| **Firebase FCM** | Push | `NOTIFICATIONS_USE_MOCK` | Implementado; requiere service account en prod |
| **Resend** | Correo transaccional | `MAIL_USE_MOCK` | Implementado; requiere dominio verificado |
| **Telegram** | Alertas al admin | `ADMIN_ALERTS_USE_MOCK` | Implementado; requiere bot + chat id |
| **Anthropic** | Tareas LLM | — | Clave configurable, uso variable |
| **NSFW.js** | Moderación de imagen | `NSFW_USE_MOCK` | Corre dentro de la API, sin costo externo |
| **Google OAuth** | Sign-in | — | Activo |

---

## 🚧 Lo que la arquitectura todavía no garantiza

1. **Salida del dinero.** Sin respuesta del abogado a la consulta del 15 de septiembre, el circuito de retiro no puede cerrarse. Ocho archivos de la API asumen hoy que Stripe reparte en origen.
2. **Paridad develop ↔ producción.** El código en `develop` no acredita qué versión y qué variables corren en Vercel y Railway.
3. **Migración 0036 en producción.** El código ya no graba; falta aplicar `0036_drop_stream_replays` en la base de producción y retirar las variables `AGORA_RECORDING_*` de Railway (si quedan, se ignoran).
4. ~~Android en vivo~~ — fuera del alcance del lanzamiento (solo web).
5. **Plazos de conservación.** `RETENTION_*` sin valor significa que el job de purga no borra esa categoría.

---

## 🔗 Relacionado

- [[Costos de Operación y Flujo de Dinero]] — qué cuesta operar todo esto
- [[Visión General del Sistema]] · [[Stack y Versiones]] · [[Topología de Despliegue]] · [[Modelo de Datos]]
- [[00 - Índice de Progreso]] — la cronología sprint por sprint
- `Globeliv/docs/cumplimiento/flujo-de-fondos.md` — la decisión abierta de pagos
