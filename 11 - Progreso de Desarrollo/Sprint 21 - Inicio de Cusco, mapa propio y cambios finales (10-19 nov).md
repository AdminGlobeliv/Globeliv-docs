---
sprint: 21
nombre: "Inicio propio de Cusco, mapa sin terceros y cambios finales del 16 nov"
fecha_inicio: 2026-11-10
fecha_fin: 2026-11-19
estado: En develop ✅ · después de la spec del 16 nov se congela el producto hasta la ANPD
commit_final: d936f18
---

# Sprint 21 — Inicio de Cusco, mapa propio y cambios finales 🗺

> El inicio deja de mostrar webcams de terceros y pasa a ser de Cusco: un mapa propio con las transmisiones en vivo. Y llegan los últimos cambios antes de congelar el producto para el expediente de la ANPD.

**Commits del rango:** 31 (`8f33064` → `d936f18`).

---

## 🎯 Qué se logró

1. **Inicio propio, solo de Cusco** (11 nov, `5a10a47`): mapa con un cuadrito por transmisión en vivo, fila «Lo último desde Cusco» con videos que sube GlobeLiv (Cloudflare R2, todavía sin bucket), páginas Ciudades y Cómo funciona.
2. **Webcams de terceros fuera del todo** (12 nov, `c608e72`): API, contrato móvil, configuración y documentación.
3. **Correo con Zoho ZeptoMail** en lugar de Resend (`b42887b`). La cuenta quedó en EE. UU. (`46a34a2`).
4. **Mapa sin terceros:** MapLibre con un archivo propio de Protomaps (zona de Cusco, Valle Sagrado y Machu Picchu, 27 MB) servido por la misma web (`338b077`, `f753d65`). Mapbox fuera. Cuadritos rediseñados de 88 × 50 con el punto rojo que parpadea como el del logo (`cc28842`, `def1fa3`).
5. **Política de Privacidad unificada** e inventario al día (`0234c95`, `bb4d302`).
6. **Spec final del 16 nov** (`ed01518`): permiso para transmitir (contrato registrado y Didit aprobado, o cuenta de pruebas), `/terminos` y `/privacidad`, pie legal en todas las páginas, versión aceptada por documento con historial inmutable y «Tu ciudad».
7. **Ubicación pública a ~500 m** (`46a34a2`, migración `0059`): con 100 m se leían los negocios de la cuadra. Tope de zoom ≈ 13,7 en Cusco.
8. **Didit en Irlanda**, conservación de 1 mes y análisis de dispositivo e IP (`38caa66`); alerta cuando un correo no sale (`891774c`).

---

## 🧭 Decisiones

- **El cuadrito de cada transmisión queda fijo donde empezó.** Nunca se sigue al streamer en vivo, ni con retraso.
- Mapas con presupuesto cero: Protomaps propio; OpenFreeMap queda de reserva.
- Después de la spec del 16 nov **no se toca el producto** hasta que Muñoz presente la inscripción ante la ANPD.

## ➡️ Siguiente

[[Sprint 22 - Marco Legal, ANPD y pase a producción (20-29 nov)]]
