---
tipo: presupuesto
proyecto: GlobeLiv
sección: negocio
actualizado: 2026-09-16
precios-verificados: 2026-09-16
---

# Presupuesto de Operación

> **Cuánto cuesta mantener GlobeLiv funcionando cada mes**, según cuánta gente lo use. **Alcance: solo la app web**, que es lo único que se lanza; las apps nativas no entran en este presupuesto. Esta es la nota de negocio; el detalle técnico de cada tarifa y el análisis por transacción están en [[Costos de Operación y Flujo de Dinero]].
>
> Regla de oro: **el hosting es el piso, Agora es la variable.** Todo lo que no es video en vivo suma ~$100/mes y casi no se mueve. El video se paga por *minuto-participante*: cada persona mirando cuesta lo mismo que el streamer emitiendo.

---

## 📊 Tres escenarios

| | **Piloto Perú** | **Tracción** | **Crecimiento** |
|---|---|---|---|
| Streamers activos al mes | 20 | 100 | 500 |
| Streams por streamer / mes | 4 | 6 | 8 |
| Duración promedio | 45 min | 60 min | 60 min |
| Viewers concurrentes promedio | 8 | 15 | 25 |
| Horas transmitidas / mes | 60 | 600 | 4.000 |
| Minutos-participante (Agora) | 32.400 | 576.000 | 6.240.000 |

### Presupuesto resultante

| Rubro | Piloto | Tracción | Crecimiento | Cómo se cobra |
|---|---|---|---|---|
| **Agora — video en vivo** | $89 | $2.145 | $23.615 | $3,99 / 1.000 min-participante (HD ≤720p), 10.000 gratis, 5 % dto. desde 100k |
| Railway — egress | $0 | $1 | $15 | $0,05 / GB (chat, Socket.io, API) |
| **Railway — cómputo + Postgres + Redis** | $55 | $120 | $300 | Por RAM y vCPU usados, mínimo $20 |
| Vercel Pro (web) | $20 | $20 | $20 | Por asiento; Hobby no admite uso comercial |
| Resend (correo) | $0 | $0 | $20 | Gratis hasta 3.000 correos |
| Anthropic API (LLM) | $20 | $30 | $60 | Por uso — estimado |
| Dominio | $1 | $1 | $1 | $13/año prorrateado |
| Firebase FCM · Telegram · NSFW.js | $0 | $0 | $0 | Sin costo |
| **Total mensual** | **≈ $185** | **≈ $2.300** | **≈ $24.000** | |

### Cómo leerlo

| Indicador | Piloto | Tracción | Crecimiento |
|---|---|---|---|
| Costo por streamer activo | $9 | $23 | $48 |
| Costo por hora transmitida | $3,09 | $3,85 | $6,00 |
| Costo por viewer-hora | $0,39 | $0,26 | $0,24 |
| Peso de Agora en el total | 48 % | 93 % | 98 % |
| Propinas de $10 necesarias para cubrirlo (neto $0,71 c/u) | 261 | 3.251 | 33.790 |
| …por streamer al mes | 14 | 33 | 68 |

**Lo que dice la tabla:**

0. **No hay grabación de ningún tipo** (decisión del 16 sep, ver [[Replays]]). Agora Cloud Recording y R2 dejan de ser rubros del presupuesto.

1. **El piloto cuesta lo que cuesta el hosting.** Con 20 streamers y audiencias chicas, Agora entra casi entera en el free tier. Es un mes de $200.
2. **A partir de tracción, Agora es el presupuesto.** El costo no crece con los streamers registrados: crece con **viewers × minutos**. Duplicar la audiencia promedio casi duplica la factura.
3. **La cobertura por propinas es exigente.** En tracción, cada streamer tendría que generar ~34 propinas de $10 al mes solo para pagar la infraestructura. El margen real por propina ($0,71 sobre $10) es chico porque la comisión de Stripe se reparte con el streamer; ver [[Modelo Económico]].
4. **Railway sube a saltos.** ~$55 con una instancia, ~$120 al escalar API y Socket.io, ~$300 con réplicas y bases más grandes.

