---
sprint: 22
nombre: "Marco Legal 2.0, expediente de la ANPD y pase a producción"
fecha_inicio: 2026-11-20
fecha_fin: 2026-11-29
estado: En producción ✅ (main b9c9c2a) · registro cerrado · compras apagadas
commit_final: 1845eb8
---

# Sprint 22 — Marco Legal, ANPD y pase a producción 🚀

> GlobeLiv llega a producción el 24 nov, alineado con el Marco Legal del abogado de EE. UU. y con las respuestas para el expediente de la ANPD. Producción queda cerrada al público hasta que los abogados terminen.

**Commits del rango:** 17 (`75dc9d4` → `1845eb8`).

---

## 🎯 Qué se logró

1. **Geoapify con IP fija** en develop (20 nov; Railway Pro).
2. **Plan del pase al día** y limpieza automática de datos viejos arreglada: no borraba nada desde el 11 sep (`205f725`).
3. **Marco Legal v2.0 y contrato de streamers** (23 nov, `1975958`):
    - Cuatro documentos publicados: `/terminos`, `/privacidad`, `/normas-de-comunidad` y `/politica-de-articulos`.
    - Se quitaron 19 párrafos que eran notas del abogado al cliente, con el visto bueno de Yan.
    - Consentimiento biométrico antes de Didit, inmodificable (texto provisional 0.1).
    - Plazos: IP de los intentos de pago 180 días, sesiones 90 días.
    - Alertas al correo admin@globeliv.com.
4. **Error revertido** (`8139245`): vuelven los dos tramos del Anexo A (S/340 y S/200) y la Primera compra de US$1.
5. **Coordenada del Momento** hasta que se elimina la cuenta, y liquidación completa según el Anexo A (`27b094a`); incidencias de la cláusula 13 y borrado del nombre y el mensaje del comprador al eliminar su cuenta (`010ac2b`).
6. **24 nov: pase a producción** (main `aeda64b`, 62 migraciones), con vigencia legal desde ese día (`f7eeaeb`). Esa tarde se **cerró el registro** (`1109311`).
7. **Correos y privacidad** (25 nov): baja en un clic en el aviso de «Tu ciudad» (`cf0c1e8`), sin píxel de apertura (`0d5a044`), coordenada del comprador fuera de la base (`159e385`), copia y resumen diario de los correos que no salen (`4b9d723`).
8. **DPA de los proveedores** pedidos por Muñoz (26 nov).
9. **Fuera de buscadores** hasta el lanzamiento (`1b8caf9`).
10. **Límites por IP en Perú:** límites por cuenta y topes por IP más altos (`645bda2`); la IP real del cliente detrás de Railway (`4414eb3`); señales de IP viejas borradas (`1845eb8`).

Pases a producción del sprint: `aeda64b` (24 nov), `f7f659a` (24 nov), `2508d53` y `9d379fd` (28 nov), `9f6a643` (28 nov) y `b9c9c2a` (29 nov). El primer resumen diario de producción salió el 29 nov.

---

## 🧭 Decisiones

- **El Marco Legal y el contrato están congelados:** si algo parece mal se avisa a Yan, no se cambia.
- Las claves de Stripe de producción no se ponen hasta cerrar la decisión regulatoria en EE. UU.

## ➡️ Siguiente

[[Sprint 23 - Checkout del abogado y orden de la casa (30 nov - 3 dic)]]
