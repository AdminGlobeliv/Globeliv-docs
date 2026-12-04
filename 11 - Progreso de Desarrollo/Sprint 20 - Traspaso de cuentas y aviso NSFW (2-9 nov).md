---
sprint: 20
nombre: "Traspaso de cuentas a GlobeLiv, plan del pase y aviso NSFW falso"
fecha_inicio: 2026-11-02
fecha_fin: 2026-11-09
estado: Cuentas a nombre de GlobeLiv ✅ · plan del pase listo ✅ · aviso NSFW corregido en develop ✅
commit_final: aaa2727
---

# Sprint 20 — Traspaso de cuentas y aviso NSFW 🔑

> Semana de orden: el código y la nube pasan a nombre de GlobeLiv, se prepara el pase a producción y se arregla un aviso falso que asustaba a los streamers.

**Commits del rango:** 8 (`26ed125` → `aaa2727`).

---

## 🎯 Qué se logró

1. **Repositorio en la organización `globeliv`** (2 nov): ahora es `globeliv/globeliv-app`. Yan es Owner; Daniela es Member con escritura.
2. **Railway y Vercel en los equipos Pro de Yan** (`7897d12`, `0d223db`, `cc7abbd`, `3d772b5`). Respaldos de Postgres de producción activados.
3. **Plan y script del pase a producción** (`26ed125`, `819699e`) y eventos del webhook de Stripe que usa la compra de artículos (`36d248a`).
4. **Re-consentimiento de Términos** para todas las cuentas al entrar.
5. **Inventario de tratamientos para la ANPD** (2 nov), entregado en PDF.
6. **Revisión de cuentas** (4–7 nov): Google (inicio de sesión), Telegram (de Yan), Didit (producción en la organización de Yan), Agora (cuenta de Yan, el mismo proyecto en los dos entornos), Firebase (no existe todavía) y Neon (solo desarrollo local).
7. **Aviso NSFW falso al mover la cámara** (`aaa2727`): un solo frame movido daba 90% de «porn». Ahora el aviso exige 2 frames y un filtro de nitidez. **El corte automático no cambia** (decisión del 5 nov: 3 frames ≥ 0,95).

---

## ➡️ Siguiente

[[Sprint 21 - Inicio de Cusco, mapa propio y cambios finales (10-19 nov)]]