---

## 🧱 Gastos fijos (se pagan aunque nadie transmita)

| Concepto | Costo | Frecuencia | Estado |
|---|---|---|---|
| Railway (api, workers, Postgres, Redis) | $20 mínimo · ~$55 real | Mensual | Activo |
| Vercel Pro | $20 por asiento | Mensual | **Revisar plan: hoy Hobby, no válido para uso comercial** |
| Resend | $0 → $20 al superar 3.000 correos | Mensual | Implementado, dominio por verificar |
| Anthropic API | Variable, presupuestar $20-60 | Mensual | Configurable |
| Dominio globeliv.com | ~$13 | Anual | Activo |
| Apple Developer ($99/año) · Google Play ($25) | $0 hoy | — | **Fuera de alcance:** el lanzamiento es solo web |
| Firebase FCM, Telegram, NSFW.js, Google OAuth | $0 | — | Sin costo |

**Piso mensual: ~$95-105** antes de transmitir un solo minuto.

---

## 📈 Gastos variables (escalan con el uso)

| Concepto | Unidad | Tarifa | Qué lo mueve |
|---|---|---|---|
| Agora — video en vivo | minuto-participante | $0,00399 | Viewers concurrentes × duración |
| Railway — egress | GB | $0,05 | Chat, presencia, reacciones (no video) |
| Railway — cómputo | GB RAM-mes / vCPU-mes | ~$10 / ~$20 | Usuarios concurrentes en API y Socket.io |
| Stripe | por cobro | 2,9 % + $0,30 | Volumen de propinas y misiones |

### Fórmulas

```
Minutos de stream     = streamers × streams_por_mes × duración_min
Minutos-participante  = minutos_de_stream × (1 + viewers_promedio)
Agora en vivo         = max(0, min_participante − 10.000) × $0,00399 × (0,95 si ≥ 100k)
Egress Railway        = minutos_de_stream × viewers × 0,05 MB / 1024 × $0,05
```

---

## 🚫 Lo que NO está en este presupuesto

Rubros reales sin precio cerrado todavía. Cualquiera de ellos puede cambiar la tabla:

| Rubro | Impacto potencial | Qué falta |
|---|---|---|
| Comisión de tiendas en móvil | 15-30 % de cada propina en iOS/Android | No aplica al lanzamiento web; revisar solo si algún día se publican las apps nativas |
| **Costo por retiro (Payoneer)** | Cargo por pago + margen de conversión a soles | Contrato de Mass Payout; depende de la respuesta del abogado |
| **Contracargos** | $15 por disputa + el monto devuelto | Se asume; con destination charges la responsabilidad es de la plataforma |
| **Honorarios legales y contables** | Delaware, 1099/1042-S, Perú | Presupuestar aparte |
| **Descuentos por volumen en Agora** | Reducen el escenario Crecimiento | Se negocian por encima de 100k min/mes |

---

## 🛠 Calculadora

Las mismas fórmulas, con sliders, en `_recursos/presupuesto-globeliv.html` (abrir en el navegador) o en el artifact *Presupuesto GlobeLiv* de Claude. Para recalibrar esta nota con números reales: cambiar los cinco supuestos de la primera tabla y volver a correr las fórmulas.

---

### Relacionado
- [[Costos de Operación y Flujo de Dinero]] — tarifas verificadas, tablas por transacción y flujo del dinero
- [[Modelo Económico]] — comisiones, mínimos y margen real por propina
- [[Estado de la Arquitectura — 16 sep 2026]] — qué está activo y qué sigue en mock
- [[Topología de Despliegue]] — qué corre en Railway y Vercel
- [[Métricas del MVP]] · [[Estrategia de Lanzamiento]]

### Fuentes (16 sep 2026)
- Agora: agora.io/en/pricing/interactive-live-streaming · docs.agora.io/en/cloud-recording/overview/pricing
- Stripe: stripe.com/pricing · stripe.com/connect/pricing
- Cloudflare R2: developers.cloudflare.com/r2/pricing
- Railway: railway.com/pricing · Vercel: vercel.com/pricing
