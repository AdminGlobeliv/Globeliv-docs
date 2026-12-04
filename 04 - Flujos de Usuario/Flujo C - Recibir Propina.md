# Flujo C — Streamer recibe propina

> [!warning] Superado desde el 18 oct 2026
> Las propinas se eliminaron con la spec v3.1. Ver [[Estado del Proyecto — 3 dic 2026]].

## Pasos

1. El streamer **está transmitiendo**.
2. Un viewer toca **"💝 Propina"** en el player.
3. **Selecciona monto**: $1, $3, $5, $10 o personalizado.
4. Confirma el pago (tarjeta guardada o nueva).
5. La pasarela de pagos **procesa la transacción**.
6. El sistema **notifica al streamer en tiempo real**:
   - **Animación visual** sobre el video: _"💝 [Nombre del viewer] te envió $3"_.
   - **Sonido sutil** de "ka-ching".
   - **Actualización del contador** de propinas.
7. El **90% va al streamer** (10% es comisión de GlobeLiv).

## Reglas importantes

- Las propinas se habilitan **a los 3 minutos de transmisión** y a partir de ahí están siempre activas. El streamer no las puede desactivar. Ver [[Reglas de UX que no se negocian]].
- La comisión es **configurable a nivel de plataforma** pero por defecto es 10%.
- El streamer debe haber completado **KYC** previamente para poder recibir el dinero.

## Por qué importa

Las propinas son la **principal fuente de monetización** desde el día 1 — incluso antes de que el streamer califique para pay-per-view (que requiere rating ≥ 4.5 y 20+ streams).

---

### Relacionado
- [[Sistema de Propinas]]
- [[Pantalla 3 - Player de Stream]]
- [[Pantalla 4 - Go Live]]
