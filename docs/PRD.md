# PRD — FTGO (Food To Go)

## Metadatos

| Campo | Valor |
|-------|-------|
| ID | PR-PRD-FTGO-001 |
| Artefacto | PRD |
| Versión | v0.2 |
| Fuente | [context_brief.md](context_brief.md) §A.1–A.6 |
| Prompt | `prompts_mejorados/prd_mejorado.md` |

---

## 1. Contexto y objetivos

FTGO (Food To Go) es un marketplace de delivery de comida que conecta consumidores con restaurantes y couriers. Tras varios años operando como monolito Java (WAR), el sistema presenta síntomas típicos del “infierno monolítico”: builds lentos, escalado conflictivo entre módulos, poca tolerancia a fallos, lock-in tecnológico y fricción creciente del equipo de desarrollo [Brief §A.1].

La dirección decidió migrar hacia microservicios para sostener el crecimiento. Este PRD define el **qué** del producto objetivo y sus restricciones de calidad, como entrada para un FSD (casos de uso y flujos) y para al menos dos ADRs (descomposición, integración, migración). La estrategia de transición es **Strangler Fig**: el monolito sigue en producción mientras se extraen capacidades de forma incremental durante **18–24 meses**, sin reemplazo big-bang [Brief §A.4 Migración incremental; Brief §A.6].

**Objetivo del laboratorio:** documentar la arquitectura objetivo y el alcance de una PoC de migración, no construir el sistema desde cero [Brief §A.1].

---

## 2. Stakeholders

- **Consumidor**: UX rápida, transparencia del estado del pedido y tracking en tiempo real [Brief §A.2].
- **Restaurante**: Gestión de tickets, control de carga de cocina y dashboard de pedidos [Brief §A.2].
- **Courier**: Asignaciones cercanas, rutas optimizadas y pago confiable [Brief §A.2].
- **Empleado FTGO (back office)**: Visibilidad operativa, reportes y resolución de incidentes [Brief §A.2].
- **Equipo de arquitectura**: Calidad arquitectónica, trazabilidad y mantenibilidad del rediseño [Brief §A.2].
- **Sistemas externos** (Stripe, Google Maps, SendGrid/Twilio): Integración estable y SLAs predecibles [Brief §A.2].

---

## 3. Capacidades de negocio

Las siete capacidades siguientes son candidatas a descomposición; **no implican** un microservicio por capacidad. La granularidad final se decide en ADRs y diagramas C4 [Brief §A.3].

### 3.1 Consumer Management

Registro, perfiles, direcciones y preferencias de los consumidores. Soporta la identidad y el contexto del cliente en toma de pedidos, notificaciones y cumplimiento de datos personales [Brief §A.3].

### 3.2 Restaurant Management

Restaurantes registrados, menús, horarios y disponibilidad. Habilita al restaurante a operar su catálogo y a exponer estado operativo al flujo de pedidos [Brief §A.3].

### 3.3 Order Taking

Toma de pedidos: validación, cálculo de total y confirmación. Es el flujo crítico de negocio con mayor exigencia de disponibilidad y consistencia fuerte dentro del agregado del pedido [Brief §A.3; Brief §A.4 Consistencia de datos].

### 3.4 Order Fulfillment / Kitchen

Tickets al restaurante y estado de preparación. Conecta la confirmación del pedido con la cocina y las actualizaciones hacia consumidor y courier [Brief §A.3; US-02 en Brief §A.5].

### 3.5 Delivery

Asignación de couriers, rutas y tracking en tiempo real. Depende de mapas externos con degradación aceptable; prioriza asignaciones cercanas y visibilidad de ruta [Brief §A.3; Brief §A.4 Tolerancia a fallos externos].

### 3.6 Billing & Accounting

Cobros, comisiones y payouts a restaurantes y couriers. Delega datos sensibles de pago a Stripe (PCI-DSS) y debe coordinarse con toma de pedidos y cumplimiento [Brief §A.3; Brief §A.4 Cumplimiento].

### 3.7 Notifications

Emails, SMS y push: confirmaciones, alertas y recibos. Cruza todos los actores (consumidor, restaurante, courier, back office) vía SendGrid/Twilio [Brief §A.3].

---

## 4. Requisitos no funcionales (NFRs)

### NFR-01: Latencia UX (consumidor)

- **Métrica:** tiempo de respuesta percibido **< 200 ms p95** en acciones del consumidor en la app.
- **Origen:** [Brief §A.4 Latencia UX]
- **Justificación:** experiencia móvil competitiva, especialmente en horarios pico.

