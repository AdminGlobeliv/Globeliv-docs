# Sistema de Propinas

> [!warning] Apagado desde el 18 oct 2026
> Las propinas son del modelo anterior; la spec v3.1 las eliminó. El código se conserva apagado. Ver [[Estado del Proyecto — 3 dic 2026]].

Las propinas son la **forma principal de monetización** desde el día 1.

## Cómo funcionan

- Los viewers pueden enviar propinas **a partir de los 3 minutos de transmisión**. Antes de ese umbral el botón de propina está **desactivado** (con aviso), y el servidor rechaza cualquier intento anticipado. El umbral se mide desde `started_at` del stream.
- Montos sugeridos: **$1, $3, $5, $10** + opción personalizada.
- El streamer ve la propina **en tiempo real**: animación visual, sonido y actualización del contador.

## Reparto de dinero

> **Comisión de Stripe (real, no estimada):** la comisión de Stripe varía por país
> y tipo de tarjeta. Al CREAR el cobro se estima (2.9% + $0.30) solo para mostrar
> el reparto previsto; al CONFIRMARSE (webhook), se lee la comisión **real** del
> balance_transaction y se recalcula el split, así el streamer recibe el monto
> exacto. La comisión de Stripe se reparte 50/50 entre GlobeLiv y el streamer.
> **En Stripe** la comisión no es un cargo aparte: se descuenta del cobro (en el
> detalle del pago se ve "Cobrado / Comisión / Neto"). En propinas de $1 la
> comisión (~$0.33) se come casi todo el margen de la plataforma.

- **90% para el streamer.**
- **10% comisión** para GlobeLiv.
- (Las comisiones son configurables a nivel global, pero ese es el default.)

## Reglas que NO se negocian

- ✅ Las propinas se habilitan **a los 3 minutos de transmisión** y a partir de ahí están **siempre activas**.
- ✅ El streamer **no las puede desactivar** ni configurar el umbral: es una regla del sistema, no suya.
- ✅ **Propina mínima:** $1.
- ✅ **Retiro mínimo:** $5.00.

## Requisitos para recibir dinero

- El streamer debe completar **KYC** (verificación de identidad).
- Debe tener cuenta de cobros configurada.
- Hasta entonces, el dinero queda **acumulado en su wallet** dentro de la app.

## Reembolsos

- Stream cortado en menos de 2 minutos → **reembolso automático**.
- Insatisfacción subjetiva → **no procede**.

## Pay-per-view (separado)

Distinto a las propinas: el streamer puede cobrar **acceso pagado** ($1, $3, $5), pero **solo si tiene rating ≥ 4.5 y 20+ streams completados**. Hasta entonces, solo recibe propinas.

---

### Relacionado
- [[Flujo C - Recibir Propina]]
- [[Pantalla 3 - Player de Stream]]
- [[Pantalla 4 - Go Live]]
- [[Reglas de UX que no se negocian]]
