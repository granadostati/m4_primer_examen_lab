# ADR-0001: Estilo arquitectónico — migración incremental a microservicios (Strangler Fig)

| Campo | Valor |
|-------|-------|
| Estado | Propuesta |
| Fecha | 2026-05-24 |
| Autor | Lizbeth Tatiana Granados |
| Decisión solicitada | Estilo arquitectónico (monolito → microservicios vía Strangler Fig) |
| Prompt | `prompts_mejorados/adr_mejorado.md` (PR-ADR-FTGO-001) |

## 1. Contexto

FTGO opera como **monolito Java (WAR)** con síntomas de “infierno monolítico”: builds lentos, escalado uniforme de módulos con demandas distintas, fallos sin aislamiento y fricción del equipo [Brief §A.1; Richardson, Cap. 1]. El PRD y el FSD exigen sostener flujos críticos (UC-01 Order Taking con **99,9 %** de disponibilidad, UC-05 tracking, picos **5×** en almuerzo/cena) y evolucionar siete capacidades de negocio sin big-bang [PRD §3, NFR-02, NFR-03; FSD UC-01..05].

La decisión de **estilo arquitectónico** define *cómo* evoluciona el sistema en el tiempo: si se mantiene un único despliegue, se reemplaza de golpe o se migra de forma incremental. Restricciones no negociables: **Strangler Fig en 18–24 meses** [PRD NFR-08; Brief §A.4], escalado **independiente por componente** [PRD NFR-05], **Java/Spring Boot** en el núcleo [Brief §A.4], y trazabilidad distribuida [PRD NFR-07]. El objetivo del laboratorio es documentar la arquitectura objetivo y una PoC de extracción, no reimplementar FTGO completo [PRD §5.1].

## 2. Alternativas consideradas

| Alternativa | Pros | Contras | Impacto en NFRs |
|-------------|------|---------|-----------------|
| **A. Monolito tradicional (mantener y refactorizar in situ)** | (+) Menor complejidad operativa inicial; un solo artefacto y BD; equipo ya domina el stack | (-) No aísla fallos ni escala por capacidad; builds/deploys siguen siendo cuello de botella; no cumple dirección de migración | NFR-03 ✗, NFR-05 ✗, NFR-08 ✗ (no hay extracción) |
| **B. Reescritura big-bang a microservicios** | (+) Arquitectura “limpia” desde día uno; sin deuda de convivencia legacy/nuevo | (-) Alto riesgo de negocio; largo periodo sin entregas; doble mantenimiento implícito hasta el corte; viola ventana incremental | NFR-02 riesgo alto, NFR-08 ✗, costo y plazo inaceptables |
| **C. Migración incremental Strangler Fig hacia microservicios** | (+) Entregas continuas; enruta tráfico por capacidad; alinea con libro FTGO; escalado selectivo (Order Taking, Delivery) | (-) Complejidad transitoria (monolito + servicios + routing); consistencia distribuida; más observabilidad exigida | NFR-03 ✓, NFR-05 ✓, NFR-08 ✓; NFR-06/NFR-07 exigen diseño explícito |

**Detalle de opciones:**

- **Opción A — Monolito tradicional:** Se optimiza el WAR existente (módulos, caché, escalado vertical/horizontal del monolito completo). No introduce fronteras de servicio ni API gateway de strangler. Rechazada porque el PRD ya fija migración a microservicios y los picos de UC-01/UC-03/UC-05 requieren escalado desacoplado [PRD NFR-03, NFR-05].

- **Opción B — Big-bang a microservicios:** Nuevo landscape de servicios; apagado del monolito en una fecha. Rechazada por conflicto directo con [PRD NFR-08] y [Brief §A.4 Migración incremental]; el FSD asume convivencia de flujos durante la transición (p. ej. pedido en monolito con pago/tracking en servicios nuevos).

- **Opción C — Strangler Fig hacia microservicios:** Se mantiene el monolito en producción y se **extraen** capacidades alineadas al PRD (p. ej. Order Taking, Notifications, Billing) detrás de un **strangler application / API gateway** que enruta tráfico progresivamente (patrón *Strangler application* en Richardson, *Microservices Patterns*). Estado objetivo: conjunto de servicios Spring Boot con datos por servicio donde aplique; durante 18–24 meses coexisten ambos mundos. **Opción seleccionada.**

## 3. Decisión

