---
sprint: 14
nombre: Cumplimiento Legal (bloque técnico) y arranque de Pagos a Streamers
fecha_inicio: 2026-08-24
fecha_fin: 2026-08-31
estado: Bloque de cumplimiento ✅ desplegado a develop · Payoneer ⏸️ bloqueado por terceros
duración: 2 jornadas de trabajo
---

# Sprint 14 — Cumplimiento Legal y Pagos a Streamers ⚖️

> _"Los Términos decían 18+ y nadie preguntaba la edad. El motor de moderación baneaba solo y no había forma de apelar. El Libro de Reclamaciones no existía. Nada de eso se ve en una demo, y todo eso te cierra la plataforma."_

**Estado (2026-08-31):** el **bloque técnico de cumplimiento** está construido, verificado y **desplegado a develop**. La **conexión con Payoneer** está construida pero inactiva: espera credenciales que Payoneer no ha emitido y una respuesta legal sobre el flujo de fondos.

Commits: `f5aecad` (pagos, trabajo previo del equipo), `bf964ec` (cumplimiento), `c3a5129` (inventario), `d97f6fc` (Payoneer, **sin subir**).

---

## 🎯 Origen

No salió del ROADMAP sino de una **auditoría del documento "ANEXOS DE IMPLEMENTACIÓN Y CUMPLIMIENTO"** que trajo el fundador, con foco en su matriz de 9 filas. Resultado de la auditoría: **ninguna de las 9 filas se cumplía por completo**; 3 parciales, 5 en cero, y una con la materia prima pero sin el entregable.

| # | Materia (matriz) | Antes | Después |
|---|---|---|---|
| 1 | Privacidad Perú — mapear tratamientos | 🟡 schema sí, documento no | ✅ inventario de 18 tratamientos |
| 2 | Transferencias — proveedores y países | ❌ | ✅ mapa de 13 proveedores |
| 3 | Stripe — aprobación del modelo | 🟡 sin manejo de disputas | 🟡 disputas ✅ · aprobación sigue pendiente |
| 4 | DMCA — agente designado | ❌ | ❌ requiere abogado |
| 5 | Libro de Reclamaciones | ❌ cero ocurrencias en el repo | ✅ completo |
| 6 | Geolocalización — consentimiento | 🟡 | 🟡 sin cambios (pendiente) |
| 7 | Moderación — urgencias y apelaciones | 🟡 sin ninguna de las dos | ✅ ambas |
| 8 | UE — GDPR/DSA/P2B | ❌ | 🟡 export y borrado ✅ · resto pendiente |
| 9 | Nuevos países — bloqueo | ❌ | ❌ pendiente |

---

## 🧱 Decisiones de arquitectura

1. **La edad se valida en el contrato Zod compartido**, no en cada frontend. Así el gate de 18+ aplica venga de web, iOS, Android o de un `curl` a mano. Se compara por partes de calendario y no restando milisegundos: una fecha de nacimiento no es un instante, y dividir por la duración de un año mete errores de bisiesto justo en el borde que importa — el día del cumpleaños.

2. **Los cortes urgentes NO aplican sanción de cuenta.** Basta **un** reporte por `minor` o `illegal` para cortar la transmisión, así que un reporte falso podría banear a alguien sin revisión humana. La acción se marca `urgent` y **queda excluida del contador que lleva al baneo permanente**. Cortar es reversible en minutos; el ban no.

3. **El código correlativo del Libro de Reclamaciones lo genera una secuencia de Postgres**, no la aplicación. Dos personas enviando el formulario en el mismo milisegundo tendrían el mismo número con `count(*) + 1`.

4. **La consulta del reclamo exige código Y correo.** El código es correlativo y por tanto adivinable: `LR-2026-000124` va justo después de `LR-2026-000123`. Solo con el código se podría enumerar el libro entero y leer nombre, DNI y problema de cada reclamante.

5. **La supresión de cuenta NO es `DELETE FROM users`.** `transactions`, `tips` y `request_escrows` referencian al usuario con `ON DELETE CASCADE`: borrar la fila se llevaría el libro contable entero. Y `streams` cascadea a `tips` y `ratings`. Se resolvió por capas: borrar contenido y credenciales, vaciar lo que identifica en las filas que sostienen dinero, anonimizar `users`, conservar ledger y moderación.

