# Diagramas C4 — FTGO

| Archivo | Nivel | Descripción |
|---------|-------|-------------|
| [c4_context.mmd](c4_context.mmd) | 1 — Contexto | FTGO como caja negra con actores y sistemas externos |
| [c4_container.mmd](c4_container.mmd) | 2 — Contenedores | Strangler, microservicios, BD por servicio, Kafka |

**Fuentes:** [PRD.md](../PRD.md) (v0.2), [FSD.md](../FSD.md) (v0.2), [ADR-0001](../adr/0001-estilo-arquitectonico.md), [ADR-0002](../adr/0002-estrategia-datos.md).

**UC críticos modelados:** UC-01, UC-02, UC-03, UC-04, UC-05 (los 5 casos de uso formalizados en el LFSD).

## Trazabilidad UC ↔ Contenedor

| UC del FSD | Contenedor C4 | Justificación |
|------------|---------------|---------------|
| UC-01 | `order_svc` | Confirmación de pedido y número único; NFR-01 p95 en checkout [PRD §3.3] |
| UC-01, UC-02, UC-03, UC-04, UC-05 | `api_gw` | Enrutamiento inteligente de peticiones HTTPS del consumidor hacia los servicios correspondientes [ADR-0001] |
| UC-01 | `order_db` | Consistencia fuerte del agregado Pedido [PRD NFR-06] |
| UC-01 | `broker` | Publica `OrderCreated` sin bloquear respuesta síncrona [ADR-0002 híbrido] |
| UC-02 | `kitchen_svc` | Aceptación o rechazo de tickets de preparación en cocina [FSD UC-02; PRD §3.4] |
| UC-02 | `kitchen_db` | Persistencia y estado de tickets de cocina |
| UC-03 | `delivery_svc` | Asignación de courier para entrega y cálculo de ruta optimizada [FSD UC-03; PRD §3.5] |
| UC-04 | `billing_svc` | Cobro Stripe y cola de reintentos si pasarela caída [PRD NFR-04; FSD UC-04] |
| UC-04 | `billing_db` | Estado de transacciones e idempotencia de pagos |
| UC-04 | `broker` | Consume eventos de pedido para cobro asíncrono [ADR-0002] |
| UC-05 | `delivery_svc` | Tracking en tiempo real y proyección de estado [PRD NFR-01 NFR-02; FSD UC-05] |
| UC-05 | `delivery_db` | Persistencia de asignaciones y última posición conocida |
| — | `legacy` | Capacidades aún no extraídas que permanecen en el monolito [ADR-0001; PRD NFR-08] |
| — | `notif_svc` | Notificaciones push, SMS y email a consumidores y restaurantes [PRD §3.7; ADR-0002] |

## Verificación (skill c4_model)

- [x] Nivel 1: solo `C4Context`; ≥ 1 Person, ≥ 2 System_Ext, 1 System (FTGO)
- [x] Nivel 2: solo `C4Container`; ≥ 5 contenedores (12 elementos internos)
- [x] Todas las `Rel()` del nivel 2 incluyen protocolo/tecnología en el 4.º parámetro (ej. REST/HTTPS, JDBC, Kafka)
- [x] UC-01 al UC-05 tienen contenedor dedicado y justificación documentada
- [x] Sin `C4Component` (nivel 3 no solicitado)
