---
sprint: 19
nombre: "Artículos digitales con bloqueo de EE. UU., Pide una ciudad y checklist v3.3"
fecha_inicio: 2026-10-26
fecha_fin: 2026-11-01
estado: En develop ✅ · compras encendidas solo en develop (Stripe en vivo) · producción sin tocar
commit_final: 26aea56
---

# Sprint 19 — Artículos digitales, Pide una ciudad y v3.3 🛍

> Aparece el catálogo con el que GlobeLiv gana dinero: artículos de precio fijo que se entregan en el acto dentro de la transmisión. Y se recorta el lanzamiento a lo esencial: solo web, sin Misiones ni Agenda.

**Commits del rango:** 11 (`c6c8945` → `26aea56`).

---

## 🎯 Qué se logró

1. **Costo de grabación en Agora** (26 oct): análisis entregado en PDF. La grabación sigue apagada.
2. **Spec v3.2** (28–29 oct; `c6c8945`, `9f5e800`, `e4f44a6`, `1a7678e`):
    - Misiones apagadas (`MISSIONS_ENABLED=false`); el modelo de datos se conserva.
    - **Artículos digitales:** Presencia US$4, Momento US$7, Presencia — Primera compra US$1 (una vez por cuenta). Recuerdo no se lanza.
    - GlobeLiv absorbe la comisión de Stripe: el precio es el total.
    - **Bloqueo de EE. UU.** con tres señales: facturación, país de la tarjeta e IP firmada por la web. Cada intento queda en `payment_attempts`.
    - Tramos de pago configurables y día distinto de 20 minutos.
3. **Pide una ciudad** (`02954d7`, `9309072`): mide dónde quiere mirar o transmitir la gente. Encendida en develop, apagada en producción.
4. **Checklist v3.3 de Yan** (30 oct, `18d9c80`, `05353b0`): dos casillas de desistimiento UE, sin mínimo de 3 min por transmisión, marca de cuentas con más de un reembolso.
5. **Agenda fuera del lanzamiento** y apps nativas sin Misiones ni Agenda (`e39122f`).
6. **IP en los intentos de pago, borrado en Didit y protocolo de seguridad** (`fd141d7`).
7. **Alertas de Telegram sin nombres**, solo códigos (`26aea56`).

---

## 🧭 Decisiones

- **31 oct: se lanza solo la app web.** Las apps nativas quedan fuera.
- Resend descartado.
- Todas las cuentas de proveedores van a nombre de GlobeLiv; las crea Yan.
- Para Pide una ciudad se recomienda Geoapify.
- **Nadie cobra ni recibe pago hasta que estén firmados los 10 contratos de Cusco.**

## ➡️ Siguiente

[[Sprint 20 - Traspaso de cuentas y aviso NSFW (2-9 nov)]]
