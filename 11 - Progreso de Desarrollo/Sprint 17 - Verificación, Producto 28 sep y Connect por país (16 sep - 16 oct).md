---
sprint: 17
nombre: "Verificación de identidad, doc de producto del 28 sep y Stripe Connect por país"
fecha_inicio: 2026-09-16
fecha_fin: 2026-10-16
estado: En develop ✅ · el modelo de propinas quedó superado por la spec v3.1 del 18 oct
commit_final: f3ccdce
---

# Sprint 17 — Verificación, Producto 28 sep y Connect por país 🪪

> El último sprint del modelo de propinas. Se cerró la verificación de identidad del streamer, se implementó el documento de producto del 28 sep y se corrigió cómo se crean las cuentas de Stripe Connect. Un mes después, la spec v3.1 cambió el modelo de negocio y casi todo lo de dinero quedó apagado.

**Commits del rango:** 39 (`05db38d` → `f3ccdce`).

---

## 🎯 Qué se logró

1. **Verificación de identidad al darse de alta como streamer** y control 18+ sin huecos (`d84d1b2`). El nombre de cobro es el nombre verificado y el primer stream tiene una retención de 48 h (`5577273`).
2. **Antifraude:** cruce de cuentas por red, dispositivo y tarjeta (`f2f1f83`).
3. **Seguridad web:** CSP estricta, ya no solo de informe (`76f3ccc`).
4. **Pagos al streamer:** flujo manual por Payoneer por defecto para quien no tiene Stripe Connect (`5839a99`); el país del streamer decide si cobra por Connect o a mano (`1029cb2`); el formulario de cobro ya no pide RUC ni número de cuenta en Perú (`a870a9f`); el streamer ve su ganancia neta en vivo (`0ee4233`, `440a9ba`).
5. **Documento de producto del 28 sep** (`ae07818`, `0365b5a`, `00b0d7e`): métricas, propinas diferidas y con saldo, PPV, reglas de formato, misiones y resumen del streamer. Se activaron §5 y §6 (`ae20edb`) y el desglose tipo recibo cuando el viewer paga el procesamiento (`bc6e328`).
6. **Grabaciones:** retención única de 30 días para todo (`a7a0bf7`). La grabación sigue **apagada**: la Política de Privacidad dice que GlobeLiv no graba.
7. **Stripe Connect por país:** las cuentas se creaban todas como de EE. UU.; ahora se crean en el país del streamer con contrato `full` (`3ad8059`). Entre el 29 sep y el 10 oct se sacó la evidencia de los registros de Stripe para el abogado.
8. **Arreglos del directo:** el host ya no se cierra a los 2 min ni por un frame NSFW aislado (`1e0c9b3`); «Seguir transmitiendo» reinicia el cierre por audiencia cero (`ec1f322`); el host ve la propina al instante (`568d5f0`, `f3ccdce`).

---

## 🧭 Decisiones

- La comisión de Stripe quedó confirmada por el fundador.
- Las apps nativas quedan fuera de todo análisis (29 sep).
- Se retiró el catálogo de webcams de YouTube del inicio (`27575a1`).

## ➡️ Qué pasó después

La spec v3.1 del 18 oct eliminó las propinas y el reparto 90/10: ver [[Sprint 18 - Spec v3.1 Lanzamiento Cusco (17-25 oct)]].
