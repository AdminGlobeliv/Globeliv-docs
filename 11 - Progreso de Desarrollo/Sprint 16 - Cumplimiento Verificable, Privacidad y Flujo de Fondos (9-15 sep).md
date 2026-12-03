---
sprint: 16
nombre: "Cumplimiento verificable, privacidad de datos y la decisión abierta del flujo de fondos"
fecha_inicio: 2026-09-09
fecha_fin: 2026-09-15
estado: Controles legales y de privacidad desplegados a develop ✅ · Flujo de fondos para Perú en consulta legal ⏸️ · R2 configurado, sin prueba completa ⚠️
duración: 5 jornadas (9, 10, 11, 12 y 15 de septiembre)
commit_final: e485e43
---

# Sprint 16 — Cumplimiento Verificable, Privacidad y Flujo de Fondos 🔐

> _"Tener el código implementado no confirma que cada integración esté activa en producción."_ — la frase que gobernó la semana. El sprint dejó de agregar funciones y se dedicó a traducir la matriz del abogado en controles que se puedan **verificar**, y a poner por escrito la pregunta de la que depende el módulo de pagos.

**Estado (2026-09-15, `develop @ e485e43`, sin cambios locales):** todo lo que la matriz legal exigía del código está construido: consentimiento de ubicación revocable, cifrado de datos bancarios, aviso de grabación y purga física, derechos de autor con agente DMCA, bloqueos, re-consentimiento, señales AML y gate de retiros de riesgo. **Lo que no está cerrado no es código:** la respuesta del abogado sobre el flujo de fondos, la activación de servicios en producción y la prueba integral en develop.

Commits del rango (9 → 15 sep): `582db88` → `e485e43`, **38 en total**. Cuatro días de trabajo denso (9, 10, 11, 15) más el cambio de misiones del 12.

---

## 🎯 Qué se logró

1. **Propinas: ganancia neta y umbral de 3 minutos.** El streamer ve lo que cobra de verdad, no el bruto (`582db88`). El umbral bajó de 5 a 3 minutos el 11 sep (`43f523e`, `9c3742d`) — por eso [[Sprint 15 - Pagos MVP en vivo y la saga del formulario de Stripe (31 ago - 8 sep)]] todavía dice 5.
2. **Webcams del Home: solo Windy, dentro de GlobeLiv.** Tras un ida y vuelta con YouTube (`a74af6f` → revert `b79ad6d` → definitivo `d6e4f44`), quedaron **8 ciudades distintas** con player embebido en tarjetas y modal, autoplay y loop forzados (`9724455`, `d5b529a`, `a5e1b2c`, `828e4b4`).
3. **Datos bancarios del streamer: cifrados, auditados y borrables.** Cifrado en reposo del destino de retiro y del documento (`733716f`), auditoría de acceso y borrado al eliminar la cuenta (`0597273`). Migración `0029`.
4. **Retiros: exportación CSV en formato Payoneer** para que el admin pague en lote (`351c5cb`). Reemplaza el intento con Wise que se revirtió el 8 sep. **No equivale a tener la API de pagos.**
5. **Anti-fraude en la cola de retiros:** señales AML visibles al admin (`fac0825`) y, el 15 sep, **gate obligatorio** con justificación escrita para retiros de riesgo alto (`93168bf`).
6. **Ubicación con consentimiento informado y revocable.** El servidor descarta coordenadas sin consentimiento y aproxima las almacenadas a **~100 m** (`62bfded`, migración `0030`). Cierra la contradicción con [[Legal Mínimo]] que quedó abierta en S14. El último commit del sprint distingue *"Ubicación desactivada en GlobeLiv"* del bloqueo del navegador y permite reintentar (`e485e43`).
7. **Grabación opcional con aviso REC y purga física** de replays vencidos (`5ecf225`, migración `0031`). El 15 sep se configuró **Cloudflare R2 como storage S3-compatible** de Agora (`866bcc9`, vendor 11 + endpoint).
8. **Derechos de autor completos:** política, notificación y contranotificación, bandeja administrativa con decisión registrada (`e19c706`, `93168bf`, migración `0032`), **agente DMCA designado** publicado en `/legal/copyright` y buzón `dmca@` en copia de cada acuse (`8c86a8e`).
9. **Paquete de cumplimiento del 11 sep** (`1541a10`, migración `0033`): bloqueo entre usuarios, reportes de mensajes y perfiles, re-consentimiento al cambiar textos legales, purga por plazos (`RETENTION_*`), identificación fiscal opcional, cabeceras de seguridad web y bloqueo por país.
10. **Política de reembolsos, cola urgente y baneo efectivo** (`e19c706`); **feriados peruanos** en el cómputo de 15 días hábiles del Libro de Reclamaciones (`93168bf`).
11. **Misiones: reserva con captura manual** (`c52f1e3`, 12 sep, migración `0034`). La tarjeta se autoriza al crear la misión y se captura al completar **10 minutos acumulados**; si no se cumple en 24 h, se libera. Se registran intentos fallidos.
12. **iOS al día con lo legal:** cuenta y textos legales, reportar, aviso REC y opción de no grabar (`9453500`); consentimiento de geolocalización antes de Go Live (`f20e566`).
13. **Operación:** script para configurar cumplimiento en Railway producción (`b99def5`). Su existencia **no acredita** que los valores estén aplicados.

