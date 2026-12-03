---
sprint: 13
nombre: Monetización Real, Estabilidad del Directo y Landing
fecha_inicio: 2026-07-31
fecha_fin: 2026-08-19
estado: ✅ Cerrado y desplegado a develop
duración: ~10 jornadas (en paralelo al Sprint 12 móvil)
---

# Sprint 13 — Monetización Real, Estabilidad del Directo y Landing 💳🔥

> _"Stripe pasó de mock a test real y salieron a la luz todos los bordes: contadores que duplicaban, modales encadenados, y teléfonos que se recalentaban transmitiendo. Nada de esto se ve en una demo de cinco minutos."_

**Estado (2026-08-19):** cerrado y desplegado. Corrió **en paralelo al Sprint 12** (móvil): mientras iOS y Android se construían, la web pasó de "funcionalmente completa" a "aguanta uso real".

---

## 🎯 Objetivo

No hubo un objetivo declarado de antemano: este sprint es lo que apareció al **activar Stripe en modo test** (`cff1c75`, `9176ed6`) y usar la app de verdad en móviles reales. Se agrupa aquí en cuatro frentes.

---

## 🛠 Lo que se construyó

### 1. Propinas — de mock a dinero de prueba (31 jul - 4 ago)

Al encender Stripe test aparecieron errores que el mock ocultaba:

- **El contador duplicaba** ($3 se mostraba como $6) — `8c5ff82`.
- **El monto del popup no se respetaba** ($5 cobraba $3) y el contador se perdía al refrescar — `a1bce51`.
- **Paso de monto duplicado** al abrir el modal — `3cb5afd`.
- **Orden del flujo corregido:** la confirmación va **después** de la tarjeta, no antes, y se guarda la tarjeta — `2028885`. Más tarde la confirmación se separó a su propio modal — `29404cc`.
- **Auto-cierre del modal de gracias** (~2,2 s) para devolver al usuario a la transmisión — `53f13d6`.
- **Se quitó el widget flotante de Stripe Link**, que se colaba encima del player.
- **Seguridad anti-envíos-grandes:** confirmación explícita por encima de $20 y **tope de $200** — `ae63d60`.

### 2. Misiones con dinero real — escrow (3-4 ago)

- **Escrow de recompensas con Stripe** (`06f0d8e`): la misión pagada retiene el importe hasta que se cumple, con reparto **80/20**. Cierra lo que el Sprint 5 dejó en mock.
- **Onboarding Connect más liviano** para streamers, con menos KYC de entrada — `756e25d`.
- Avisos de misión aceptada/cumplida, card en vivo y etiqueta en el player — `0a00bd5`; badge **🎯 Misión** en las cards de Explorar — `b67875b`.
- Nombre del creador en vez del `@username` autogenerado — `6fb508c`.

### 3. Estabilidad del directo — el problema del calor (31 jul - 4 ago)

El frente más largo del sprint. Los móviles de los streamers **se recalentaban** transmitiendo, y el remedio obvio (bajar calidad) degradaba el producto.

- **Escalera de encoder adaptativa** (`1678588`): el encoder baja de peldaño solo cuando hace falta y **recuerda el peldaño**, arrancando prudente (`0dfc2f9`). Un bug de "encadenar bajadas por leer una media vieja" se corrigió en `702bd3c`.
- **Interruptor de códec de publicación** para diagnosticar (`86014af`) y **diagnóstico del encoder** visible con `?debug=1` (`f34ad8d`, `f030852`).
- Se probó y **se revirtió por completo el modo reposo del host** (`539cc04`): añadía más problemas que los que resolvía.
- Decisión final: **mantener 720p en móvil** y mitigar el calor apagando el dual-stream, no bajando resolución (`7c5e7fe`, revisando `03a5df8`).
- **Calidad del viewer:** capa baja a 360p con fallback menos agresivo y recuperación (`23e6493`).

### 4. Go Live — sacar al streamer de los atascos (3-4 ago)

