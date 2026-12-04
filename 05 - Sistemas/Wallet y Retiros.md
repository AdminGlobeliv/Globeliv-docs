# Wallet y Retiros

> [!warning] Superado desde el 18 oct 2026
> Ya no hay saldo ni retiros del streamer: cobra una tarifa mensual fija por tramos que GlobeLiv paga en lote por Payoneer. Ver [[Estado del Proyecto — 3 dic 2026]].

El **dinero que gana el streamer** se acumula en su wallet hasta que decide retirarlo.

## Cómo se acumula

El saldo crece con:
- **Propinas recibidas** (90% del monto).
- **Pay-per-view cobrado** (80% del monto).
- **Misiones completadas** (85% del monto).

## Cómo se ve

Desde [[Pantalla 7 - Configuración]] → sección Wallet, el streamer ve:
- **Saldo disponible**.
- **Historial de transacciones**.
- **Desglose por fuente** (propinas, accesos, misiones).
- **Métodos de pago configurados**.
- Botón **"Retirar"**.

En su [[Pantalla 6 - Perfil|perfil]] también ve un resumen verde con _"Ganancias este mes"_.

## Requisitos para retirar

1. **KYC completado** (verificación de identidad con el proveedor de pagos).
2. **Cuenta bancaria o método de pago** configurado.
3. **Saldo ≥ $5.00 USD** (retiro mínimo).

Si no cumple alguno, el dinero sigue acumulándose pero **no se puede sacar**.

## Datos de cobro del streamer (pago manual)

Como los streamers **no abren cuenta Payoneer**, el pago se hace a su **cuenta bancaria** y el admin lo ejecuta a mano. El formulario de retiro pide los datos **según el país**:

- **Perú:** titular, documento (DNI/CE/Pasaporte), banco, tipo de cuenta, moneda (PEN/USD) y **CCI** (20 dígitos). No se pide número de cuenta ni identificación fiscal (RUC): el CCI basta para la transferencia y la plantilla de pago por lote de Payoneer solo usa titular + cuenta (decisión del 28 sep 2026).
- **Otro país** (los que Payoneer abarque): país, titular, banco, **SWIFT/BIC** e **IBAN** o número de cuenta. Se añaden formatos por país a medida que aparecen streamers de ellos.

Estos datos se guardan cifrables en `users.payout_details` (jsonb) y solo los ven el propio streamer y los admins. El admin ve un resumen legible al ejecutar el pago.

> ⚠️ **Privacidad:** con esto la app **SÍ almacena datos de cobro** del streamer (banco, CCI/IBAN, documento). Antes se delegaba en Payoneer para no guardarlos. La **Política de Privacidad debe actualizarse** para reflejarlo (tarea legal). Ver [[Legal Mínimo]].

## Tiempos

- La transferencia llega a la cuenta del streamer en función del proveedor (generalmente 2-7 días hábiles).
- Las propinas pasan **inmediatamente** al saldo disponible (no hay periodo de "pending").
- Las misiones pasan al saldo **después de completarse** (5+ minutos de transmisión).

## Bloqueo del wallet

El saldo se puede **congelar temporalmente** si:
- El streamer recibe una **suspensión** por moderación.
- Hay una **disputa de pago** abierta.
- Se detecta actividad fraudulenta.

## Por qué importa

El wallet es **el puente entre la actividad y el dinero real**. Si el wallet falla o es confuso, el streamer pierde la confianza en la plataforma instantáneamente.

---

### Relacionado
- [[Sistema de Propinas]]
- [[Pay-per-view]]
- [[Sistema de Misiones]]
- [[Modelo Económico]]
- [[Pantalla 7 - Configuración]]
