# Diagramas C4 — FTGO

| Archivo | Nivel | Descripción |
|---------|-------|-------------|
| [c4_context.mmd](c4_context.mmd) | 1 — Contexto | FTGO como caja negra con actores y sistemas externos |
| [c4_container.mmd](c4_container.mmd) | 2 — Contenedores | Strangler, microservicios, BD por servicio, Kafka |

**Fuentes:** [PRD.md](../PRD.md), [FSD.md](../FSD.md), [ADR-0001](../adr/0001-estilo-arquitectonico.md), [ADR-0002](../adr/0002-estrategia-datos.md).

**UC críticos modelados:** UC-01, UC-04, UC-05 (más UC-02/UC-03 como flujos de soporte del dominio).

## Trazabilidad UC ↔ Contenedor

| UC del FSD | Contenedor C4 | Justificación |
|------------|---------------|---------------|
| UC-01 | `order_svc` | Confirmación de pedido y número único; NFR-01 p95 en checkout [PRD §3.3] |
| UC-01 | `api_gw` | Punto de entrada HTTPS del consumidor hacia Order Service [ADR-0001 Strangler] |
| UC-01 | `order_db` | Consistencia fuerte del agregado Pedido [PRD NFR-06] |
| UC-01 | `broker` | Publica `OrderCreated` sin bloquear respuesta síncrona [ADR-0002 híbrido] |
| UC-04 | `billing_svc` | Cobro Stripe y cola de reintentos si pasarela caída [PRD NFR-04; FSD UC-04] |
| UC-04 | `billing_db` | Estado de transacciones y idempotencia de pagos |
| UC-04 | `broker` | Consume eventos de pedido para cobro asíncrono [ADR-0002] |
| UC-05 | `delivery_svc` | Tracking en tiempo real y proyección de estado [PRD NFR-01 NFR-02; FSD UC-05] |
| UC-05 | `delivery_db` | Persistencia de asignaciones y última posición conocida |
| UC-05 | `api_gw` | GET de tracking del consumidor con latencia acotada |
| UC-02 | `kitchen_svc` | Tickets cocina (flujo complementario; no UC crítico solicitado) |
| UC-03 | `delivery_svc` | Asignación courier (mismo servicio que UC-05) |
| — | `legacy` | Capacidades aún no extraídas durante Strangler 18–24 meses [ADR-0001] |
| — | `notif_svc` | Notificaciones PRD §3.7 vía eventos [ADR-0002] |

## Verificación (skill c4_model)

- [x] Nivel 1: solo `C4Context`; ≥ 1 Person, ≥ 2 System_Ext, 1 System
- [x] Nivel 2: solo `C4Container`; ≥ 5 contenedores (10 elementos internos)
- [x] Todas las `Rel()` del nivel 2 incluyen protocolo/tecnología en el 4.º parámetro
- [x] UC-01, UC-04, UC-05 tienen contenedor dedicado documentado
- [x] Sin `C4Component` (nivel 3 no solicitado)
