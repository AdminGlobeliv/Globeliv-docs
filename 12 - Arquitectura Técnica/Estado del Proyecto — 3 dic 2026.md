---
sección: arquitectura
tema: estado-actual
actualizado: 2026-12-03
corte: develop @ 9da4425 · main @ b9c9c2a
---

# Estado del Proyecto — 3 dic 2026

> **Foto del proyecto hoy.** Reemplaza a [[Estado de la Arquitectura — 16 sep 2026]], que describe el modelo de propinas, ya superado. La cronología está en [[00 - Índice de Progreso]]. El resumen completo para el equipo vive en Claude Docs: «GlobeLiv: resumen del proyecto».

GlobeLiv está en producción desde el 24 nov 2026, pero cerrado al público: el registro es solo para el equipo, las compras están apagadas y el sitio no aparece en buscadores. El lanzamiento es **solo web** y arranca **solo en Cusco**.

---

## Modelo de negocio (desde la spec v3.1, 18 oct)

- GlobeLiv vende en nombre propio **Artículos digitales** a precio fijo y paga a cada streamer una **tarifa mensual fija**. No mueve dinero entre personas.
- Catálogo: Presencia US$4, Momento US$7, Presencia — Primera compra US$1. Recuerdo no se lanza.
- GlobeLiv absorbe la comisión de Stripe. No se vende a personas en EE. UU. (tres señales: facturación, tarjeta e IP).
- Pago al streamer por tramos: S/340 (10 h o más y 12 días o más) o S/200 (7 h o más y 8 días o más); lote en soles por Payoneer.
- Apagado: propinas, PPV, saldo entre streamers, Misiones, Agenda, Recuerdo y grabación.

## Entornos

| Entorno | Web | API | Rama | Estado |
|---|---|---|---|---|
| Develop | dev.globeliv.com | api-dev.globeliv.com | `develop` (`9da4425`) | Registro cerrado desde el 2 dic; compras encendidas con Stripe en vivo hasta que Yan ponga las claves de prueba |
| Producción | globeliv.com | api.globeliv.com | `main` (`b9c9c2a`) | Registro cerrado; compras apagadas; una cuenta admin (Yan) |

## Proveedores en uso

Railway (API, workers, Postgres y Redis), Vercel (web), Agora (video en vivo), Stripe (cobros), Didit (identidad, en Irlanda), ZeptoMail (correo, en EE. UU.), Geoapify (ciudades), Google (inicio de sesión, proyecto `globeliv-dev`) y Payoneer (pago a streamers). **Cloudflare no se usa** en ningún entorno: R2 está en el código, pero sin bucket.

## Qué falta para encender los cobros

1. Decisión regulatoria en EE. UU. (abogado).
2. Textos ratificados por el abogado, incluido el del vendedor.
3. Clave pública de Stripe y webhook de producción (Yan).
4. Los 10 contratos de Cusco firmados.

## Qué falta para abrir el registro

Que Muñoz apruebe los documentos 2.0 y presente la inscripción ante la ANPD. Solo faltan los DPA de Agora y de Zoho.

## Dónde está cada cosa

- Código: `globeliv/globeliv-app` en GitHub; copia local en `~/Developer/Globeliv`.
- Esta bóveda: `AdminGlobeliv/Globeliv-docs`.
