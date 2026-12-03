---
sprint: 12
nombre: App Móvil Nativa iOS + Android
fecha_inicio: 2026-07-08
fecha_fin: 2026-08-17
estado: iOS ✅ funcional con Agora · Android ✅ paridad de pantallas, ❌ sin streaming en vivo
duración: decisión 8-13 jul · código 29 jul - 17 ago
---

# Sprint 12 — App Móvil Nativa iOS + Android 📱

> _"La app web quedó funcionalmente completa (S0–S11). El siguiente hito es llevar GlobeLiv a las tiendas con apps móviles nativas."_

**Estado (2026-08-17):** las dos apps existen y comparten contrato con la web.

- **iOS** — funcional: Explorar, Misiones, Agenda, Go Live y Watch con datos reales, **Agora RTC** integrado, login con Google nativo, i18n ES/EN. 33 archivos Swift. Verificada en simulador.
- **Android** — **paridad de pantallas pero sin streaming**: mismas vistas en Kotlin/Compose contra los mismos endpoints, pero **no tiene la dependencia de Agora**, así que no transmite ni reproduce en vivo. 27 archivos Kotlin.

Commits: `8f575d0` (auth Bearer), `8090a67` (generador de modelos), `8562d8b` + `d9e69ae` (iOS auth + marca), `e1f0767` + `f8e86f0` + `ccd135c` (logo, bottom-nav guest-first, Explorar + Google OAuth), `a96a2bc` (contrato completo), `78beb7d` (iOS con datos reales + Agora + i18n), `20085e3` (Android Kotlin/Compose).

---

## 🎯 Objetivo

Publicar GlobeLiv como app nativa en **App Store (iOS)** y **Play Store (Android)**, reutilizando la API (`apps/api`, NestJS + tRPC) y la lógica de negocio ya construida para la web.

---

## 🧭 Decisiones tomadas (13 jul 2026)

| Decisión | Elección | Notas |
|---|---|---|
| **Enfoque** | **Apps nativas separadas** — Swift/SwiftUI (iOS) + Kotlin (Android) | El usuario eligió nativo por SO (máximo rendimiento). Se le presentó React Native + Expo como alternativa de una sola base; se descartó a favor de nativo. |
| **Repositorio** | **Monorepo actual** — `apps/mobile-ios` + `apps/mobile-android` | Co-localización con web/api. No comparten paquetes TS (nativo no importa `packages/zod-schemas`). |

---

## ⚠️ Consecuencia clave del camino nativo: contrato de API compartido

Swift y Kotlin **no pueden importar los tipos tRPC/Zod** (son TypeScript). Sin una fuente única de verdad, los modelos (web / iOS / Android) se desincronizan y aparecen bugs de contrato.

**Enfoque elegido (13 jul):** las apps nativas llaman a los endpoints **tRPC por HTTP** directamente (`POST /trpc/<router>.<procedure>`) y decodifican con **modelos generados desde los schemas Zod** (`@globeliv/zod-schemas` → JSON Schema → Swift/Kotlin). Sin REST ni OpenAPI: respeta la regla `CLAUDE.md` §10.8 ("tRPC, no REST manual"), no agrega dependencias runtime a la API (cero impacto en Railway). Se descartó `trpc-to-openapi` por el costo de instrumentar los 16 routers + rebuild de Railway + desviación de la regla.

---

## 🛠 Plan de arranque

### Bloqueantes del usuario (tramitar ya — tardan)
- [ ] **Apple Developer Program** ($99/año) — la aprobación puede tardar días.
- [ ] **Google Play Console** ($25, pago único).
- [ ] Confirmar **Mac + Xcode** (obligatorio para iOS) y **Android Studio**.

