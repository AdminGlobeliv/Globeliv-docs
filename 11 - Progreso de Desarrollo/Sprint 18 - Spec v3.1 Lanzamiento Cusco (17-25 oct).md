---
sprint: 18
nombre: "Spec v3.1 — Lanzamiento Cusco: GlobeLiv vende y paga tarifa mensual"
fecha_inicio: 2026-10-17
fecha_fin: 2026-10-25
estado: En develop ✅ · QA completo ✅ · producción sin tocar
commit_final: 6c7bd5d
---

# Sprint 18 — Spec v3.1 Lanzamiento Cusco 🏔

> El cambio de modelo. GlobeLiv deja de repartir propinas: vende en nombre propio y le paga a cada streamer una tarifa mensual fija con sus propios fondos. No mueve dinero entre personas.

**Commits del rango:** 2 grandes (`aef951d`, `6c7bd5d`).

---

## 🎯 Qué se logró

1. **Spec v3.1 implementada** (`aef951d`, 18 oct; migración `0049`):
    - GlobeLiv es *merchant of record*. Propinas y reparto 90/10 eliminados para siempre.
    - Fase 1 **sin cobros** (`PAYMENTS_ENABLED`); misiones sin pago.
    - **Pago mensual por tramos:** S/340 con 10 h o más y 12 días o más; S/200 con 7 h o más y 8 días o más; prorrateo F = E/D.
    - Métricas y paneles del admin para liquidar.
2. **QA completo** (`6c7bd5d`, 20 oct): consola limpia en la web y 6 bugs de la API.

---

## 🧭 Decisiones de cálculo (no estaban en la spec)

- El día de la transmisión es el día de Lima en que **empieza** la sesión.
- Dos streams se unen si el primero terminó por corte y el siguiente empieza dentro de 15 min.
- Las retenciones las pone el admin a mano.
- Pesos de puntos por defecto: todos 1.

## 🔒 Incidente de Railway (23 oct)

Railway avisó de actividad anómala en sus sistemas de variables. Se cerraron los accesos públicos (TCP proxy) a Postgres y Redis de los dos entornos y se rotaron las claves urgentes. Verificado cerrado el 30 oct.

## ➡️ Siguiente

[[Sprint 19 - Artículos digitales, Pide una ciudad y v3.3 (26 oct - 1 nov)]]
