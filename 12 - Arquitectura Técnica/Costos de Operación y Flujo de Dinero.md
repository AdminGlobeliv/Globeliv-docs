---
sección: arquitectura
tema: costos
actualizado: 2026-09-16
---

# Costos de Operación y Flujo de Dinero

> Qué se paga, a quién, y por qué unidad. Los porcentajes de reparto viven en [[Modelo Económico]]; acá está el **costo** de sostener la plataforma y la **cuenta real** de cada transacción.
>
> ⚠️ Precios de proveedores verificados el 16 de septiembre de 2026 en sus páginas públicas. Son tarifas de lista: cambian, y a volumen se negocian. Las fuentes están al final.

---

## 🧮 Las cuatro familias de gasto

```mermaid
flowchart LR
    A["1 · Fijos<br/>hosting y plataforma"] --- B["2 · Por minuto<br/>Agora"]
    B --- C["3 · Por transacción<br/>Stripe"]
    C --- D["4 · Por salida<br/>retiros al streamer"]
```

1. **Fijos** — se pagan aunque nadie transmita (Railway, Vercel, dominio, cuentas de desarrollador).
2. **Variables por uso** — escalan con **minutos-participante** y con **GB almacenados**.
3. **Transaccionales** — un porcentaje de cada propina y cada misión.
4. **De salida** — lo que cuesta sacar el dinero hacia el streamer.

La trampa del modelo: **el ingreso escala con propinas, el costo de Agora escala con viewer-minutos.** Un stream muy visto y poco propinado pierde dinero.

---

## 📊 Presupuesto mensual por escenario

Lo que cuesta **mantener el aplicativo funcionando** según cuánta gente lo use. Tres escenarios con supuestos explícitos; la calculadora interactiva permite mover cada número.

| | **Piloto Perú** | **Tracción** | **Crecimiento** |
|---|---|---|---|
| Streamers activos | 20 | 100 | 500 |
| Streams por streamer / mes | 4 | 6 | 8 |
| Duración promedio | 45 min | 60 min | 60 min |
| Viewers concurrentes promedio | 8 | 15 | 25 |
| **Minutos-participante Agora** | 32.400 | 576.000 | 6.240.000 |
| Agora — en vivo | $89 | $2.145 | $23.615 |
| Railway egress | $0 | $1 | $15 |
| Railway (cómputo + DBs) | $55 | $120 | $300 |
| Vercel Pro | $20 | $20 | $20 |
| Resend · Anthropic · dominio | $21 | $31 | $81 |
| **Total mensual** | **≈ $185** | **≈ $2.300** | **≈ $24.000** |
| Por streamer activo | $9 | $23 | $48 |
| Por hora transmitida | $3,09 | $3,85 | $6,00 |
| Peso de Agora en el total | 48 % | 93 % | 98 % |

**Lectura:** el piloto se sostiene con poco más de lo que cuesta el hosting, pero a partir de tracción **Agora es el presupuesto**. El costo no crece con los streamers sino con **viewers × minutos**: duplicar la audiencia promedio casi duplica la factura.

**Lo que no está en la tabla** (porque aún no tiene precio cerrado): comisiones de tienda en móvil (15-30 % si Apple/Google exigen su pasarela), costo por retiro vía Payoneer, contracargos ($15 cada uno), honorarios legales y contables, y el pago único de Google Play ($25).

> Versión de negocio de esta tabla: [[Presupuesto de Operación]]. Calculadora con sliders: `_recursos/presupuesto-globeliv.html`.

---

## 1 · Gastos fijos mensuales

| Servicio | Plan | Costo | Nota |
|---|---|---|---|
| **Railway** (api + workers + Postgres + Redis) | Pro, uso medido | **$20/mes mínimo** (incluye $20 de crédito); estimado real **$50-70/mes** en MVP | Memoria $0.00000386/GB-s ≈ **$10/GB-mes** · CPU $0.00000772/vCPU-s ≈ **$20/vCPU-mes** · egress **$0.05/GB** · volumen ≈ **$0.156/GB-mes** |
| **Vercel** (web) | **Pro $20/mes por asiento** | $20/mes | Hobby es gratis pero **no admite uso comercial**: al facturar propinas hay que estar en Pro |
| **Resend** (correo) | Free 3.000 correos/mes | $0 → $20/mes al pasar | Libro de Reclamaciones y acuses |
| **Firebase FCM** (push) | Gratis | $0 | Sin costo por mensaje |
| **Telegram** (alertas admin) | Gratis | $0 | |
| **NSFW.js** (moderación de imagen) | Open source | $0 | Consume CPU dentro de Railway |
| **Anthropic API** | Por uso | Variable | Depende del volumen de tareas LLM |
| **Dominio** `globeliv.com` | Anual | ~$12-15/año | |
| Apple Developer · Google Play | — | $0 hoy | Fuera de alcance: el lanzamiento es solo web |

**Piso realista hoy: ~$65-85/mes** más lo que consuma Agora y Stripe.

---

## 2 · Costo por transmisión — Agora