### Trabajo que no depende de cuentas (se puede adelantar)
- [x] **Contrato de auth móvil (server) — HECHO 13 jul.** Transporte Bearer aditivo en `apps/api`: header `X-Auth-Transport: bearer` → tokens en el body (para Keychain/Keystore); el contexto acepta `Authorization: Bearer` o cookie; `refresh`/`logout` aceptan el refresh por input. La web sigue 100% con cookies httpOnly (sin regresión). Refresh-token flow (access corto + jti en Redis + rotación) reutilizado. Archivos: `lib/auth-transport.ts` (nuevo), `trpc/context.ts`, `lib/auth-session.ts`, `routers/auth.router.ts`.
- [x] **Pipeline de generación de modelos — HECHO 13 jul.** Paquete `packages/mobile-contract`: Zod (`@globeliv/zod-schemas`) → JSON Schema (`zod-to-json-schema`) → **Swift + Kotlin** (`quicktype`). Contrato de auth como Zod en `packages/zod-schemas/src/auth.ts` (`AuthUser`, `AuthSession`, `AuthResponse`, `MeResponse`, `SignupInput`, `SigninInput`) — la API quedó atada a ese tipo. Correr: `pnpm --filter @globeliv/mobile-contract generate`. Verificado: typecheck + lint de todo el monorepo verdes; API build verde.
- [x] **App iOS nativa (SwiftUI) — andamiaje + CORRIENDO EN SIMULADOR (13 jul).** `apps/mobile-ios`: entry `@main`, cliente **tRPC-sobre-HTTP** (`TRPCClient`), **Keychain** para tokens, `AuthService`/`AuthViewModel`, vistas SignIn/Home. Usa los modelos generados del contrato. Proyecto vía **XcodeGen** (`project.yml`, el `.xcodeproj` no se commitea). **Verificado:** (1) `swiftc -typecheck` contra SDK iOS 26.5 → 0 errores; (2) `xcodebuild` BUILD SUCCEEDED (device + simulador); (3) **instalada y lanzada en el simulador iPhone 16 Pro** (runtime iOS 26.5 descargado con `xcodebuild -downloadPlatform iOS`, 8.5 GB) — captura de la pantalla de acceso. Pendiente: el **panel interactivo del MCP Simulator** pide `sudo xcode-select -s` (la selección ya es correcta; requiere password del usuario).
- [x] **App Android nativa (Kotlin) — ESCRITA 17 ago (`20085e3`).** Compose + Navigation + OkHttp + kotlinx.serialization + Coil, contra los mismos endpoints tRPC. Mismas pantallas que iOS. **Sin compilar todavía** (falta JDK/SDK en la Mac) y **sin Agora**: no hay dependencia de RTC en `build.gradle.kts`, así que Go Live y Watch no transmiten.
- [x] **Marca en iOS (13 jul):** `Theme.swift` porta la paleta de `packages/ui` (globo azul, "Liv" rojo, superficies oscuras); SignIn/Home/splash rebrandeados, tema oscuro. Verificado en el simulador.
- [x] **Logo real + flujo de la web (guest-first).** Logo `logo-globeliv.svg` recreado en SwiftUI (globo alámbrico azul + punto live rojo pulsante + wordmark). Shell de navegación idéntico a `bottom-nav.tsx`: Explorar·Misiones·**LIVE** (FAB)·Agenda·Perfil, guest-first tipo TikTok (feed sin registro; LIVE/Perfil abren gate). Pantallas con el layout de la web. Verificado en simulador.
- [x] **DESPLEGADO a develop.** Push por **SSH** (la llave de la Mac ES la cuenta `danii-bot` — el HTTPS fallaba por falta de token). Se subieron 25+ commits (incluye el rebrand del 29 jun que **nunca se había desplegado** + todo lo móvil). Railway (API) + Vercel (web) building.
- [x] **Contrato ampliado (17 ago, `a96a2bc`):** streams, misiones, agenda y webcams además de auth. **69 tipos** generados en Swift y Kotlin desde los mismos schemas Zod.
- [ ] Falta en el contrato: chat, ratings, propinas, notificaciones.
- [ ] Portar el resto de **design tokens** al theme Kotlin (Android).
- [ ] App icon + launch screen de marca.

### Lo que se construyó de verdad (29 jul - 17 ago)

**Bloque 1 — Auth y andamiaje (29-30 jul)**
- Transporte **Bearer** aditivo en la API: la web sigue con cookies httpOnly, el nativo recibe los tokens en el body y los guarda en Keychain/Keystore. Sin regresión para la web.
- Generador `packages/mobile-contract`: Zod → JSON Schema → Swift + Kotlin con quicktype.
- iOS: cliente tRPC sobre HTTP, Keychain, SignIn, y la **identidad de marca** portada desde `packages/ui` (globo azul, "Liv" rojo, superficies oscuras).
- **Shell de navegación idéntico a la web**: Explorar · Misiones · **LIVE** (FAB) · Agenda · Perfil, con el flujo **guest-first** tipo TikTok — el feed se ve sin registro y solo LIVE/Perfil abren el gate.
- **Login con Google nativo** (`ccd135c`), no un webview.

**Bloque 2 — Features reales (17 ago)**
- Contrato ampliado a streams, misiones, agenda y webcams (69 tipos).
- **iOS**: Explorar con datos reales, Misiones con pestañas, Agenda, Go Live, Watch con **Agora RTC** (SwiftPM), webcams del mundo, e **i18n ES/EN** portada del catálogo de la web.
- **Android**: las mismas pantallas en Compose, con su propio catálogo i18n y tema.

### Dónde está cada app hoy

| | iOS | Android |
|---|---|---|
| Auth (email + Google) | ✅ | ✅ |
| Explorar / feed | ✅ | ✅ |
| Misiones | ✅ | ✅ |
| Agenda | ✅ | ✅ |
| Webcams del mundo | ✅ | ✅ |
| **Streaming en vivo (Agora)** | ✅ | ❌ **sin dependencia RTC** |
| Chat / reacciones | ❌ | ❌ |
| Propinas | ❌ | ❌ |
| Compila | ✅ verificado | ❓ sin JDK/SDK en la Mac |

---

### Integraciones nativas
- **Video en vivo:** Agora SDK nativo (iOS/Android) — camino de primera clase para nativo.
- **Realtime:** `socket.io-client-swift` / `socket.io-client-java` (chat, reacciones, viewer count, presence).
- **Push:** APNs (iOS) + FCM (Android, ya existe de S6).

---

## 📋 Orden sugerido de features (por el flujo core, no todo de golpe)

1. Auth (login/registro) → 2. Explorar/Feed → 3. Player del viewer (Agora) → 4. Chat/reacciones (Socket.io) → 5. Go Live (host) → 6. Misiones → 7. Perfil/Wallet.

Es el mismo orden en que maduró la web. **Al 17 ago:** 1, 2, 6 y agenda/webcams hechos en ambas; 3 y 5 solo en iOS; 4 y 7 sin empezar.

---

## 🔗 Conexiones

- Viene de: [[Sprint 11 - Escala a 1M y Rebrand (29 jun - 3 jul)]] (cierre de la app web)
- Reutiliza: `apps/api` (tRPC), `packages/zod-schemas` (vía OpenAPI), design tokens
- Estado en memoria: [[globeliv_web_complete_mobile_phase]], [[globeliv_auth_no_refresh_flow]], [[globeliv_scale_architecture]]
- Auth móvil: adaptar [[globeliv_auth_no_refresh_flow]] a Bearer + Keychain/Keystore
- Próximo: **Agora en Android** (es el hueco que impide la paridad), compilar Android, y chat + propinas en ambas.
- Sigue en: [[Sprint 13 - Monetización Real, Estabilidad del Directo y Landing (31 jul - 19 ago)]]