Una tanda de fixes de un mismo síntoma: el host se quedaba bloqueado sin saber por qué.

- Mensaje claro de **permiso de cámara** + botón Reintentar (`216eb12`), distinguiendo **permiso denegado de nunca preguntado** (`b246201`).
- Salida cuando la cámara **tarda demasiado** en abrir, en vez de spinner infinito (`98e0f73`), y mensaje claro cuando está **ocupada por otra app** (`1dc2a86`).
- Reanudar con la **cámara correcta**, corregir el espejo y evitar salir sin querer (`1353f62`).
- **Transmisión fantasma y misión atascada** cuando el host no arrancaba (`729a4c1`).
- Sin diálogo "¿Abandonar el sitio?" al terminar (`1b46c5b`).

### 5. Feed y realtime (3-4 ago)

- **Stream fantasma** en Explorar tras terminar la transmisión (`5a6a806`).
- El host recibe el **conteo actual al conectarse** + reconciliación anti-drift del viewer count (`54c1fb6`).
- Sin fila vacía en el home cuando hay pocos seguidos en vivo (`17c3588`).
- Redirigir al viewer a la siguiente transmisión al terminar (`aec714e`).
- Pantalla verde / `UID_CONFLICT` de Agora en dev, y banner de propina para el host (`a44ba98`).

### 6. Webcams del mundo (5 ago)

- **Catálogo curado de YouTube Live** con player in-app (`a49a9d1`), tabla `world_webcams`. Responde al arranque en frío: el feed nunca está vacío aunque no haya streamers en vivo.

### 7. Landing provisional y consentimiento legal (17-19 ago)

- **Consentimiento explícito** de Términos y Privacidad en el registro (`313c7b9`) y también al registrarse con Google (`72e9f6f`). Es el cimiento sobre el que S14 construyó la verificación de edad.
- **Landing provisional** de `globeliv.com` con lista de espera (`9fdffec`), encendida en el build de producción (`e37ee45`).
- La decisión de mostrarla se movió de una `NEXT_PUBLIC_` a **`VERCEL_ENV`** (`362932a`): la variable del workflow se ignoraba porque `vercel build` usa las del proyecto, no las del runner, y producción salió con la app en vez de la landing.
- Selector de idioma con banderas (`4a17aa1`, `114aefc`).

---

## 🧱 Decisiones que conviene recordar

1. **No bajar la resolución para combatir el calor.** Se mantuvo 720p y se apagó el dual-stream. Bajar calidad era el arreglo fácil y degradaba justo lo que vende el producto.
2. **El modo reposo del host se eliminó entero**, no se parcheó. Se probó, dio más problemas de los que resolvía y se revirtió.
3. **La landing se decide con `VERCEL_ENV`**, que Vercel sí inyecta en el build, y no con una variable del workflow que se ignoraba en silencio.
4. **Tope duro de $200 por propina** más confirmación sobre $20: es tan antifraude como protección del usuario.

---

## 🧾 Deuda técnica dejada aquí

- `c4e693d` bajó **temporalmente** el umbral de cumplimiento de misión de 10 a 5 minutos "para probar". El propio commit dice *revertir tras probar* — **comprobar si se revirtió**.
- Las webcams del mundo no tienen health-check automático: si un canal de YouTube muere, la card queda rota hasta que alguien lo note. (Los fixes de `c0e7a33`, `4a308f0` y `fe42c09` del 25 ago fueron exactamente eso, a mano.)

---

## 🔗 Conexiones

- Corre en paralelo a: [[Sprint 12 - App Móvil Nativa iOS + Android (arranque 8 jul)]]
- Cierra lo que dejó abierto: [[Sprint 4 - Pagos y Wallet (1-2 jun)]] (escrow), [[Sprint 5 - Misiones (2-3 jun)]]
- Sigue en: [[Sprint 14 - Cumplimiento Legal y Pagos a Streamers (24-31 ago)]]
- Producto / por qué: [[Modelo Económico]], [[Wallet y Retiros]]
