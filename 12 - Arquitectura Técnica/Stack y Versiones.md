---
sección: arquitectura
tema: stack
---

# Stack y Versiones

> Snapshot del estado actual. **Atemporal** — se actualiza cuando algo cambia. Si quieres ver "qué se instaló cuándo" → [[Sprint 0 — Packages y Stack]].

---

## 🏗 Runtime y herramientas

| Capa | Tecnología | Versión |
|---|---|---|
| Runtime | Node.js LTS | **22.x** (24.x dev OK) |
| Package manager | pnpm | **11.3.0** |
| Lenguaje | TypeScript | **5.7+** (strict + exactOptionalPropertyTypes) |
| Build orquestador | Turborepo | **2.x** |
| Build apps backend | tsup | 8.x |
| Build app frontend | Next compiler | 15.x |

## 🖥 Frontend — `apps/web`

| Paquete | Versión | Para qué |
|---|---|---|
| `next` | ^15.1.3 | App Router |
| `react`, `react-dom` | ^19.0.0 | React 19 |
| `tailwindcss` | ^4.0.0 | Tailwind 4 (`@theme`) |
| `@tanstack/react-query` | ^5.62.10 | Estado servidor |
| `@trpc/client`, `@trpc/react-query` | ^11.0.0-rc | Hooks tipados al AppRouter |
| `framer-motion` | ^11.15.0 | Animaciones (peer de HeroUI) |
| `lucide-react` | ^0.469.0 | Iconos |
| `agora-rtc-sdk-ng` | ^4.24.3 | Cliente Agora |
| `@globeliv/ui` (workspace) | — | Re-exports HeroUI + tokens |

## 🛰 Backend API — `apps/api`

| Paquete | Versión | Para qué |
|---|---|---|
| `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express` | ^11.0.1 | Framework |
| `@nestjs/throttler` | ^6.4.0 | Rate-limit 10/10s · 30/min · 60/h |
| `express` | ~4.21.2 | Adapter HTTP |
| `@trpc/server` | ^11.0.0-rc | RPC tipado |
| `helmet` | ^8.0.0 | Headers de seguridad |
| `pino` + `pino-http` | ^9.5.0 / ^10.3.0 | Logging con PII redaction |
| `ioredis` | ^5.4.2 | Cliente Redis |
| `zod` | ^3.24.1 | Validación de inputs |
| `jose` | ^6.2.3 | JWT (ESM nativo) |
| `bcryptjs` | ^3.0.3 | Password hashing |
| `cookie-parser` | ^1.4.7 | Parse cookies |
| `arctic` | ^3.7.0 | OAuth Google (PKCE) |
| `agora-token` | ^2.0.5 | Firma tokens Agora |
| `stripe` | 22.2.0 | Cobros, reparto y webhook |
| `socket.io` + `@socket.io/redis-adapter` | ^4.8.1 / ^8.3.0 | Tiempo real (chat, viewers, presencia) escalable a varias instancias |
| `bullmq` | ^5.34.5 | Encola jobs hacia workers |
| `nsfwjs` + `@tensorflow/tfjs` | ^4.3.0 / ^4.22.0 | Moderación automática de imagen (sin costo externo) |
| `jpeg-js` | ^0.4.4 | Decodifica frames para NSFW |

## 🧰 Workers — `apps/workers`

| Paquete | Versión | Para qué |
|---|---|---|
| `bullmq` | ^5.34.5 | Cola sobre Redis |
| `ioredis` | ^5.4.2 | Cliente Redis |
| `pino` | ^9.5.0 | Logging |
| `zod` | ^3.24.1 | Validación de jobs |

## 📚 Packages workspace (`packages/`)

| Package | Función |
|---|---|
| `@globeliv/database` | Drizzle schema + migrations + client (postgres.js driver) |
| `@globeliv/zod-schemas` | Contratos compartidos (auth, users, streams, jobs) |
| `@globeliv/ui` | Re-exports HeroUI + design tokens (`tokens.css`) |
| `@globeliv/config-typescript` | tsconfig bases (nest, next, lib) |
| `@globeliv/config-eslint` | Reglas ESLint compartidas |

