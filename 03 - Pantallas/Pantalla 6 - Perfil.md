# Pantalla 6 — Perfil

## Objetivo
**Confianza y gamificación visible.**

## Estructura

1. **Header del perfil**
   - Avatar circular grande con gradiente (80 px).
   - Nombre del usuario.
   - Handle (`@username`).
   - Ubicación · _"Streamer desde [año]"_.

2. **Stats card (3 columnas)**
   - Rating ⭐
   - Streams totales
   - Seguidores

3. **Ganancias card** (verde, **solo visible para el dueño**)
   - _"💰 Ganancias este mes"_.
   - Monto grande: _"$234.50"_.
   - Desglose: _"$189.00 propinas · $45.50 acceso pagado"_.

4. **Pasaporte del Explorador card**
   - Título: _"🌍 Pasaporte del Explorador"_.
   - Progreso: _"23 de 195 países explorados — Nivel: Viajero"_.
   - Barra de progreso con gradiente azul → rojo.
   - Lista de países visitados con sus niveles, ejemplo:
     - 🇵🇪 Perú — **Embajador** (10 ciudades)
     - 🇯🇵 Japón — **Conocedor** (3 ciudades)
     - 🇮🇹 Italia — **Turista** (1 ciudad)

5. **Badges (4 columnas)**
   - Verificado
   - Top Streamer
   - Guía Local
   - 7 días streak

## Por qué importa

El perfil es el escaparate del streamer. Su [[Pasaporte del Explorador]] y sus stats son lo que genera **confianza** en quien va a ver, pagar o dar propina.

---

## Contador de transmisiones

El número de **Streams** del perfil cuenta solo las transmisiones que duraron **10 minutos o más** (`ended_at - started_at >= 10 min`). Las pruebas o cortes de menos de 10 min NO suman; una transmisión en vivo tampoco cuenta hasta que termina. Implementado en `users.streamStats` (Sprint 15).

---

### Relacionado
- [[Pasaporte del Explorador]]
- [[Sistema de Propinas]]
- [[Pantalla 7 - Configuración]]