6. **El estado de Stripe se guarda crudo, sin enum propio.** `payment_disputes.status` y `.reason` son texto: el vocabulario es de Stripe (`warning_needs_response`, `under_review`, `won`, `lost`…) y lo amplían sin avisar. Un enum ahí convertiría un valor nuevo en un webhook que revienta.

7. **El export de datos selecciona tablas enteras** (`select()` sin lista de columnas). En un export de datos personales el error caro es omitir: con una lista fija, una columna nueva quedaría fuera para siempre y nadie se enteraría. Se redactan explícitamente solo los secretos (hash de contraseña, tokens de dispositivo).

8. **El callback OAuth de Payoneer vive en la API, no en la web.** Lo que vuelve es un código canjeable por un token de la cuenta empresarial; si el redirect apuntara a `globeliv.com`, ese código pasaría por el navegador del titular.

---

## 🛠 Lo que se construyó

### Verificación de edad (18+)
- `birthDate` en `@globeliv/zod-schemas` con el gate de edad mínima dentro; columna `users.date_of_birth` (tipo `date`, no `timestamp`: es un dato civil, no un instante).
- Campo en el registro web, en la pantalla de consentimiento de Google y en las apps nativas.
- **Se cerró la puerta de atrás del alta nativa con Google:** el callback creaba la cuenta directamente sin pasar por ninguna pantalla. Ahora todas las altas nuevas van por `/signup/consent` y el nativo recupera su sesión por deep link `globeliv://`.

### Moderación — vía de urgencia
- `escalateOnReport` ya no es puramente numérico: lee `reports.reason`. `minor` e `illegal` cortan de inmediato en vez de esperar al umbral de 5 reportes.
- El conteo urgente mira **todo el stream**, no la ventana de 5 min: una sospecha de menor de edad no deja de serlo por haber pasado seis minutos.

### Apelaciones
- Tabla `appeals` con **índice único parcial**: una sola apelación abierta por usuario, para que un recién baneado no llene la cola con el mismo descargo.
- Resolución con **motivación obligatoria** (mínimo 10 caracteres) que se envía al usuario tal cual. Claim atómico para que dos admins no se pisen.
- Cola en `/admin?tab=appeals`, ordenada por antigüedad.

### Libro de Reclamaciones (Perú)
- Formulario público en `/libro-de-reclamaciones`, sin cuenta: quien tiene la cuenta suspendida es justamente quien más necesita reclamar.
- Tabla `complaints` con los campos que exige la norma, plazo de **15 días hábiles** persistido (no derivado al leer), y `addBusinessDays` que ignora feriados a propósito — el efecto es una fecha límite **anterior** a la legal, nunca posterior.
- Bandeja de admin ordenada por **vencimiento**, no por fecha de entrada.
- Enlace visible en el pie de la landing y de las páginas legales.

### Disputas de Stripe
- `charge.dispute.*` dejó de ignorarse. Antes el webhook solo atendía 3 eventos y **la primera noticia de un contracargo habría sido el balance en rojo**, con el plazo de pruebas ya vencido.
- Upsert idempotente por `stripe_dispute_id`, resolución de las partes desde el PaymentIntent, alerta con la fecha límite y aviso de patrón al acumular 2 disputas contra el mismo streamer.

### Derechos del titular
- **Exportación** completa en JSON desde Ajustes (acceso y portabilidad). Se genera en el navegador: el fichero nunca queda en un servidor.
- **Supresión real** sustituyendo el soft-delete anterior, que dejaba nombre, foto, chat, ubicaciones y tokens de push intactos.

### Correo transaccional
- `mailer.ts` con patrón mock/real (cliente HTTP directo, sin SDK). Lo usa el Libro de Reclamaciones: acuse con el código al presentar, y la respuesta del admin al resolver.

### Payoneer (conexión, no pagos)
- `/auth/payoneer/start` y `/auth/payoneer/callback` con `state` anti-CSRF; token en Redis con margen de 5 min antes del vencimiento.
- **Cero lógica de pagos**, a propósito. Ver deuda técnica.

---

## 🔬 Verificación

