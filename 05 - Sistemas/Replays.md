# Replays

> ⚠️ **Decisión del 16 de septiembre de 2026: GlobeLiv NO graba transmisiones. De ningún tipo.** Ni automáticamente, ni a elección del streamer, ni ante reportes. Motivos: costo variable de Agora Cloud Recording + R2, y custodia de datos personales de terceros (caras, voces y ubicaciones de quien pasa por la calle). La idea original de abajo queda como historia; la implementación del replay opcional (Sprint 6 y 16) debe retirarse del producto. La moderación sigue funcionando como está ([[Moderación Automática]]): reportes, cortes automáticos y NSFW.js sobre miniaturas, sin grabación.

## Idea original (descartada)

~~**Todo stream se graba automáticamente** y queda disponible como replay después de que termina.~~

## Por qué

- **El contenido en vivo es escaso** — los replays multiplican el valor de cada stream.
- Permiten armar **highlights** del día: _"Lo mejor de hoy"_.
- Sirven como **fallback** cuando no hay suficiente contenido en vivo (ver [[Webcams de Respaldo]] y prioridades del feed).
- Son el **contenido principal** que ve el usuario en su primer onboarding si no hay nada en vivo.

## Retención

~~Los replays se guardan por **7 días por defecto** (configurable).~~ Sin replays no hay retención de replays. Los plazos de conservación que sí hay que definir (chat, notificaciones, tokens) los fija el abogado.

## Contenido programado

Existe un concepto adicional de **eventos programados**: amaneceres, festivales, mercados nocturnos. Se programan con antelación, se asignan a un streamer, y se anuncian al feed con su hora local.

Importante: **siempre mostrar al usuario tanto la hora local del evento como su hora local propia** — _"Mañana a las 9:30 PM hora tuya (5:30 AM hora local en Santorini)"_.

---

### Relacionado
- [[Pantalla 1 - Onboarding]]
- [[Webcams de Respaldo]]
- [[Streaming en Vivo]]
