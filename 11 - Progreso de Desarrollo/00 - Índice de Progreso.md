---
tipo: índice
proyecto: GlobeLiv
inicio: 2026-05-25
actualizado: 2026-09-16
---

# 🛠 GlobeLiv — Progreso de Desarrollo

> Bitácora cronológica de **qué se construyó, cuándo y por qué**. Es complementaria a [[00 - Índice]] (que describe el _producto_) — acá vive el _build log_ técnico.

El código vive en `Globeliv/` (carpeta hermana). El spec narrativo vive en este vault. Esta sección registra la traza entre los dos.

---

## 🗓 Línea de tiempo

| Fecha | Sprint | Estado | Nota maestra |
|---|---|---|---|
| **25 may 2026** | Sprint 0 — Setup | ✅ Cerrado | [[Sprint 0 - Setup (25 may)]] |
| **26 may 2026** | Sprint 1 — Auth y Usuarios (arranque + deploy frontend) | ✅ Cerrado | [[Sprint 1 - Auth y Usuarios (26-27 may)]] |
| **27 may 2026** | Sprint 1 — Auth y Usuarios (deploy backend + fixes prod) | ✅ Cerrado | [[Sprint 1 - Auth y Usuarios (26-27 may)]] |
| **27-28 may 2026** | Sprint 2 — Streaming Core (backend, schema, frontend en mock) | ✅ Cerrado | [[Sprint 2 - Streaming Core (27-29 may)]] |
| **29 may 2026** | Sprint 2 — Cierre: Agora real + deploy git-driven + pulido UI/UX | ✅ Cerrado | [[Sprint 2 — Cierre y fixes (29 may)]] |
| **30 may – 1 jun 2026** | Sprint 3 — Realtime (chat, reacciones, follows, viewer count, filtros Home) | ✅ Cerrado y desplegado a develop | [[Sprint 3 - Realtime (30 may - 1 jun)]] |
| **1–2 jun 2026** | Sprint 4 — Pagos y Wallet (Stripe Connect + propinas 90/10) | ⏸️ Code-complete pero **DIFERIDO** (corre en mock; límite Stripe/Perú) | [[Sprint 4 - Pagos y Wallet (1-2 jun)]] |
| **2–3 jun 2026** | Sprint 5 — Misiones (marketplace geolocalizado, el diferenciador #1) | ✅ Cerrado y desplegado a develop | [[Sprint 5 - Misiones (2-3 jun)]] |
| **3–5 jun 2026** | Sprint 6 — Retención y Pasaporte (push, pasaporte, onboarding, feed, eventos, webcams, replays) | ✅ Cerrado y desplegado a develop (FCM/recording/Windy en mock) | [[Sprint 6 - Retención y Pasaporte (3-5 jun)]] |
| **8 jun 2026** | Sprint 7 — Moderación (reportes, escalamiento, filtro de chat, bloqueo, panel admin) | ✅ Parte A (M0-M4) + M7 desplegados · Parte B (M5/M6) pendiente de creds | [[Sprint 7 - Moderación (8 jun)]] |
| **10-15 jun 2026** | Sprint 8 — Pulido, i18n y Previews del Feed (fricción de Misiones/Go Live, internacionalización ES/EN, previews del feed sin blur) | ✅ Cerrado y desplegado a develop | [[Sprint 8 - Pulido, i18n y Previews del Feed (10-15 jun)]] |
| **16-19 jun 2026** | Sprint 9 — Player Inmersivo, Ratings y Moderación Parte B (player TikTok, arranque instantáneo, ratings core, NSFW+Telegram, realtime del feed) | ✅ Cerrado y desplegado a develop | [[Sprint 9 - Player Inmersivo, Ratings y Moderación B (16-19 jun)]] |
| **22-26 jun 2026** | Sprint 10 — Flujo Invitado, Chat Inmersivo y Filtro de Groserías (explorar sin registro tipo TikTok, chat colapsable/efímero, filtro ampliado, fixes UID) | ✅ Cerrado y desplegado a develop | [[Sprint 10 - Flujo Invitado, Chat Inmersivo y Filtro (22-26 jun)]] |
| **29 jun - 3 jul 2026** | Sprint 11 — Escala a 1M concurrentes y Rebrand (plan P0/P1, viewer count O(1), endurecimiento MVP Agora, nuevo logo+eslogan) | ✅ Cerrado y desplegado a develop | [[Sprint 11 - Escala a 1M y Rebrand (29 jun - 3 jul)]] |
| **8 jul - 17 ago 2026** | Sprint 12 — App Móvil Nativa iOS + Android (contrato Zod→Swift/Kotlin, auth Bearer+Keychain, bottom-nav guest-first, Explorar/Misiones/Agenda/Go Live) | ✅ iOS funcional con Agora · ⚠️ Android con paridad de pantallas pero **sin streaming** | [[Sprint 12 - App Móvil Nativa iOS + Android (arranque 8 jul)]] |
| **31 jul - 19 ago 2026** | Sprint 13 — Monetización Real, Estabilidad del Directo y Landing (Stripe test, escrow de misiones, escalera de encoder contra el calor, fixes de Go Live, webcams del mundo, landing provisional) | ✅ Cerrado y desplegado a develop | [[Sprint 13 - Monetización Real, Estabilidad del Directo y Landing (31 jul - 19 ago)]] |
| **24-31 ago 2026** | Sprint 14 — Cumplimiento Legal (edad 18+, apelaciones, Libro de Reclamaciones, disputas Stripe, export y borrado real) y arranque de Pagos a Streamers | ✅ Cumplimiento desplegado a develop · ⏸️ Payoneer bloqueado por terceros | [[Sprint 14 - Cumplimiento Legal y Pagos a Streamers (24-31 ago)]] |
| **31 ago - 8 sep 2026** | Sprint 15 — Pagos MVP en vivo (cobro real con tarjeta, retención en plataforma, pago manual por Payoneer, reparto de la comisión de Stripe, rate-limit en tRPC) y la saga del formulario de Stripe (17 commits, 2 causas) | ✅ Propina con tarjeta real end-to-end en develop · ⏸️ producción pendiente | [[Sprint 15 - Pagos MVP en vivo y la saga del formulario de Stripe (31 ago - 8 sep)]] |
| **9-15 sep 2026** | Sprint 16 — Cumplimiento Verificable, Privacidad y Flujo de Fondos (ganancia neta, propinas a 3 min, Windy embebido, cifrado de datos bancarios, CSV Payoneer, señales AML, consentimiento de ubicación ~100 m, REC + purga, derechos de autor + agente DMCA, bloqueos, reserva con captura manual en misiones, R2 para replays) | ✅ Controles desplegados a develop · ⏸️ flujo de fondos en consulta legal · ⚠️ R2 sin prueba completa | [[Sprint 16 - Cumplimiento Verificable, Privacidad y Flujo de Fondos (9-15 sep)]] |

> **Dónde estamos hoy (16 sep 2026 · `develop @ e485e43`):** el proyecto tiene una base funcional amplia — web, API, streaming con Agora, interacción social, misiones, monetización, moderación y una app iOS funcional. **S15** consiguió el primer cobro real con tarjeta de punta a punta y dejó el pago al streamer como circuito manual por Payoneer. **S16** tradujo la matriz del abogado en controles verificables (consentimiento de ubicación, cifrado de datos bancarios, aviso de grabación y purga, derechos de autor con agente DMCA, bloqueos, señales AML) y convirtió el pago de misiones en una reserva con captura manual. **El cierre del lanzamiento sigue abierto** por cuatro cosas que no son código: (1) la respuesta del abogado a la consulta del 15 sep sobre si GlobeLiv puede sostener el dinero del streamer entre el cobro y el pago; (2) la activación real de Resend, Telegram, grabación y R2 en producción; (3) la paridad entre `develop` y lo que corre en Vercel/Railway; (4) ~~Android sin emisión en vivo~~ — desde el 16 sep el lanzamiento es **solo web**; las apps nativas no bloquean. Foto técnica completa en [[Estado de la Arquitectura — 16 sep 2026]]; qué cuesta operarlo en [[Presupuesto de Operación]].

---

## 📁 Estructura de esta sección

```
11 - Progreso de Desarrollo/
├── 00 - Índice de Progreso.md       ← estás aquí
│
├── Sprint 0 - Setup (25 may).md     ← nota maestra del sprint
├── Sprint 0 — Monorepo y Arquitectura.md
├── Sprint 0 — Packages y Stack.md
├── Sprint 0 — Skills instalados.md
├── Sprint 0 — DB y Migraciones.md
│
├── Sprint 1 - Auth y Usuarios (26-27 may).md
├── Sprint 1 — Deploy Vercel.md
├── Sprint 1 — Deploy Railway.md
├── Sprint 1 — Sistema de Auth.md
├── Sprint 1 — Profile, Settings y OAuth.md
├── Sprint 1 — CORS y Cookies cross-domain.md
│
├── Sprint 2 - Streaming Core (27-29 may).md
│   ├── Sprint 2 — Schema de Streams.md
│   ├── Sprint 2 — tRPC Streams Router.md
│   ├── Sprint 2 — Agora Token Service (mock + real).md
│   ├── Sprint 2 — Pantallas Go Live y Watch.md
│   └── Sprint 2 — Cierre y fixes (29 may).md
│
├── Sprint 3 - Realtime (30 may - 1 jun).md   ← ✅ cerrado (1 jun)
│
├── Sprint 4 - Pagos y Wallet (1-2 jun).md    ← ⏸️ code-complete, diferido (mock)
├── Sprint 5 - Misiones (2-3 jun).md          ← ✅ cerrado y desplegado (2 jun)
├── Sprint 6 - Retención y Pasaporte (3-5 jun).md  ← ✅ cerrado y desplegado (4 jun)
├── Sprint 7 - Moderación (8 jun).md          ← ✅ Parte A + panel admin (8 jun)
├── Sprint 8 - Pulido, i18n y Previews del Feed (10-15 jun).md  ← ✅ cerrado (Misiones/Go Live, i18n ES/EN, previews del feed)
├── Sprint 9 - Player Inmersivo, Ratings y Moderación B (16-19 jun).md  ← ✅ cerrado (player TikTok, ratings core, S7 Parte B)
├── Sprint 10 - Flujo Invitado, Chat Inmersivo y Filtro (22-26 jun).md  ← ✅ cerrado (guest flow, chat, filtro groserías)
├── Sprint 11 - Escala a 1M y Rebrand (29 jun - 3 jul).md  ← ✅ cerrado (plan escala P0/P1, endurecimiento MVP, rebrand)
├── Sprint 12 - App Móvil Nativa iOS + Android (arranque 8 jul).md  ← ✅ iOS funcional · ⚠️ Android sin streaming
├── Sprint 13 - Monetización Real, Estabilidad del Directo y Landing (31 jul - 19 ago).md  ← ✅ cerrado
├── Sprint 14 - Cumplimiento Legal y Pagos a Streamers (24-31 ago).md  ← ✅ cumplimiento · ⏸️ Payoneer
├── Sprint 15 - Pagos MVP en vivo y la saga del formulario de Stripe (31 ago - 8 sep).md  ← ✅ cobro real end-to-end
└── Sprint 16 - Cumplimiento Verificable, Privacidad y Flujo de Fondos (9-15 sep).md  ← ✅ controles · ⏸️ flujo de fondos en consulta legal
```

---

## 🧭 Cómo leer esta bitácora

- Cada **nota maestra de sprint** resume: objetivos, definición de "terminado", commits clave, decisiones, deuda técnica.
- Cada **sub-nota temática** entra en detalle de un componente (deploy, auth, schema, etc.) con referencias a archivos en `Globeliv/`.
- Las fechas son absolutas (`2026-05-25`) para que sigan siendo legibles meses después.
- Los **commits** se identifican por hash corto. Para detalle:
  ```bash
  cd Globeliv && git show <hash>
  ```

---

## 🔗 Conexiones con el resto del vault

- Producto / por qué: [[Qué es GlobeLiv]], [[El Diferenciador]], [[Filosofía del Producto]]
- Pantallas que se construyen: [[Pantalla 1 - Onboarding]], [[Pantalla 3 - Player de Stream]], [[Pantalla 4 - Go Live]], [[Pantalla 6 - Perfil]], [[Pantalla 7 - Configuración]]
- Reglas que se enforcearon en código: [[Reglas de UX que no se negocian]]
- **Cómo funciona el sistema hoy:** [[00 - Índice de Arquitectura]]

---

## 📌 Decisiones de arquitectura tomadas hasta hoy

Estas viven en `Globeliv/CLAUDE.md` como "decisiones que NO se discuten". Las listo acá para tener un punto único de auditoría:

1. **PostgreSQL 17** como BD principal (no Mongo, no Dynamo).
2. **Drizzle ORM** (no Prisma).
3. **NestJS 11 + Express** para la API (no Fastify standalone).
4. **Next.js 15 App Router** (no Pages Router).
5. **tRPC** entre Next y Nest (no GraphQL, no REST manual).
6. **Monorepo modular** con Turborepo + pnpm workspaces (no microservicios hasta 10K+ usuarios).
7. **Cloudflare R2** para archivos (no S3) — _configurado el 15 sep como destino de grabaciones de Agora (vendor 11); prueba completa pendiente_.
8. **Agora SDK** para RTC — el video nunca pasa por nuestros servers.
9. **Vercel** para `apps/web`, **Railway** para `apps/api` y `apps/workers`.
10. **Design tokens obligatorios** — prohibido `#hex` directo en componentes.

Cualquier desviación se registra en la **Bitácora de pivots** dentro de [[ROADMAP]] (ver `Globeliv/ROADMAP.md`).
