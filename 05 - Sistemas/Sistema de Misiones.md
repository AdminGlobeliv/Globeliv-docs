# Sistema de Misiones

> [!warning] Fuera del lanzamiento desde el 28 oct 2026
> Las Misiones están apagadas (spec v3.2); el código y los datos se conservan. Ver [[Estado del Proyecto — 3 dic 2026]].

Es la **funcionalidad única de GlobeLiv**. Ver [[El Diferenciador]].

## Idea central

Un viewer **pide ver un lugar específico** del mundo. Streamers cercanos a ese lugar reciben la notificación. Quien acepte primero transmite y gana.

## Cómo crea una solicitud el viewer

- Elige una ubicación (autocompletado con mapas).
- Escribe descripción opcional (qué quiere ver, qué le interesa).
- Define recompensa opcional: $0, $3, $5, $10 o personalizado.
- Si pone recompensa, **paga al instante** y el dinero queda **retenido en escrow**.

## Cómo se distribuye al streamer

- El sistema busca streamers en un **radio de 5 km** alrededor de la ubicación pedida.
- Les envía notificación push.
- El **primero en aceptar** se queda con la misión.

## Cuándo se considera completada

- El streamer debe **transmitir al menos 5 minutos** desde el lugar pedido.
- Al cumplirse esto, el dinero retenido se **libera al streamer** (menos comisión).
- Comisión por defecto en misiones: **15%**.

## Si nadie acepta

- La misión **expira a las 24 horas**.
- El dinero retenido se **devuelve al viewer** automáticamente.

## Por qué este sistema es viral

- El viewer recibe contenido **hecho a medida**.
- El streamer descubre **demanda real** en su zona.
- Cada misión cumplida crea una historia compartible.

---

### Relacionado
- [[Pantalla 5 - Misiones]]
- [[Flujo B - Crear una Solicitud]]
- [[El Diferenciador]]
- [[Notificaciones Push]]