---

## ⚖️ La decisión abierta: flujo de fondos para Perú

El 15 sep se redactó y dejó lista la **consulta al abogado** (`5d58482`, `Globeliv/docs/cumplimiento/consulta-flujo-fondos-peru-2026-09-15.md`). El problema en una línea: Stripe Connect no admite cuentas en Perú, y sin Connect el dinero del streamer **pasa por la cuenta de GlobeLiv** antes de pagarse por Payoneer — lo que puede convertir a la empresa en transmisor de dinero en EE. UU.

Lo que se pidió resolver:
- si el flujo se sostiene bajo la figura de **agente del beneficiario** y qué cláusulas exige;
- qué **plazo de retención** es aceptable;
- implicaciones de cobrar en EE. UU. para pagar a residentes de Perú;
- si no se aprueba, evaluar un proveedor que **reparta en origen**.

Stripe Global Payouts y Mercado Pago quedaron como alternativas a evaluar, sin integración. **Ninguna conversación previa se interpreta como aprobación regulatoria.** Detalle: `Globeliv/docs/cumplimiento/flujo-de-fondos.md`.

Decisiones del fundador que se preservan: el streamer entrega sus datos **dentro de GlobeLiv** (no abre cuenta en Payoneer), se pidió **automatizar Payoneer** y no cambiar a Wise, el formulario se adapta al país, y el cobro en soles sigue pendiente de diseño (el circuito trabaja en USD).

---

## 📄 Documentación de cumplimiento producida

| Fecha | Archivo (`Globeliv/docs/cumplimiento/`) | Commit |
|---|---|---|
| 11 sep | `anexos-abogado-2026-09-11.md` / `.docx` — cruce de la matriz del abogado con el código | `9bbac83`, `c58a936` |
| 11 sep | `pendientes-para-el-abogado-2026-09-11.pdf` | `c58a936` |
| 15 sep | `pendientes-para-el-abogado-2026-09-15.pdf` — estado actualizado | `f63920b` |
| 15 sep | `consulta-flujo-fondos-peru-2026-09-15.md` — la pregunta lista para enviar | `5d58482` |
| — | `flujo-de-fondos.md`, `inventario-de-tratamientos.md` | vivos |

---

## 🗄 Migraciones del sprint

`0029_add_payout_details` · `0030_add_location_consent` · `0031_add_stream_record_replay` · `0032_add_copyright_notices` · `0033_add_blocks_and_report_targets` · `0034_manual_capture_and_mission_progress` · `0035_add_payout_admin_note`. Total acumulado: **36**. Ver [[Modelo de Datos]].

---

## 🚧 Pendientes al cierre del sprint

**Bloqueo principal:** cerrar la aceptación del modelo por el proveedor y el criterio del abogado. El panel de retiros, el CSV y la wallet no resuelven eso por sí mismos.

Fuera del código (matriz del abogado):
- definición societaria y entidad que cobra/paga; aprobación del modelo por Stripe;
- actualización de Privacidad; inscripción de bancos de datos; acuerdos con encargados y transferencias internacionales;
- responsables y procedimientos de incidentes; ~~confirmación del registro del agente DMCA~~ (inscrito en la U.S. Copyright Office, confirmado 16 sep);
- obligaciones fiscales y revisión de expansión por países;
- plazos de conservación (sin `RETENTION_*` el job de purga no borra), reglas de identificación documental, ruta de emergencia a autoridades.

Depende de configuración y verificación en producción:
- correo real (Resend) para acuses y respuestas; Telegram para alertas; credenciales de grabación y R2; países bloqueados; retiro mínimo.
- **prueba completa de grabación → reproducción → borrado contra R2 real.**
- **paridad develop ↔ producción** de web, API y workers.

Móvil: Android sigue sin cerrar la emisión en vivo; la revisión formal del 15 sep se concentró en web y API.

---

## 🔁 Orden práctico para retomar

1. Resolver el flujo de pagos para Perú (respuesta del abogado + confirmación del proveedor).
2. Prueba integral en develop: ubicación, grabación opcional, propina a los 3 min, misión con reserva/captura/liberación, saldo neto y retiro, reportes, bloqueos, apelaciones, Libro y derechos de autor.
3. Preparar producción: comparar rama y commit, migraciones y variables; confirmar correo, alertas, Windy, almacenamiento y modos reales/mock; pruebas de humo.
4. Cerrar documentos y operación.
5. Continuar móvil y producto: streaming Android, paridad de reglas, moneda por país, automatización de payouts.

---

### Relacionado
- [[Sprint 15 - Pagos MVP en vivo y la saga del formulario de Stripe (31 ago - 8 sep)]] — el sprint anterior
- [[Sprint 14 - Cumplimiento Legal y Pagos a Streamers (24-31 ago)]] — donde empezó la matriz del abogado
- [[Estado de la Arquitectura — 16 sep 2026]] — qué está activo y qué sigue en mock
- [[Presupuesto de Operación]] · [[Costos de Operación y Flujo de Dinero]]
- [[Legal Mínimo]] · [[Wallet y Retiros]] · [[Sistema de Misiones]] · [[Replays]] · [[Webcams de Respaldo]]