- **typecheck 11/11** workspaces · **eslint** del API limpio con `--max-warnings=0` · **`next build`** compiló y pasó su propio lint y tipos · **app iOS** compilando.
- Migración `0022` aplicada sobre Postgres 18. Correlativo probado: genera `LR-2026-000001`, `000002`.
- **Supresión de cuenta probada de punta a punta** contra base real, con escenario sembrado (valoración a otro streamer, chat, seguidos, transmisión con propina, misión, sanción): **22 de 22 comprobaciones en verde**, incluida la devolución del promedio al streamer (sin votos fantasma) y la supervivencia de propina, asiento contable y sanción.
- Verificado en `dev.globeliv.com`: la página renderiza, las tablas existen, los endpoints nuevos devuelven 401 sin sesión, cero errores en consola.

---

## 🚀 Deploy

- ✅ **Desplegado a develop** (24 ago): `f5aecad`, `bf964ec`. La auto-migración aplicó `0021` + `0022` al arrancar.
- ⏸️ **Sin subir:** `c3a5129` (inventario) y `d97f6fc` (Payoneer) — se decidió no disparar un build de 40 min por documentación y código inactivo.
- Variables de correo puestas en Railway (`develop`), en mock hasta verificar el dominio.
- **Arreglo de repositorio:** iCloud había duplicado una referencia de git como `refs/heads/main 2`. Git no admite espacios en nombres de rama y reventaba en cualquier `fetch`. Se comprobó que apuntaba a un commit ya incluido en `main`, se respaldó y se eliminó.

---

## 🧾 Deuda técnica / pendientes

**Bloqueado por terceros:**
- **Payoneer** no ha habilitado la Mass Payout API. No es autoservicio: no hay sección de desarrollador en el panel. Solicitud enviada por soporte. Falta además **confirmación escrita de que aceptan la vertical** (streaming en vivo con propinas); si dicen que no, hay que mirar Wise o Trolley.
- **Flujo de fondos** — ver [[flujo-de-fondos]] en `Globeliv/docs/cumplimiento/`. Sin Connect repartiendo en el origen, el importe completo entra a una cuenta de GlobeLiv. La documentación de Stripe es explícita: **Connect es la única modalidad donde su licencia de transmisor de dinero cubre a la plataforma**. La lógica de pagos queda congelada hasta que responda el abogado.
- **Correo real** — depende de que el titular del dominio añada 3 registros DNS en GoDaddy.

**Requiere abogado (del inventario de tratamientos):**
- Determinar e inscribir bancos de datos ante la ANPD · fijar plazos de conservación · validar bases de licitación · firmar contratos de encargo · designar Oficial de Datos, representante del art. 27 UE y agente DMCA · procedimiento de gestión de incidentes.

**Tareas de código abiertas:**
- **Precisión de coordenadas:** `numeric(9,6)` = ~10 cm en `streams` y `requests`. Excede la finalidad y contradice `Legal Mínimo.md`, que promete no mostrar la dirección exacta del streamer. **Es la más urgente.**
- Capa propia de consentimiento de geolocalización con revocación desde Ajustes.
- Banner de cookies. _Hoy no hay ninguna analítica ni SDK de rastreo instalado — verificado — lo que deja en muy buena posición para esto, y es una ventaja que se pierde el día que alguien añada Google Analytics sin pensarlo._
- Job de purga cuando existan los plazos de conservación.
- Bloqueo por países.
- `payoutProvider` sigue siendo `stripe | mercadopago`; con MP descartado y Payoneer dentro, queda desactualizado.
- `MODERATION_URGENT_AT` está en 1 (un reporte corta). Con 2 hay menos griefing pero más exposición.
- `LEGAL_VERSION` subió a `2026-08-24` pero **no existe flujo de re-consentimiento**: las cuentas antiguas conservan la versión anterior registrada.

---

## 🔗 Conexiones

- Viene de: [[Sprint 13 - Monetización Real, Estabilidad del Directo y Landing (31 jul - 19 ago)]]
- Producto / por qué: [[Legal Mínimo]], [[Flujo D - Reporte y Moderación]], [[Modelo Económico]]
- Documentos generados (viven junto al código, en `Globeliv/docs/cumplimiento/`):
  - `inventario-de-tratamientos.md` — filas 1 y 2 de la matriz
  - `flujo-de-fondos.md` — la consulta al abogado, lista para enviar
- Próximo: **precisión de coordenadas**, y retomar pagos cuando lleguen las dos respuestas que faltan.
