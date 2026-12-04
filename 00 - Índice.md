# 🌍 GlobeLiv — Índice maestro

> _"See the world as it happens"_
>
> Plataforma de streaming en vivo geolocalizado donde las personas piden ver lugares del mundo y otras los transmiten en tiempo real.

Este es el **mapa de toda la documentación**. Empieza por aquí.

---

## 🚀 Si es tu primera vez

Léelo en este orden:

1. [[Qué es GlobeLiv]] — qué estamos construyendo.
2. [[El Diferenciador]] — qué nos hace únicos.
3. [[Filosofía del Producto]] — cómo decidimos.
4. [[Por qué va a funcionar]] — la oportunidad de mercado.
5. [[Lección de Periscope]] — lo que no podemos repetir.

Después, mira [[Reglas de UX que no se negocian]] y la sección **Pantallas**.

---

## 📦 Producto

- [[Qué es GlobeLiv]]
- [[El Diferenciador]]
- [[Por qué va a funcionar]]
- [[Filosofía del Producto]]
- [[Lección de Periscope]]

## 🎨 Identidad Visual

- [[Logo y Símbolos]]
- [[Paleta de Colores]]
- [[Tipografía e Iconos]]

## 📱 Las 7 Pantallas del MVP

- [[Pantalla 1 - Onboarding]] — sin registro, mostrar valor inmediato.
- [[Pantalla 2 - Home Explorar]] — donde el usuario descubre streams.
- [[Pantalla 3 - Player de Stream]] — inmersión total.
- [[Pantalla 4 - Go Live]] — cero fricción para transmitir.
- [[Pantalla 5 - Misiones]] — el corazón del diferenciador.
- [[Pantalla 6 - Perfil]] — confianza y gamificación.
- [[Pantalla 7 - Configuración]] — settings y wallet.

## 🔄 Flujos de Usuario

- [[Flujo A - Primera Visita]] — del cero al primer stream.
- [[Flujo B - Crear una Solicitud]] — el flujo más importante.
- [[Flujo C - Recibir Propina]] — la monetización en acción.
- [[Flujo D - Reporte y Moderación]] — cómo se cuida la comunidad.

## ⚙️ Sistemas Clave

### Core de la experiencia
- [[Streaming en Vivo]]
- [[Pasaporte del Explorador]]
- [[Moderación Automática]]
- [[Webcams de Respaldo]]
- [[Notificaciones Push]]
- [[Replays]] (descartado 16 sep)
- [[Eventos Programados]]
- [[Feed Personalizado]]
- [[Sistema de Seguir]]
- [[Sistema de Ratings]]
- [[Verificación de Identidad]]

### Monetización
- [[Sistema de Propinas]]
- [[Pay-per-view]]
- [[Sistema de Misiones]]
- [[Wallet y Retiros]]

## 🛡 Reglas de oro

- [[Reglas de UX que no se negocian]]

## 🗓 Roadmap

- [[Sprint 0 - Setup]]
- [[Sprint 1 - Auth y Usuarios]]
- [[Sprint 2 - Streaming Core]]
- [[Sprint 3 - Interacción Social]]
- [[Sprint 4 - Propinas y Wallet]]
- [[Sprint 5 - Misiones]]
- [[Sprint 6 - Retención y Pasaporte]]
- [[Sprint 7 - Moderación]]
- [[Sprint 8 - Pulido y Lanzamiento]]

## 🔐 Control y Seguridad

- [[Propiedad y Accesos]]
- [[Reglas de Seguridad]]
- [[Qué hacer si algo falla]]

## 💼 Negocio y Lanzamiento

- [[Modelo Económico]] — comisiones, mínimos, fuentes de ingreso.
- [[Presupuesto de Operación]] — cuánto cuesta mantener la plataforma al mes, por escenario (piloto, tracción, crecimiento).
- [[Métricas del MVP]] — KPIs y la estrella del norte.
- [[Estrategia de Lanzamiento]] — cómo resolver el cold start.
- [[Soporte al Usuario]] — qué hacer cuando la moderación automática no alcanza.
- [[Plan Post-MVP]] — qué viene después de la semana 16.
- [[Legal Mínimo]] — términos, privacidad, compliance.

## ✅ Antes de empezar

- [[Checklist para empezar]]

## 🛠 Progreso de Desarrollo (build log)

Bitácora cronológica de **qué se ha construido** sprint a sprint, con fechas, commits y decisiones. Complemento técnico a este índice de producto.