**Elegimos la alternativa C: migración incremental mediante Strangler Fig hacia una arquitectura de microservicios.**

La dirección y el PRD ya prescriben esta transición [PRD §1, NFR-08; Brief §A.1, §A.6]. El patrón Strangler Fig (Cap. de patrones de aplicación en *Microservices Patterns*) reduce el riesgo frente al big-bang al permitir validar cada extracción con los UCs del FSD (empezar por UC-01/UC-04 acoplados a Order Taking y Billing, luego UC-02/UC-03/UC-05). Cumple escalado independiente en horarios pico [NFR-03, NFR-05] y permite colas/circuit breakers para Stripe/Maps [NFR-04] sin bloquear el monolito restante. El core en **Java/Spring Boot** reutiliza competencias del equipo [Brief §A.4 Tecnología].

## 4. Consecuencias

### 4.1 Positivas

- (+) **Entrega incremental:** valor y aprendizaje por capacidad extraída, alineado a 18–24 meses [PRD NFR-08].
- (+) **Escalado selectivo:** Order Taking, Delivery y Notifications pueden escalar en picos 5× sin duplicar todo el WAR [PRD NFR-03, NFR-05; FSD UC-01, UC-03, UC-05].
- (+) **Aislamiento de fallos** progresivo: indisponibilidad de un servicio satélite no derriba necesariamente todo el monolito (según límites del strangler).
- (+) **Alineación con FTGO de referencia** y con las siete capacidades del PRD como unidades de extracción candidatas [Brief §A.3].
- (+) **Trazabilidad y evolución de equipo:** equipos pueden ownership por servicio a medida que madura la migración [PRD NFR-07].

### 4.2 Negativas / costos

- (-) **Complejidad operativa dual:** durante años conviven monolito, servicios nuevos, enrutamiento strangler, CI/CD múltiple y posiblemente dos modelos de datos — costo de operaciones y formación del equipo.
- (-) **Consistencia distribuida:** UC-01..05 cruzan estados de pedido; fuera del agregado monolítico original hay riesgo de inconsistencia temporal [PRD NFR-06] — exige sagas/eventos y pruebas de regresión en cada corte del strangler.
- (-) **Latencia y red:** llamadas entre servicios y al gateway pueden erosionar [PRD NFR-01] si el diseño IPC no es disciplinado — requiere ADR de comunicación y métricas p95 desde la PoC.
- (-) **Observabilidad obligatoria:** [PRD NFR-07] pasa de deseable a requisito de producción (correlation ID, tracing, logging centralizado) con costo de plataforma.
- (-) **Deuda de “doble verdad”:** reglas de negocio duplicadas temporalmente en monolito y microservicio hasta completar cada extracción — riesgo de bugs de sincronización si no se acota el alcance por UC.
- (-) **No elimina el monolito de inmediato:** el WAR sigue siendo dependencia crítica hasta el último corte; el ahorro total de “infierno monolítico” se materializa tarde.

## 5. Impacto y validación

- **Impacto:**
  - **Producto / UCs:** UC-01..05; priorizar extracción de Order Taking (§3.3) y Billing (§3.6) por criticidad y NFR-02; Delivery/tracking (UC-03, UC-05) en fases posteriores.
  - **Arquitectura:** API gateway / strangler facade; definición de bounded contexts por capacidad PRD; datos por servicio donde el agregado Pedido lo permita [NFR-06].
  - **Equipo:** modelo de transición (monolito owners + service teams); DevOps para despliegues independientes [NFR-05].
  - **Integraciones:** Stripe, Maps, SendGrid/Twilio accedidas desde servicios extraídos con circuit breaker [NFR-04].

- **Validación:**
  - PoC: extraer **un** flujo strangler (p. ej. confirmación UC-01 o notificación post-pedido) con routing % pequeño de tráfico; medir p95 [NFR-01], errores y trazas [NFR-07].
  - Criterio de éxito PoC: pedido creado vía servicio nuevo con rollback al monolito; sin caída de disponibilidad del checkout [NFR-02].

- **Follow-ups:**
  - **ADR-0002:** estrategia de comunicación IPC (síncrona REST vs mensajería/async) impactando NFR-01 y NFR-04.
  - **ADR-0003 (o C4):** granularidad de descomposición (¿7 microservicios o menos?).
  - Diagramas C4 L1/L2 con monolito, strangler y servicios objetivo.