---

## 🗄 Datos y persistencia

| Capa | Tecnología | Versión |
|---|---|---|
| ORM | Drizzle | 0.38.x |
| DB | PostgreSQL | **17** (18.3 dev local OK) |
| Cache / queue | Redis | latest (Railway managed) |
| Colas | BullMQ | 5.x |
| Storage archivos | Cloudflare R2 | — (diferido al activar billing) |

## 🌐 Servicios externos

| Servicio | Para qué | Estado al 16 sep 2026 |
|---|---|---|
| Vercel | Hosting `apps/web` | Activo (revisar plan: Hobby no admite uso comercial) |
| Railway | Hosting `apps/api` + workers + Postgres + Redis | Activo |
| Google OAuth | Sign-in con Google | Activo |
| Agora RTC | Video en vivo (techo 720p) | Activo |
| Agora Cloud Recording | Replays | Implementado; activación por confirmar |
| Cloudflare R2 | Almacenamiento de replays (`vendor 11`) | Configurado el 15 sep; sin prueba completa |
| Stripe | Cobro al viewer (propinas y misiones) | Claves live en `develop` |
| Stripe Connect | Reparto en origen | Descartado para Perú — decisión abierta |
| Payoneer | Pago al streamer | Solo OAuth; espera respuesta legal |
| Firebase FCM | Push notifications | Implementado; requiere service account en prod |
| Resend | Correo transaccional | Implementado; requiere dominio verificado |
| Telegram | Alertas al admin | Implementado; requiere bot + chat id |
| Anthropic API | Tareas LLM | Configurable |

> Tarifas y unidad de cobro de cada uno: [[Costos de Operación y Flujo de Dinero]].

## 📱 Apps nativas

| App | Stack | Estado |
|---|---|---|
| `apps/mobile-ios` | Swift + SwiftUI, Agora, tRPC sobre `packages/mobile-contract` | Funcional según bitácora (36 archivos Swift) |
| `apps/mobile-android` | Kotlin + Jetpack Compose, tRPC sobre el mismo contrato | Pantallas y auth listas; **emisión en vivo sin cerrar** (27 archivos Kotlin) |
| `packages/mobile-contract` | Generador del contrato compartido con el backend | Activo |

---

## 🚦 Decisiones de versión / pinning destacadas

- **Next 15 + React 19** — bet temprano por App Router maduro. Riesgo: algunas libs no soportan React 19, manejamos caso a caso.
- **tRPC 11 rc** — estable de facto; HTTP batch links mejorados.
- **Tailwind 4** — elegido por `@theme` directives nativas. Trade-off: integración con HeroUI requiere `@source` manual (deuda técnica en [[Sprint 1 — Profile, Settings y OAuth]]).
- **NestJS 11 + Express 4** (no 5) — Express 5 rompe módulos comunitarios. Workaround en [[Flujo Backend (NestJS)]].
- **`agora-token` (CJS-only)** — requiere `import agoraToken from 'agora-token'` + desestructurar. ESM no funciona directo.

---

## 🔄 Cómo actualizar versiones

```bash
# Ver desactualizados
pnpm outdated

# Actualizar selectivamente (NUNCA `pnpm update` en automático)
pnpm --filter @globeliv/api up <paquete>@<version>

# Validar antes de commit
pnpm typecheck && pnpm lint && pnpm build
```

**Regla:** una versión nunca se sube sin que `pnpm build && pnpm typecheck` pase verde local + en CI.

---

## 🔗 Referencias

- `Globeliv/package.json` — devDeps raíz
- `Globeliv/apps/*/package.json` — deps por app
- `Globeliv/pnpm-lock.yaml` — versiones exactas resueltas
- `Globeliv/CLAUDE.md` §3 — tabla maestra de stack