- [[00 - Índice de Progreso]] — entrada principal a la bitácora
	- [[Sprint 0 - Setup (25 may)]] — monorepo, packages, CI ✅
	- [[Sprint 1 - Auth y Usuarios (26-27 may)]] — auth, deploys, OAuth ✅
	- [[Sprint 2 - Streaming Core (27-29 may)]] — streams, Agora ✅
	- [[Sprint 3 - Realtime (30 may - 1 jun)]] — chat, reacciones, follows, viewer count, filtros ✅
	- [[Sprint 4 - Pagos y Wallet (1-2 jun)]] — Stripe Connect, propinas 90/10, wallet ⏸️ (mock, diferido)
	- [[Sprint 5 - Misiones (2-3 jun)]] — marketplace geolocalizado (diferenciador #1) ✅
	- [[Sprint 6 - Retención y Pasaporte (3-5 jun)]] — push, pasaporte, onboarding, feed, eventos, webcams, replays ✅
	- [[Sprint 7 - Moderación (8 jun)]] — reportes, escalamiento, filtro de chat, bloqueo, panel admin ✅ · M5 NSFW (gratis) + M6 alertas Telegram construidos mock-first (se activan con flag/bot)
	- [[Sprint 8 - Pulido, i18n y Previews del Feed (10-15 jun)]] — fricción de Misiones/Go Live, i18n ES/EN, previews del feed sin blur ✅
	- [[Sprint 9 - Player Inmersivo, Ratings y Moderación B (16-19 jun)]] — player inmersivo TikTok + arranque instantáneo, Ratings (core), Moderación Parte B (NSFW+Telegram), realtime del feed ✅
	- [[Sprint 10 - Flujo Invitado, Chat Inmersivo y Filtro (22-26 jun)]] — explorar sin registro (gate diferido), chat colapsable/efímero, filtro de groserías, fixes UID ✅
	- [[Sprint 11 - Escala a 1M y Rebrand (29 jun - 3 jul)]] — plan de escala P0/P1, viewer count O(1), endurecimiento MVP Agora, nuevo logo+eslogan ✅
	- [[Sprint 12 - App Móvil Nativa iOS + Android (arranque 8 jul)]] — apps nativas Swift+Kotlin, contrato Zod→nativo, guest-first · iOS ✅ con Agora · Android ⚠️ sin streaming
	- [[Sprint 13 - Monetización Real, Estabilidad del Directo y Landing (31 jul - 19 ago)]] — Stripe test, escrow de misiones 80/20, encoder adaptativo contra el calor, fixes de Go Live, webcams del mundo, landing ✅
	- [[Sprint 14 - Cumplimiento Legal y Pagos a Streamers (24-31 ago)]] — edad 18+, apelaciones, Libro de Reclamaciones, disputas Stripe, export y borrado real ✅ · conexión Payoneer ⏸️ (bloqueada por terceros)
	- [[Sprint 15 - Pagos MVP en vivo y la saga del formulario de Stripe (31 ago - 8 sep)]] — cobro real con tarjeta end-to-end, retención en plataforma, pago manual por Payoneer, reparto de la comisión de Stripe, rate-limit en tRPC ✅ · producción pendiente ⏸️
	- [[Sprint 16 - Cumplimiento Verificable, Privacidad y Flujo de Fondos (9-15 sep)]] — ganancia neta y propinas a 3 min, Windy embebido, cifrado de datos bancarios, CSV Payoneer, señales AML, consentimiento de ubicación ~100 m, REC + purga, derechos de autor + agente DMCA, bloqueos, reserva con captura manual en misiones, R2 para replays ✅ · flujo de fondos en consulta legal ⏸️ · R2 sin prueba completa ⚠️
	- [[Sprint 17 - Verificación, Producto 28 sep y Connect por país (16 sep - 16 oct)]] — verificación de identidad, antifraude, doc de producto del 28 sep (métricas, propinas diferidas, PPV), Connect por país · ✅ En develop · modelo superado por la v3.1
	- [[Sprint 18 - Spec v3.1 Lanzamiento Cusco (17-25 oct)]] — cambio de modelo: GlobeLiv vende y paga tarifa mensual por tramos; QA; incidente de Railway · ✅ En develop
	- [[Sprint 19 - Artículos digitales, Pide una ciudad y v3.3 (26 oct - 1 nov)]] — Artículos US$4/7/1 con bloqueo de EE. UU., Misiones y Agenda fuera, Pide una ciudad, desistimiento UE; lanzamiento solo web · ✅ En develop
	- [[Sprint 20 - Traspaso de cuentas y aviso NSFW (2-9 nov)]] — repo, Railway y Vercel a nombre de GlobeLiv; plan del pase; aviso NSFW falso corregido · ✅ Cerrado
	- [[Sprint 21 - Inicio de Cusco, mapa propio y cambios finales (10-19 nov)]] — inicio propio de Cusco, mapa Protomaps sin terceros, ZeptoMail, ubicación a ~500 m, spec final del 16 nov · ✅ En develop · producto congelado hasta la ANPD
	- [[Sprint 22 - Marco Legal, ANPD y pase a producción (20-29 nov)]] — Marco Legal 2.0, expediente de la ANPD, **pase a producción (24 nov)**, registro cerrado, límites por IP · ✅ En producción (`b9c9c2a`)
	- [[Sprint 23 - Checkout del abogado y orden de la casa (30 nov - 3 dic)]] — pantalla de compra del abogado de EE. UU., resumen del proyecto, develop cerrado, regla de avisos a Yan, bóveda subida · ✅ Checkout en develop · producción pendiente

## 🏗 Arquitectura Técnica

Referencia atemporal de **cómo funciona el sistema hoy**. Diagramas Mermaid, flujos end-to-end, decisiones (ADRs), deploy.

- [[00 - Índice de Arquitectura]] — entrada con mapa de la sección
	- [[Visión General del Sistema]] — diagrama maestro 3 capas
	- [[Stack y Versiones]] · [[Topología de Despliegue]]
	- [[Flujo Frontend (Next.js)]] · [[Flujo Backend (NestJS)]] · [[Flujo Workers (BullMQ)]]
	- [[Flujo End-to-End — Auth]] · [[Flujo End-to-End — Streaming]]
	- [[Modelo de Datos]] · [[Seguridad y Auth]]
	- [[Decisiones de Arquitectura (ADRs)]]
	- [[Estado del Proyecto — 3 dic 2026]] — **foto del proyecto hoy**: modelo, entornos, proveedores y qué falta
	- [[Estado de la Arquitectura — 16 sep 2026]] — foto de septiembre (modelo de propinas, superado)
	- [[Costos de Operación y Flujo de Dinero]] — tarifas de cada servicio y por dónde pasa el dinero

---

## 🧠 Mapa de conexiones clave

```
Qué es GlobeLiv
   └── El Diferenciador ─┬──► Sistema de Misiones ──► Pantalla 5 - Misiones
                         │                            └─► Flujo B - Crear una Solicitud
                         └──► Lección de Periscope

Filosofía del Producto ──► Reglas de UX que no se negocian
                            ├─► Pantalla 1 - Onboarding (regla #1, #2)
                            ├─► Sistema de Propinas (regla #4)
                            └─► Notificaciones Push (regla #3)

Streaming en Vivo ──► Pantalla 4 - Go Live
                  └─► Pantalla 3 - Player de Stream ──┬─► Sistema de Propinas
                                                       ├─► Pay-per-view
                                                       └─► Moderación Automática
                                                            └─► Flujo D - Reporte y Moderación

Sistema de Ratings ──► Pay-per-view (desbloqueo)
                   └─► Feed Personalizado (ordena)

Sistema de Seguir ──► Feed Personalizado (prioridad #1)
                  └─► Notificaciones Push (alta prioridad)

Pasaporte del Explorador ──► Pantalla 6 - Perfil
                          └─► Notificaciones Push

Modelo Económico ─┬─► Sistema de Propinas (10%)
                  ├─► Pay-per-view (20%)
                  ├─► Sistema de Misiones (15%)
                  └─► Wallet y Retiros

Métricas del MVP ──► Estrategia de Lanzamiento ──► Plan Post-MVP
                                              └──► Soporte al Usuario
                                                    └──► Legal Mínimo
```

---

## 📝 Notas sobre esta documentación

- Es la **traducción narrativa** del documento técnico `GLOBELIV_Especificacion.md`.
- Aquí solo están las **historias y conceptos** — no hay código, no hay esquemas de base de datos, no hay endpoints.
- El objetivo: **guiar las decisiones de producto** sin perderse en detalles técnicos.
- Cada vez que aprendas algo nuevo del proyecto, **agrégalo como una nota más** y conéctala con `[[wikilinks]]`.

---

### 🔗 Contacto
- **Fundador y Product Owner:** `adminglobeliv@gmail.com`
- **Dominio:** [globeliv.com](https://globeliv.com)
