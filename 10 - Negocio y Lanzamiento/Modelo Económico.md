# Modelo Económico

> [!warning] Superado desde el 18 oct 2026
> La spec v3.1 eliminó las propinas y el reparto 90/10: GlobeLiv vende Artículos digitales a precio fijo y paga a cada streamer una tarifa mensual fija. Ver [[Estado del Proyecto — 3 dic 2026]].

Cómo gana dinero GlobeLiv y cómo se reparte con los streamers.

## Las 3 fuentes de ingreso

| Fuente | Quién paga | Cuándo |
|---|---|---|
| **Propinas** | Viewer al streamer, voluntario | Durante el stream |
| **Pay-per-view** | Viewer al streamer, obligatorio para entrar | Al entrar al stream |
| **Misiones con recompensa** | Viewer que crea una solicitud | Al crearla (escrow) |

## Comisiones de la plataforma

| Tipo | % GlobeLiv | % Streamer | Variable |
|---|---|---|---|
| Propinas | **10%** | 90% | `STRIPE_PLATFORM_FEE_BPS=1000` |
| Misiones | **20%** | 80% | `PLATFORM_FEE_MISSIONS_BPS=2000` |
| Pay-per-view | **20%** | 80% | (aún no implementado) |

Las comisiones están **configurables a nivel global** (sin redeploy).

> ⚠️ **El porcentaje retenido no es la ganancia.** De ese 10 % sale la comisión entera de Stripe, y además la mitad de esa comisión se le descuenta al streamer. El margen real por propina es `0,0855 × monto − $0,15`: una propina de $1 deja **$0,00** y el equilibrio está en **$1,75**. Las tablas completas están en [[Costos de Operación y Flujo de Dinero]].

## Mínimos

*(Valores vigentes en `develop` al 16 de septiembre de 2026.)*

- **Propina mínima:** **$1.00** (`STRIPE_MIN_TIP_CENTS=100`), y solo **a partir de los 3 minutos** de transmisión
- **Recompensa mínima de misión:** **$1.00** (`MISSION_MIN_REWARD_CENTS=100`)
- **Retiro mínimo:** **$50.00** (`PAYOUT_MIN_CENTS=5000`), procesado manualmente por el admin
- **Duración mínima para validar una misión:** **10 minutos acumulados** transmitiendo; si no se cumple en 24 h, la reserva de tarjeta se libera

## Qué se activa cuándo

| Funcionalidad | Disponible desde |
|---|---|
| Propinas | Día 1 |
| Misiones | Sprint 5 |
| Pay-per-view (a nivel plataforma) | Mes 4 a 6 post-lanzamiento |
| Pay-per-view (por streamer) | Rating ≥ 4.5 + 20 streams |

## Suposiciones del negocio

- El **streamer típico** vivirá mayormente de propinas en el primer año.
- Solo el **5-10% top** de streamers calificarán para pay-per-view.
- Las **misiones** son el diferenciador, pero al inicio probablemente serán < 20% del volumen total.

## A futuro

Ver [[Plan Post-MVP]]: suscripciones, MercadoPago para Perú, NFTs / coleccionables, ads para usuarios free.

---

### Relacionado
- [[Presupuesto de Operación]] — cuánto cuesta mantener la plataforma al mes
- [[Costos de Operación y Flujo de Dinero]] — el margen real después de comisiones
- [[Sistema de Propinas]]
- [[Pay-per-view]]
- [[Sistema de Misiones]]
- [[Wallet y Retiros]]
- [[Métricas del MVP]]
- [[Plan Post-MVP]]
