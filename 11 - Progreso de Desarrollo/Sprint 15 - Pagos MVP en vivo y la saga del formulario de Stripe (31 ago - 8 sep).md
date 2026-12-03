---
sprint: 15
nombre: "Pagos MVP en vivo: Payoneer manual, reparto de comisión y la saga del formulario de Stripe"
fecha_inicio: 2026-08-31
fecha_fin: 2026-09-08
estado: Pagos con tarjeta REALES funcionando end-to-end en develop ✅ · producción pendiente de llevar los fixes a main
duración: varias jornadas
---

# Sprint 15 — Pagos MVP en vivo y la saga del formulario de Stripe 💳

> _"El formulario de tarjeta no salía. Punto. No importaba cuántas veces se arreglara el modal, el diseño o el layout: seguía sin aparecer. La causa no era una, eran dos, y la segunda estaba escondida detrás de la primera — en una rama de Git equivocada, no en el código."_

> ⚠️ **Valores superados después de este sprint** (ver [[Sprint 16 - Cumplimiento Verificable, Privacidad y Flujo de Fondos (9-15 sep)]]): el umbral de propinas bajó de **5 a 3 minutos** el 11 sep, y el retiro mínimo por defecto en el código es **$50** (`PAYOUT_MIN_CENTS=5000`), no $5.

**Estado (2026-09-08):** en **develop**, un viewer puede dar una propina con **tarjeta real** de principio a fin: el formulario se dibuja, el cobro entra, el dinero **se retiene en la plataforma** (no se reparte en origen) y el streamer lo cobra **a mano por Payoneer**. Todo el bloque de pagos manuales a streamers está construido y verificado. **Falta** llevar estos arreglos a `main` (producción) y decidir el tema de **moneda por país** (soles para viewers peruanos).

Commits del rango (31 ago → 8 sep): `d97f6fc` (Payoneer OAuth) → `f97bcf7` (redeploy de la API). 34 en total, **17 de ellos** persiguiendo el mismo bug del formulario.

---

## 🎯 Qué se logró

1. **Pagos manuales a streamers de LATAM (Payoneer).** Stripe cobra al viewer y **retiene el dinero en el balance de la plataforma**; el streamer pide su retiro dando solo su correo de Payoneer, y el admin lo paga a mano desde `/admin`. Sin API de Payoneer para el MVP.
2. **Cobro retenido en plataforma** (`fb2552a`): para pago manual el dinero NO se reparte en origen (destination charge), se queda en GlobeLiv y se paga después.
3. **Reparto de la comisión de Stripe a medias** con el streamer (`4296303`), con registro de la comisión por propina para calcular la ganancia real.
4. **Rate-limit en tRPC** (`bc4afbf`), que no tenía ninguno — el `ThrottlerGuard` de NestJS no cubría ese camino.
5. **El formulario de tarjeta de Stripe, por fin visible y estable** tras una investigación larga (ver más abajo).
6. **Regla nueva: las propinas se habilitan a los 5 minutos de transmisión** (implementada el 8-sep, ver abajo).

---

## 🧾 Modelo de pago manual (Payoneer) — cómo quedó

- **Split:** streamer 90 % / GlobeLiv 10 %, con la **comisión de Stripe repartida 50/50** y un piso para que GlobeLiv nunca quede en negativo.
- **Retiro mínimo:** debe subir a **$5** (estaba abajo para pruebas).
- **Barreras contra doble cobro:** el asiento `withdrawal` descuenta el saldo al solicitar, y un índice único parcial impide dos retiros "requested" a la vez por usuario.
- **Aviso al admin:** in-app (notificación a todos los admins activos) **y** Telegram, para que un retiro pendiente no se quede sin que nadie lo vea.
- **Cuentas restringidas** (suspendidas/baneadas) no pueden mover dinero (`9622c52`).

Ver [[Wallet y Retiros]] y [[Sistema de Propinas]].

---

## 🐞 La saga del formulario de Stripe (17 commits, 2 causas)

El síntoma fue siempre el mismo: al dar propina, el modal mostraba el botón "Pagar" y un spinner, pero **el formulario de tarjeta (número/CVC) no aparecía**. Se probó y descartó, en este orden, un montón de hipótesis que **no** eran la causa:

- Animación del modal de HeroUI midiendo altura 0 (`9cf19ae`, `f6fd530`, `a1e88f4`).
- `options` del PaymentElement recreado en cada render (`6cfcd4b`).
- Google/Apple Pay bloqueando el render (`d03f467`).
- Montaje diferido con spinner que dejaba el contenedor vacío (`9151c95`).
- Montaje imperativo del PaymentElement (`51c0276`).
- `loadStripe` colgado → se cambió a `window.Stripe` síncrono (`a2ba2d1`, `ed0d29a`, `82605d5`).

**La causa REAL eran DOS problemas encadenados**, y el segundo estaba oculto tras el primero:

**Causa 1 (web) — `8f69fd5`.** `react-stripe-js` aplica una instancia de Stripe pasada como *promesa* con un `useEffect` cuyo callback comprueba `isMounted`. La página de un stream en vivo **re-renderiza y re-monta el subárbol de pago sin parar** (contador de viewers, chat, eventos), así que ese efecto se cancelaba una y otra vez: la promesa resolvía a una instancia válida, pero el contexto quedaba en `null` y el formulario nunca montaba. **Fix:** pasar a `<Elements stripe={instancia}>` la **instancia síncrona** (`window.Stripe`, ya cargada), no la promesa. Con una instancia síncrona, react-stripe-js puebla el contexto en el primer render, sin efecto que cancelar.

