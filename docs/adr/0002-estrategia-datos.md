# ADR-0002: Estrategia de comunicación y datos entre microservicios

| Campo | Valor |
|-------|-------|
| Estado | Propuesta |
| Fecha | 2026-05-24 |
| Autor | Lizbeth Tatiana Granados |
| Decisión solicitada | Comunicación/datos entre microservicios (REST síncrono vs mensajería asíncrona) |
| Prompt | `prompts_mejorados/adr_mejorado.md` (PR-ADR-FTGO-001) |
| Relacionado | [ADR-0001](0001-estilo-arquitectonico.md) (Strangler Fig) |

## 1. Contexto

Tras [ADR-0001](0001-estilo-arquitectonico.md), FTGO migrará por **Strangler Fig** hacia microservicios alineados a las siete capacidades del PRD (Order Taking, Billing, Delivery, Notifications, etc.). Cada extracción introduce **fronteras de red y de datos**: los UCs del FSD cruzan servicios — UC-01 crea el pedido, UC-04 cobra, UC-02 actualiza cocina, UC-03/UC-05 asignan y rastrean entrega — por lo que debe definirse **cómo** se comunican y sincronizan los estados.

Fuerzas en tensión: [PRD NFR-01] exige **< 200 ms p95** en acciones del consumidor (checkout, consulta de tracking); [PRD NFR-04] exige **tomar pedidos** aunque Stripe falle (colas/retry); [PRD NFR-06] exige **consistencia fuerte dentro del agregado Pedido** y **consistencia eventual** entre servicios para reporting; [PRD NFR-07] exige **correlation ID** y tracing en llamadas distribuidas. Durante la migración coexisten monolito y servicios nuevos [PRD NFR-08], lo que impone un estilo de integración que funcione en **modo dual** (REST al strangler/monolito + eventos hacia suscriptores).

La decisión no es “¿base de datos única o por servicio?” (ya implícita en microservicios y NFR-06), sino **el mecanismo de integración**: invocación síncrona vs publicación/consumo de eventos para coordinar estado y consistencia.

## 2. Alternativas consideradas

| Alternativa | Pros | Contras | Impacto en NFRs |
|-------------|------|---------|-----------------|
| **A. REST síncrono exclusivo** | (+) Modelo simple para el equipo Java/Spring; fácil depuración request-response; latencia predecible en cadena corta | (-) Acoplamiento temporal fuerte; cascadas de fallo sin colas; picos 5× propagan presión; sagas largas erosionan p95 | NFR-01 riesgo en UC-01/UC-05; NFR-04 ✗ sin colas nativas; NFR-06 difícil entre servicios |
| **B. Mensajería asíncrona exclusiva (p. ej. Kafka)** | (+) Desacopla picos [NFR-03]; buffers para Stripe caído [NFR-04]; eventos de dominio alineados a consistencia eventual [NFR-06] | (-) UX síncrona requiere compensaciones (polling/WebSocket); complejidad operativa del broker; consistencia fuerte del pedido exige orquestación saga explícita | NFR-04 ✓, NFR-05 ✓; NFR-01 riesgo alto en confirmación inmediata; NFR-07 más complejo |
| **C. Híbrido: REST síncrono + eventos asíncronos** | (+) REST en camino crítico del consumidor; eventos para notificaciones, billing diferido, integración monolito↔servicio; sagas donde haga falta | (-) Dos modelos mentales y contratos (API + esquemas de eventos); riesgo de duplicar lógica si no se gobierna | NFR-01 ✓, NFR-04 ✓, NFR-06 ✓ con diseño; NFR-07 ✓ con headers en ambos |

**Detalle de opciones:**

- **Opción A — REST síncrono exclusivo:** Cada capacidad expone API HTTP (Spring WebClient/Feign). UC-01 invoca en cadena a catálogo, validación y persistencia; UC-04 llama a Billing de forma síncrona; UC-05 consulta Delivery por GET. **Rechazada** porque NFR-04 obliga encolar cobros si Stripe no responde y las cadenas largas en horario pico violan el espíritu de [NFR-01] y aislamiento de [NFR-04]; Richardson desaconseja depender solo de RPC para procesos de negocio de larga duración (*Microservices Patterns*, patrones de mensajería y sagas).

- **Opción B — Mensajería asíncrona exclusiva (Kafka):** Todos los cambios de estado se publican como eventos (`OrderCreated`, `PaymentCompleted`, …); consumidores actualizan proyecciones. El consumidor recibe ACK vía evento procesado o lectura de proyección. **Rechazada** para el camino crítico UC-01: confirmar pedido con número único en la misma interacción del usuario [FSD UC-01] es más natural con respuesta síncrona o comando síncrono + ID, sin forzar eventualidad visible en el checkout; además el costo operativo de Kafka desde el día 1 de la PoC es alto para el alcance del laboratorio [PRD §5.1].

- **Opción C — Híbrido REST + eventos:** **Comandos/consultas síncronos (REST)** en el límite del agregado Pedido y en interacciones usuario-sistema (UC-01 confirmación, UC-05 lectura de estado con caché); **eventos asíncronos** (cola/broker — Kafka o alternativa más ligera en PoC: RabbitMQ/SQS) para: (1) integración monolito ↔ microservicio en Strangler, (2) notificaciones [PRD §3.7], (3) cobro diferido y reintentos [NFR-04, FSD UC-04 flujo 2a], (4) propagación de estado a Delivery/Kitchen sin bloquear Order Taking. Coordinación inter-servicios con **Saga (orquestación o coreografía)** cuando la transacción cruza límites [PRD NFR-06]. **Opción seleccionada.**