Agora factura **minutos por participante** (el host cuenta igual que cada viewer) y cobra según la resolución agregada. GlobeLiv tiene techo **720p**, así que cae en la banda **Video HD**.

| Concepto | Tarifa |
|---|---|
| Free tier | **10.000 min/mes** por cuenta |
| Audio | $0,99 / 1.000 min |
| **Video HD (≤720p) ← el nuestro** | **$3,99 / 1.000 min** = $0,00399 por minuto-participante |
| Video Full HD | $8,99 / 1.000 min |
| Cloud Recording HD | **$5,99 / 1.000 min** = $0,00599 por minuto grabado |

### Lo que cuesta una hora de transmisión

| Viewers concurrentes | Minutos-participante | Costo Agora | Con grabación |
|---|---|---|---|
| 0 (solo el host) | 60 | **$0,24** | $0,60 |
| 5 | 360 | **$1,44** | $1,80 |
| 20 | 1.260 | **$5,03** | $5,39 |
| 50 | 3.060 | **$12,21** | $12,57 |
| 100 | 6.060 | **$24,18** | $24,54 |

> El free tier de 10.000 minutos se agota con **ocho** streams de una hora con 20 viewers. No es un colchón, es una prueba de concepto.

**Lo que ya baja este costo:** el gobernador térmico (`720p30 → 480p20`) reduce bitrate pero **no** el precio — Agora cobra por banda de resolución, y todo lo que esté por debajo de 720p paga la misma tarifa HD. El dual-stream de desktop (capa baja 640×360) tampoco cambia de banda. **Bajar de banda solo ocurriría emitiendo en audio**, no aplica al producto.

---

## 3 · Costo por almacenamiento — Cloudflare R2

| Concepto | Tarifa |
|---|---|
| Almacenamiento estándar | **$0,015 / GB-mes** |
| Operaciones Clase A (escritura) | $4,50 / millón |
| Operaciones Clase B (lectura) | $0,36 / millón |
| **Egress (salida de datos)** | **$0** |
| Free tier | 10 GB-mes · 1M Clase A · 10M Clase B |

> **Decisión 16 sep 2026:** GlobeLiv no graba transmisiones de ningún tipo ([[Replays]]). Agora Cloud Recording y R2 quedan fuera del presupuesto; los números de abajo se conservan solo como referencia de lo que costaría si algún día se reabriera.

Una hora grabada a 720p pesa **~0,7-1,1 GB**. Con una retención de **7 días** (la definitiva la fija el abogado):

- Costo de guardar 1 hora de replay ≈ **$0,004**
- 100 horas grabadas al mes ≈ **$0,40/mes**

Que el egress sea gratis es la razón por la que R2 gana contra S3 acá: los replays se ven muchas veces y no se paga por servirlos.

---

## 4 · Costo por transacción — Stripe

### Tarifas de lista (EE. UU.)

| Concepto | Costo |
|---|---|
| Tarjeta doméstica | **2,9 % + $0,30** |
| Tarjeta internacional | **+1,5 %** |
| Conversión de moneda | **+1 %** |
| Disputa / contracargo | **$15 por disputa** |
| Connect — cuenta activa mensual *(modelo "you handle pricing")* | $2 por cuenta activa |
| Connect — payout enviado | 0,25 % + $0,25 |
| Connect — payout transfronterizo | desde 0,25 % del volumen |

### Cómo queda una propina de verdad

El código reparte así: **90 % al streamer, 10 % retenido** y la comisión de Stripe **se divide mitad y mitad**. Lo retenido **no es la ganancia**: de ahí sale el pago entero a Stripe.

> **Neto GlobeLiv (propina, tarjeta doméstica) = 0,0855 × monto − $0,15**

| Propina | Comisión Stripe | Cobra el streamer | Retiene la plataforma | **Neto real GlobeLiv** |
|---|---|---|---|---|
| $1,00 | $0,33 | $0,67 | $0,33 | **$0,00** |
| $2,00 | $0,36 | $1,62 | $0,38 | **$0,02** |
| $5,00 | $0,45 | $4,27 | $0,73 | **$0,28** |
| $10,00 | $0,59 | $8,70 | $1,30 | **$0,71** |
| $20,00 | $0,88 | $17,56 | $2,44 | **$1,56** |
| $50,00 | $1,75 | $44,12 | $5,88 | **$4,13** |

**El punto de equilibrio está en $1,75.** Por debajo de eso el tope del código impide perder dinero, pero la plataforma gana **cero**: la propina mínima vigente de **$1** es, económicamente, trabajo gratis. Con tarjeta internacional el equilibrio sube a **~$1,92**, y con conversión de moneda a **~$2,05**.

### Misiones (80 / 20)

> **Neto GlobeLiv (misión) = 0,1855 × monto − $0,15**

| Recompensa | Comisión Stripe | Cobra el streamer | **Neto real GlobeLiv** |
|---|---|---|---|
| $1,00 | $0,33 | $0,63 | **$0,04** |
| $5,00 | $0,45 | $3,77 | **$0,78** |
| $10,00 | $0,59 | $7,70 | **$1,71** |
| $25,00 | $1,03 | $19,48 | **$4,49** |
| $50,00 | $1,75 | $39,12 | **$9,13** |