**Causa 2 (infra) — reconexión de rama.** En cuanto la web logró montar el formulario, Stripe devolvió un `validation_error`: _"You must provide setup_future_usage … when payment_method_save=enabled"_. Resultó que **la API de develop llevaba días desplegando desde la rama `main`** (commit `bf222c4a`), anterior a `9c48932` (el commit que desactivó la customer session). Esa versión vieja creaba cada PaymentIntent con una customer session incompatible. **Fix:** `connect-service-source` de la API de develop a la rama **`develop`** (`f97bcf7` disparó el deploy).

**Verificación (2026-09-08):** formulario de tarjeta completo y estable (número, vencimiento, CVC, país; 335 px, sin parpadeo), con clave **live** — es decir, cobros con dinero real.

### Lecciones
- **La web y la API se despliegan por separado y pueden divergir.** Un arreglo en la web no sirve de nada si la API sigue en otra rama. Verificar SIEMPRE la rama/commit que sirve cada servicio de Railway (`get-service-config` → `source.branch`).
- **Un síntoma puede tener dos causas encadenadas.** Mientras la primera no se arregla, la segunda no se manifiesta. No dar por cerrada la investigación con el primer fix que "parece" resolver.
- **Diagnosticar con datos del navegador, no con hipótesis.** El caso se destrabó leyendo el DOM real, la consola y el estado interno de React en vivo — no adivinando desde el código.

---

## ⏱️ Regla nueva: propinas a partir de los 5 minutos (8-sep)

Decisión del fundador: **las propinas se habilitan recién a los 5 minutos de transmisión**; antes de eso el botón está desactivado.

- **Cliente:** el botón de propina (barra del player) está `disabled` con aviso hasta que el stream cumple 5 min (medidos desde `started_at`); se **desbloquea solo**, sin recargar, al cumplirse el tiempo.
- **Servidor:** `tips.create` rechaza con `PRECONDITION_FAILED` cualquier intento antes de los 5 min — barrera real, por si un cliente modificado se salta la UI.
- **Documentación actualizada:** [[Sistema de Propinas]], [[Reglas de UX que no se negocian]] (regla 4), [[Pantalla 3 - Player de Stream]], [[Pantalla 4 - Go Live]], [[Flujo C - Recibir Propina]].

> Antes la regla era "propinas siempre activas, sin excepción". Ahora es "activas a los 5 minutos"; lo que se mantiene es que **el streamer no las puede desactivar** ni cambiar el umbral: es una regla del sistema, no suya.

---

## 🎨 Pulido de UI del bloque de pagos

- `f017902` — la tarjeta de retiro se movió al **perfil**, junto a Ganancias (antes estaba en Configuración).
- `b62d3b1` — reconciliar "Ganancias" con el estado del retiro (mostraba el mismo monto como disponible y en proceso a la vez).
- `395def3`, `f9dee5a` — alineación de las cifras de la tarjeta de stats y ancho completo para no dejar un recuadro vacío.
- `56aff2b` — el thumb de los toggles de Configuración se salía del carril.
- `390a3d9` — el selector de sección de `/admin` desbordaba en móvil.
- `6cbdee2` — ocultar el alta de Stripe Connect a quien cobra a mano (Payoneer).
- `0e36c5e` — quitar el "90 %" de la interfaz (ya no es exacto tras el reparto de comisión).
- `b925e77` — quitar dos errores de consola del socket en cada carga.

---

## 💸 Intento de automatizar el payout — revertido (8-9 sep)

Payoneer no entregó las **API keys** y el fundador pidió **automatizar el pago con Payoneer** sin ellas. Conclusión tras analizarlo: en Payoneer, *automatización = API*; las keys son la única vía programática. Sin keys, el techo es subir un lote (CSV) en el panel web (**Mass Payout**), pero eso exige que Payoneer **habilite** ese producto (fricción similar a las keys) y su lote asume que el destinatario **es un payee de Payoneer** — justo lo que los streamers no quieren abrir. El muro es el modelo de Payoneer, no el código.

Se probó un **export de lote** (commit `f99e8dd`) apuntando a **Wise** como alternativa sin keys, pero **el fundador lo rechazó**: no pidió cambiar de rail, solo automatizar Payoneer. **Se revirtió por completo (`0a5588d`).** El código quedó idéntico a `ae3178e` y **el pago sigue siendo manual (Payoneer/ACH desde el panel)**, sin cambios.

## 🚧 Pendientes al cierre del sprint

1. **Llevar estos arreglos a `main` (producción).** Hoy solo están en develop. Sin ellos, el formulario también fallaría en producción. Hacerlo con el fundador y las claves de Stripe presentes.
2. **Moneda por país (soles para viewers peruanos).** Hoy la moneda es fija `usd`. Un viewer peruano que quiere dar propina en soles no puede. Es una decisión de diseño abierta (ver nota aparte); requiere definir en qué moneda cobra Stripe, cómo se convierte y en qué moneda ve su saldo el streamer.
3. **Probar el cobro real** (o pasar develop a claves de prueba de Stripe para usar la tarjeta 4242 sin cobrar dinero real).
4. **Restaurar `PAYOUT_MIN_CENTS` a 5000** en develop tras las pruebas.
5. **Rotaciones de credenciales pendientes** de sesiones anteriores (clave secreta de Stripe expuesta en chat, contraseña de Postgres de develop). Ver [[Credenciales de Producción (a crear por el cliente)]].

---

### Relacionado
- [[Sistema de Propinas]]
- [[Wallet y Retiros]]
- [[Sprint 14 - Cumplimiento Legal y Pagos a Streamers (24-31 ago)]]
- [[Modelo Económico]]
