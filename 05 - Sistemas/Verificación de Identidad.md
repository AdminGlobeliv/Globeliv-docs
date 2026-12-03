# Verificación de Identidad (Didit)

Toda cuenta verifica su identidad **al registrarse**: foto del documento, prueba de vida y comparación de rostro. El proveedor es **Didit** (business.didit.me). Decidido el 16 sep 2026.

## Cómo funciona

1. La persona se registra y acepta los Términos.
2. Aparece el aviso "Verifica tu identidad" (no se puede cerrar).
3. Pulsa el botón → la API abre una sesión en Didit → la persona sale al flujo de Didit.
4. Al terminar vuelve a `/verificacion`, que espera el resultado hasta 1 minuto.
5. Didit avisa a la API por webhook (`/webhooks/didit`, firma HMAC). Si el aviso no llega, la API consulta el resultado directamente.

Mientras no esté verificada, la cuenta **no puede**: transmitir en vivo, dar propinas, crear misiones ni pedir retiros. Sí puede mirar transmisiones. Los admins no necesitan verificarse.

## Estados

| Estado | Qué significa |
|---|---|
| unverified | Nunca empezó, o abandonó / venció la sesión (puede reintentar) |
| pending | Empezó el flujo, falta el resultado |
| in_review | Didit lo mandó a revisión manual |
| approved | Verificada |
| declined | Rechazada (puede reintentar; máximo 5 intentos por hora y 10 por día) |

Si el documento dice que la persona es **menor de 18**, la aprobación se guarda como rechazo.

## Qué datos guardamos

Solo el **estado** y el id de la sesión de Didit. El documento, la selfie y los datos leídos se quedan en Didit. Aun así, la Política de Privacidad debe mencionar a Didit como encargado del tratamiento de datos biométricos.

## Configuración

| Variable | Para qué |
|---|---|
| `IDENTITY_VERIFICATION_REQUIRED` | Enciende la obligación (apagado por defecto) |
| `DIDIT_USE_MOCK` | En `true` no llama a Didit: verificar aprueba al instante |
| `DIDIT_API_KEY` | Clave de la aplicación de Didit |
| `DIDIT_WORKFLOW_ID` | Flujo de Didit a usar ("Free KYC") |
| `DIDIT_WEBHOOK_SECRET` | Secreto del webhook registrado en Didit |
| `DIDIT_SANDBOX_SCENARIO` | Solo modo prueba: fuerza el resultado (`approve`, `decline_document_expired`, `review_face_match_borderline`…) |

**Modo prueba vs producción:** en Didit son aplicaciones distintas con claves distintas. La clave de una aplicación sandbox simula todo, no cobra y no consulta proveedores reales. En el flujo de prueba se usan los documentos de ejemplo que ofrece Didit; no subir documentos reales.

## Estado — 16 sep 2026

| Pieza | Estado |
|---|---|
| Aplicación sandbox en Didit, flujo "Free KYC" y webhook hacia `api-dev.globeliv.com` | listo |
| Variables en Railway (entorno develop) con la obligación encendida y escenario `approve` | listo |
| Código API (commit b6ff6ce) y web (commit d3b1452) en la rama develop | listo |
| Subir develop a GitHub para que se despliegue | falta |
| Probar de punta a punta en develop | falta |
| Aplicación live en Didit y variables de producción | falta |
| Mencionar a Didit en la Política de Privacidad | trámite |

Relacionado: [[Sistema de Propinas]] · [[Wallet y Retiros]] · [[Seguridad y Auth]]