### NFR-02: Disponibilidad del flujo de toma de pedidos

- **Métrica:** **99,9 %** mensual mínimo del flujo de toma de pedidos; tracking en tiempo real puede degradar a **99,5 %**.
- **Origen:** [Brief §A.4 Disponibilidad]
- **Justificación:** el checkout es el núcleo del negocio; el tracking puede tolerar degradación controlada.

### NFR-03: Carga en horarios pico

- **Métrica:** soportar tráfico pico de **5×** durante almuerzo (12:00–14:00) y cena (19:00–22:00) hora local.
- **Origen:** [Brief §A.4 Carga]
- **Justificación:** picos predecibles exigen escalado independiente por componente.

### NFR-04: Tolerancia a fallos de integraciones externas

- **Métrica:** el sistema debe poder **tomar pedidos** aunque la pasarela de pago esté caída (cola de retry); puede aceptar **degradación temporal de mapas**.
- **Origen:** [Brief §A.4 Tolerancia a fallos externos]
- **Justificación:** evitar pérdida de ingresos por indisponibilidad de Stripe o Google Maps.

### NFR-05: Escalabilidad horizontal

- **Métrica:** cada componente debe poder escalarse de forma **independiente** (ejes X e Y del Scale Cube).
- **Origen:** [Brief §A.4 Escalabilidad horizontal]
- **Justificación:** desacoplar picos de Order Taking, Delivery y Notifications sin escalar el monolito completo.

### NFR-06: Consistencia de datos

- **Métrica:** **consistencia eventual** entre servicios aceptada para reporting; **consistencia fuerte** requerida dentro del agregado de un pedido.
- **Origen:** [Brief §A.4 Consistencia de datos]
- **Justificación:** equilibrio entre rendimiento distribuido e integridad del estado del pedido.

### NFR-07: Trazabilidad end-to-end

- **Métrica:** cada acción del consumidor debe rastrearse con **correlation ID** y **distributed tracing**.
- **Origen:** [Brief §A.4 Trazabilidad]
- **Justificación:** soporte, auditoría y depuración en arquitectura distribuida post-Strangler.

### NFR-08: Migración incremental

- **Métrica:** el monolito **no** se reemplaza de golpe; migración **Strangler Fig** en ventana de **18–24 meses**.
- **Origen:** [Brief §A.4 Migración incremental]
- **Justificación:** reduce riesgo operativo y permite convivencia legacy/nuevo durante el laboratorio y la PoC.

### NFR-09: Cumplimiento

- **Métrica:** **PCI-DSS** para datos de pago (delegado a Stripe); **GDPR** y normativa local para datos de consumidores.
- **Origen:** [Brief §A.4 Cumplimiento]
- **Justificación:** requisito legal y de confianza en pagos y PII.

---

## 5. Alcance

### 5.1 Dentro del alcance (laboratorio / PoC)

- PRD ligero alineado al brief y al Cap. 2 de *Microservices Patterns* (7 capacidades, stakeholders y NFRs trazables) [Brief §A.6].
- Documentación de arquitectura objetivo para migración **Strangler Fig** (convivencia monolito + servicios nuevos) [Brief §A.4; Brief §A.6].
- User stories semilla como base del FSD: **US-01** (toma de pedido), **US-02** (tickets restaurante), **US-03** (asignación courier) [Brief §A.5].
- Integraciones de referencia: Stripe (pagos), Google Maps (rutas), SendGrid/Twilio (notificaciones) [Brief §A.2].
- Preferencia **Java/Spring Boot** en el core para reutilizar conocimiento del equipo [Brief §A.4 Tecnología].

### 5.2 Fuera del alcance (esta entrega)

- Implementación completa del marketplace ni despliegue productivo del repo oficial FTGO [Brief §A.1].
- Reemplazo total del monolito o migración big-bang [Brief §A.4 Migración incremental].
- PRD/FSD exhaustivos (p. ej. ≥ 15 user stories de plantilla corporativa): solo lo esencial para FSD y 2 ADRs [Brief §A.6].
- Decisiones finales de “un microservicio por capacidad”: se resuelven en ADRs y C4, no en este PRD [Brief §A.3].
- Funcionalidades no sustentadas por el brief ni por las US semilla (p. ej. marketing, loyalty).

### 5.3 Entregables downstream esperados

| Entregable | Entrada desde este PRD |
|------------|-------------------------|
| FSD | US-01..03 + ≥ 2 UCs derivados del brief/libro |
| ADR ×2 | Descomposición, integración, Strangler Fig |
| C4 L1/L2 | Actores, sistemas externos, capacidades |