## 3. Decisión

**Elegimos la alternativa C: estrategia híbrida — REST síncrono en el camino crítico del consumidor y mensajería asíncrona basada en eventos para integración, resiliencia y consistencia eventual entre capacidades.**

En *Microservices Patterns* (Richardson), los servicios deben combinar **APIs síncronas** para consultas y comandos inmediatos con **mensajería asíncrona** para actualizar otros contextos y soportar **transactional messaging** / **sagas** cuando la consistencia ACID no cruza un solo servicio [PRD NFR-06]. FTGO en Strangler enruta tráfico síncrono al monolito o al servicio extraído vía gateway [ADR-0001], mientras publica **domain events** (`OrderCreated`, `TicketAccepted`, `DeliveryAssigned`, `PaymentFailed`) para que Billing, Notifications y Delivery reaccionen sin acoplar latencia de UC-01.

Implementación objetivo (Java/Spring Boot [Brief §A.4]): APIs REST documentadas (OpenAPI) + publicación a broker; consumidores idempotentes; **outbox pattern** para atomicidad BD + evento; correlation ID propagado en HTTP headers y metadatos de mensaje [PRD NFR-07]. PoC puede empezar con cola más simple; Kafka como estándar objetivo si el volumen y el equipo operativo lo justifican en fases posteriores al laboratorio.

## 4. Consecuencias

### 4.1 Positivas

- (+) **Cumple latencia en checkout:** UC-01/UC-05 pueden responder en interacción síncrona acotada hacia Order Taking / proyección de lectura [PRD NFR-01].
- (+) **Resiliencia de pagos:** UC-04 encola cobros cuando Stripe falla sin bloquear toma de pedidos [PRD NFR-04; FSD UC-04].
- (+) **Escalado desacoplado:** picos en Notifications o Billing consumen colas a su ritmo [PRD NFR-03, NFR-05].
- (+) **Consistencia alineada al dominio:** fuerte dentro del servicio Order; eventual entre servicios vía eventos y sagas [PRD NFR-06].
- (+) **Strangler-friendly:** el monolito puede publicar/suscribir eventos mientras se extraen capacidades [PRD NFR-08].
- (+) **Trazabilidad:** un mismo `correlationId` enlaza REST y mensajes en Jaeger/Zipkin [PRD NFR-07].

### 4.2 Negativas / costos

- (-) **Complejidad de diseño dual:** contratos REST *y* esquemas de eventos versionados; riesgo de deriva si no hay gobernanza de API/event catalog.
- (-) **Consistencia eventual visible:** entre publicación y consumo, UC-02/UC-05 pueden ver estados rezagados — requiere UX tolerante (p. ej. “actualizando”) y pruebas de idempotencia.
- (-) **Sagas y compensaciones:** rechazo de restaurante o pago fallido tras `OrderCreated` exige flujos compensatorios explícitos — más código y pruebas que en monolito [FSD UC-02, UC-04].
- (-) **Costo operativo del broker:** cluster Kafka (o equivalente), monitoreo de lag, DLQ, replays — carga para DevOps no presente en el monolito.
- (-) **Depuración más difícil:** incidentes que cruzan HTTP + cola exigen observabilidad madura [NFR-07]; sin ella, MTTR aumenta.
- (-) **Riesgo de “doble escritura”:** sin outbox/transacciones de mensaje, inconsistencia entre BD y evento — deuda técnica grave si se implementa con prisa en la PoC.
- (-) **REST en exceso en fase híbrida:** tentación de encadenar llamadas síncronas entre microservicios recrea acoplamiento del monolito y degrada [NFR-01].

## 5. Impacto y validación

- **Impacto:**
  - **Servicios / capacidades:** Order Taking (REST + eventos salientes); Billing (consumidor de `OrderCreated`, productor de `PaymentCompleted`/`PaymentFailed`); Notifications (solo consumidor); Delivery/Kitchen (consumidores de estado de pedido); strangler/gateway enruta REST.
  - **UCs FSD:** UC-01 síncrono con `orderId` inmediato; UC-04 asíncrono con cola si Stripe caído; UC-02/UC-03/UC-05 alimentados por eventos; UC-05 lectura síncrona sobre proyección/cache.
  - **Datos:** base de datos **por servicio**; sin joins cross-service; reporting vía eventos o CDC [PRD NFR-06].
  - **Equipo:** guidelines “sync solo en borde; async entre contextos”; plantillas Spring Cloud Stream / Kafka en Java.

- **Validación:**
  - PoC: UC-01 crea pedido vía REST en servicio Order; publica `OrderCreated`; Billing en background confirma pago; Notification envía email — medir p95 del POST confirmar [NFR-01] y lag del consumidor [NFR-04].
  - Prueba de fallo: Stripe down → pedido creado + evento en cola + reintento exitoso sin pérdida de mensaje (idempotencia).
  - Trazas: un `correlationId` visible en gateway, servicio y consumer [NFR-07].

- **Follow-ups:**
  - **ADR-0003:** granularidad de microservicios (¿cuántos bounded contexts?).
  - Definir catálogo de **eventos de dominio** y política de versionado.
  - Elegir broker concreto para producción (Kafka vs alternativa) tras métricas de la PoC.
  - ADR o diseño de **saga** específica para UC-01 + UC-04 (pedido pagado / cancelado).
  - Diagramas C4 L2/L3 mostrando flujos sync vs async.
