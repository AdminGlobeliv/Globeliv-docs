---
sprint: 23
nombre: "Pantalla de compra para el abogado de EE. UU. y orden de cuentas, entornos y documentación"
fecha_inicio: 2026-11-30
fecha_fin: 2026-12-03
estado: Checkout en develop ✅ (producción no) · develop cerrado al público ✅ · claves de prueba de Stripe pendientes de Yan
commit_final: 9da4425
---

# Sprint 23 — Checkout del abogado y orden de la casa 🧹

> Poco código y mucho orden: la pantalla de compra que pidió el abogado de EE. UU., un resumen de todo el proyecto y varias revisiones que cerraron huecos de control.

**Commits del rango:** 1 (`9da4425`).

---

## 🎯 Qué se logró

1. **Pantalla de compra para el abogado de EE. UU.** (`9da4425`, migración `0066`; solo develop):
    - Casillas obligatorias para aceptar los Términos de Servicio y la Política de Artículos, con la hora de cada una guardada e inmutable.
    - Total con «Costo de procesamiento: Incluido».
    - Aviso de que GlobeLiv es el vendedor y nada va al Streamer. **El texto es provisional** hasta que llegue la redacción del abogado.
2. **Resumen del proyecto en Claude Docs** (1 dic): producto, funcionalidades, modelo de negocio, legal, arquitectura, cuentas, historial y pendientes.
3. **Develop cerrado al público** (2 dic): era alcanzable por cualquiera, con compras reales. Se cerró el registro (solo admin@globeliv.com). Yan pone las claves de prueba de Stripe y borra el webhook en vivo de api-dev.
4. **Respuestas a Yan:**
    - La coordenada del Momento se guarda ya redondeada a 500 m.
    - El zoom del mapa está calculado sobre 500 m.
    - Hay una cuenta admin en producción (la de Yan).
    - Las 5 cuentas de develop son del equipo.
5. **Cloudflare sale del inventario de la ANPD:** no se usa en ningún entorno. Si se configura R2, se avisa antes a Yan.
6. **Google Cloud:** el inicio de sesión de los dos entornos usa el proyecto `globeliv-dev` (n.º 935689016115). Yan ya es propietario y el proyecto no tiene facturación.
7. **Regla nueva de Yan:** todo cambio que toque dinero, datos personales o el catálogo de Artículos se le avisa el mismo día en una línea.
8. **Copia local del código nueva** en `~/Developer/Globeliv`, fuera de iCloud.
9. **Esta bóveda subida a GitHub:** estaba atrasada desde junio. El repo ahora es `AdminGlobeliv/Globeliv-docs`.

---

## 🚧 Pendientes al cierre

- Yan: claves de prueba de Stripe en develop, decisión regulatoria en EE. UU., texto del vendedor, DPA de Agora y de Zoho, créditos de ZeptoMail antes del 18 dic.
- Abogados: inscripción ante la ANPD, revisión de los documentos 2.0, texto 1.0 del consentimiento biométrico.
- Daniela: pegar el texto del vendedor y pasar `9da4425` a producción con el próximo pase.

Foto completa del proyecto: [[Estado del Proyecto — 3 dic 2026]].
