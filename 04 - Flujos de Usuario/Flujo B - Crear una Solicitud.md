# Flujo B — Crear y completar una solicitud

> [!warning] Fuera del lanzamiento desde el 28 oct 2026
> Las Misiones están apagadas (spec v3.2). Ver [[Estado del Proyecto — 3 dic 2026]].

Este es **el flujo más importante** del producto. Materializa [[El Diferenciador]].

## Pasos

1. El viewer toca **"Misiones"** → _"+ Pedir ver un lugar"_.
2. **Selecciona ubicación** (autocompletado con Google Places).
3. Escribe **descripción opcional**.
4. Define **recompensa**: $0 (solo propinas) / $3 / $5 / $10 / personalizado.
5. Si la recompensa es > $0, **paga inmediatamente** (el dinero queda retenido en escrow).
6. El sistema **busca streamers en un radio de 5 km** de esa ubicación.
7. Los streamers cercanos reciben **notificación push**.
8. El **primero en aceptar** gana la misión.
9. El streamer **inicia transmisión vinculada** a la solicitud.
10. Después de **5 minutos transmitiendo**, la misión se marca como _"completada"_.
11. El **dinero se libera al streamer** (menos comisión de la plataforma).
12. Si **nadie acepta en 24 horas**, el dinero se devuelve al viewer.

## Reglas importantes

- **Solo un streamer gana la misión** (primero en aceptar).
- **El pago es real**, no una promesa — entra a escrow inmediatamente.
- **El minuto 5 es el corte**: antes de ese minuto la misión no cuenta como completada.

---

### Relacionado
- [[Sistema de Misiones]]
- [[Pantalla 5 - Misiones]]
- [[El Diferenciador]]
- [[Notificaciones Push]]