Equilibrio en **$0,81**, muy por debajo del mínimo de $1. La reserva con captura manual ayuda: **una misión que no se cumple y se libera a las 24 h no paga comisión**, porque nunca se captura.

### Dos costos que no aparecen en la tarifa

- **Contracargos.** Con destination charges la responsabilidad es de la plataforma: $15 por disputa **más** el monto devuelto, aunque el streamer ya haya cobrado su parte.
- **Reembolsos.** Stripe no devuelve su comisión al reembolsar, así que un reembolso completo se paga con dinero de GlobeLiv.

---

## 5 · Costo de sacar el dinero (retiros)

Mínimo de retiro vigente: **$50** (`PAYOUT_MIN_CENTS=5000`), procesamiento manual por el admin.

| Ruta | Estado | Costo |
|---|---|---|
| **Stripe Connect** (reparto en origen) | **No elegible para Perú** | Estaría cubierto por el cobro; sin costo extra de salida |
| **Stripe cross-border payouts** | Evaluado, sin integración terminada | desde **0,25 %** del volumen |
| **Payoneer Mass Payout** | Solo OAuth construido; espera al abogado | **A confirmar con el contrato** — hay cargo por pago y margen de conversión a moneda local |
| **ACH/wire manual desde Mercury** | Es lo que hace hoy el CSV | ACH doméstico normalmente $0; internacional con costo de wire |

El mínimo de $50 existe justamente para que el costo fijo de cada salida no se coma el pago.

---

## 🔁 Por dónde pasa el dinero

### Hoy (Stripe reparte en el origen)

```mermaid
flowchart LR
    V["👤 Viewer<br/>$10"] -->|tarjeta| S["💳 Stripe"]
    S -->|$8,70| ST["🎥 Cuenta del streamer"]
    S -->|$1,30| G["🏦 GlobeLiv (Mercury)"]
    S -->|$0,59| SF["Comisión Stripe"]
    G -.->|neto real $0,71| N["Margen"]
```

La parte del streamer **nunca** toca una cuenta de GlobeLiv. Es una decisión de diseño escrita en el schema: *no custodiamos fondos*.

### Lo propuesto para Perú (y por qué está frenado)

```mermaid
flowchart LR
    V["👤 Viewer<br/>$10"] -->|tarjeta| S["💳 Stripe"]
    S -->|$10 completos| G["🏦 GlobeLiv (Mercury)"]
    G -->|días después, $8,70| P["🌐 Payoneer"]
    P --> ST["🎥 Streamer en Perú"]
```

Acá GlobeLiv **sostiene dinero ajeno** entre el cobro y el pago, y eso es lo que se consultó al abogado el 15 de septiembre: si convierte a la empresa en transmisor de dinero o si aplica la excepción de *agente del beneficiario*. **Hasta que llegue la respuesta, este circuito no se implementa.**

Detalle completo: `Globeliv/docs/cumplimiento/flujo-de-fondos.md`.

---

## ⚠️ Riesgos de costo que todavía no están cuantificados

1. **Comisión de las tiendas en móvil.** No aplica mientras el lanzamiento sea solo web. Si algún día se publican las apps nativas, Apple o Google pueden exigir su pasarela (15-30 %) sobre las propinas.
2. **Payoneer sin tarifa cerrada.** Sin contrato firmado, el costo de cada retiro es una incógnita.
3. **Uso de la API de Anthropic** — sin techo definido.
4. **Egress de Railway** ($0,05/GB) crece con el chat y el tráfico de Socket.io, no con el video.
5. **Cobro en soles** sigue siendo un asunto de diseño pendiente: el circuito documentado trabaja en USD y cada conversión suma 1 %.

---

## 📐 Fórmulas para recalcular

```
Agora            = (1 + viewers) × minutos × $0,00399
Grabación        = minutos × $0,00599
R2               = GB × días_retención/30 × $0,015
Stripe (dom.)    = 0,029 × monto + $0,30
Neto propina     = 0,0855 × monto − $0,15
Neto misión      = 0,1855 × monto − $0,15
```

---

## 🔗 Relacionado

- [[Estado de la Arquitectura — 16 sep 2026]] — qué está activo y qué está en mock
- [[Modelo Económico]] — los porcentajes de reparto y los mínimos
- [[Topología de Despliegue]] — qué corre en Railway y en Vercel
- [[Wallet y Retiros]] · [[Sistema de Propinas]] · [[Sistema de Misiones]]

### Fuentes de precios (16 sep 2026)
- Agora — Interactive Live Streaming: https://www.agora.io/en/pricing/interactive-live-streaming/
- Agora — Cloud Recording: https://docs.agora.io/en/cloud-recording/overview/pricing
- Stripe — Pricing: https://stripe.com/pricing · Connect: https://stripe.com/connect/pricing
- Cloudflare R2: https://developers.cloudflare.com/r2/pricing/
- Railway: https://railway.com/pricing
- Vercel: https://vercel.com/pricing
