# FSD — FTGO (Food To Go)

## Metadatos

| Campo | Valor |
|-------|-------|
| ID | PR-FSD-FTGO-001 |
| Artefacto | FSD (LFSD) |
| Versión | v0.2 |
| Fuentes | [PRD.md](PRD.md), [context_brief.md](context_brief.md) §A.5 |
| Prompt | `prompts_mejorados/fsd_mejorado.md` |

---

## 1. Introducción

Este documento es la **especificación funcional ligera (LFSD)** de FTGO. Detalla **exactamente 5 casos de uso** con flujos y criterios BDD (Given/When/Then), derivados del [PRD](PRD.md) y de las user stories semilla del brief (US-01, US-02, US-03). Cubre los flujos esenciales del laboratorio de migración Strangler Fig: toma de pedido, gestión de tickets en cocina, asignación de entrega, cobro y tracking en tiempo real. No sustituye un FSD exhaustivo; alimenta ADRs y diagramas C4 con comportamiento trazable al dominio oficial [Brief §A.6].

---

## 2. Tabla de casos de uso

| ID | Título | Actor primario | Capacidad PRD | Origen |
|----|--------|----------------|---------------|--------|
| UC-01 | Tomar pedido por el consumidor | Consumidor | Order Taking (§3.3) | US-01 [Brief §A.5] |
| UC-02 | Aceptar o rechazar ticket de pedido | Restaurante | Order Fulfillment / Kitchen (§3.4) | US-02 [Brief §A.5] |
| UC-03 | Asignar entrega al courier | Courier | Delivery (§3.5) | US-03 [Brief §A.5] |
| UC-04 | Procesar pago del pedido | Consumidor / Sistema FTGO | Billing & Accounting (§3.6) | PRD NFR-04, NFR-09; Brief §A.5 (ej. pago en checkout) |
| UC-05 | Consultar tracking en tiempo real del pedido | Consumidor | Delivery (§3.5) | PRD NFR-01, NFR-02; stakeholder Consumidor [Brief §A.2] |

---

## 3. Detalle de los 5 casos de uso

### UC-01: Tomar pedido por el consumidor

- **Actor primario:** Consumidor
- **Capacidad PRD:** Order Taking (§3.3)
- **Origen:** US-01 [Brief §A.5]
- **Precondiciones:**
  1. El consumidor está autenticado y tiene al menos una dirección de entrega registrada.
  2. El restaurante seleccionado está disponible (horario y estado operativo).
  3. El menú del restaurante está publicado y accesible.
- **Flujo principal:**
  1. El consumidor selecciona un restaurante y visualiza su menú.
  2. Agrega o quita ítems del carrito; el sistema recalcula subtotal, impuestos y total.
  3. El consumidor confirma dirección de entrega y método de pago.
  4. El sistema valida disponibilidad del restaurante y stock de los ítems del carrito.
  5. El sistema crea el pedido en estado pendiente de pago/confirmación y asigna un **número de pedido único**.
  6. El sistema envía confirmación al consumidor (push/email vía Notifications).
- **Flujos alternativos:**
  - **1a. Restaurante no disponible:** el sistema informa indisponibilidad y no permite confirmar; el consumidor elige otro restaurante o horario.
  - **1b. Ítem sin stock:** el sistema marca el ítem y solicita modificar el carrito antes de confirmar.
  - **1c. Fallo transitorio en validación:** el sistema reintenta dentro del SLA de latencia (NFR-01) o muestra error recuperable sin perder el carrito.
- **Postcondiciones:**
  1. Existe un pedido con identificador único y estado inicial trazable (correlation ID, NFR-07).
  2. Se generó un ticket pendiente para el restaurante (entrada a UC-02).
  3. El consumidor recibió confirmación con el número de pedido.
- **Criterios de aceptación (BDD):**
  - **Given** un consumidor autenticado con carrito de al menos un ítem, restaurante disponible y dirección de entrega válida
  - **When** el consumidor confirma el pedido con método de pago seleccionado
  - **Then** el sistema crea el pedido con número único, valida stock y restaurante, y responde en **< 200 ms p95** en la acción de confirmación [PRD NFR-01]

---

### UC-02: Aceptar o rechazar ticket de pedido

- **Actor primario:** Restaurante
- **Capacidad PRD:** Order Fulfillment / Kitchen (§3.4)
- **Origen:** US-02 [Brief §A.5]
- **Precondiciones:**
  1. Existe un pedido en estado que requiere aceptación del restaurante (ticket emitido tras UC-01).
  2. El restaurante tiene sesión activa en su dashboard.
- **Flujo principal:**
  1. El restaurante recibe notificación de un nuevo ticket en el dashboard.
  2. El restaurante revisa detalle del pedido (ítems, hora, notas).
  3. El restaurante **acepta** el ticket e indica tiempo estimado de preparación (ETA).
  4. El sistema actualiza el estado del pedido a “en preparación” y notifica al consumidor.
  5. El pedido queda disponible para asignación de courier cuando esté listo para retiro (UC-03).
- **Flujos alternativos:**
  - **3a. Rechazo por carga de cocina:** el restaurante rechaza con motivo; el sistema cancela el pedido, registra el motivo y notifica al consumidor; se gestiona reembolso o liberación de cargo según política (vía UC-04 si ya hubo cobro).
  - **3b. Timeout sin respuesta:** tras umbral configurado, el sistema alerta al restaurante y puede escalar a back office (fuera de detalle en este LFSD).
- **Postcondiciones:**
  1. El pedido tiene estado actualizado (aceptado con ETA, o cancelado por rechazo).
  2. El consumidor fue notificado del cambio de estado.
- **Criterios de aceptación (BDD):**
  - **Given** un ticket de pedido pendiente de aceptación visible en el dashboard del restaurante
  - **When** el restaurante acepta el ticket e ingresa un ETA de preparación
  - **Then** el estado del pedido pasa a “en preparación”, el consumidor recibe actualización y el ticket queda listo para el flujo de entrega

---

### UC-03: Asignar entrega al courier

- **Actor primario:** Courier
- **Capacidad PRD:** Delivery (§3.5)
- **Origen:** US-03 [Brief §A.5]
- **Precondiciones:**
  1. El pedido está en estado “listo para retiro” (cocina completó o aceptó según política FTGO).
  2. El courier marcó disponibilidad en la app y compartió ubicación aproximada.
  3. Existe al menos un courier elegible en la zona (integración Google Maps con degradación aceptable [PRD NFR-04]).
- **Flujo principal:**
  1. El sistema identifica couriers disponibles cercanos al restaurante del pedido.
  2. El sistema ofrece la asignación al courier con datos del pedido y restaurante.
  3. El courier **acepta** la asignación dentro del timeout (ej. **30 s** [Brief §A.5]).
  4. El sistema confirma la asignación, actualiza estado del pedido a “asignado a courier” y calcula ruta optimizada restaurante → consumidor.
  5. El courier visualiza la ruta en la app; el consumidor puede iniciar seguimiento (UC-05).
- **Flujos alternativos:**
  - **3a. Courier rechaza o timeout:** el sistema ofrece el pedido al siguiente courier cercano; si ninguno acepta, escala según reglas operativas (reasignación automática [Brief §A.5 ejemplos válidos]).
  - **3b. Mapas degradados:** el sistema asigna sin ruta optimizada en tiempo real y muestra direcciones estáticas hasta recuperar Google Maps [PRD NFR-04].
- **Postcondiciones:**
  1. Un courier queda asignado al pedido o el pedido queda en cola de reasignación.
  2. Rutas y estados quedan disponibles para tracking (UC-05).
- **Criterios de aceptación (BDD):**
  - **Given** un pedido listo para retiro y un courier disponible con ubicación conocida
  - **When** el sistema ofrece la asignación y el courier acepta dentro de 30 s
  - **Then** el pedido queda asignado al courier y se muestra ruta al restaurante y al consumidor

---

### UC-04: Procesar pago del pedido

- **Actor primario:** Consumidor (iniciador); **actores secundarios:** Sistema FTGO, Stripe
- **Capacidad PRD:** Billing & Accounting (§3.6)
- **Origen:** PRD §3.6, NFR-04, NFR-09; Brief §A.5 (pago en checkout); integración Stripe [Brief §A.2]
- **Precondiciones:**
  1. Existe un pedido creado (UC-01) con total calculado y método de pago seleccionado.
  2. La integración con Stripe está configurada (PCI-DSS delegado [PRD NFR-09]).
- **Flujo principal:**
  1. Tras la confirmación del pedido (o en el mismo paso de checkout), el sistema solicita el cobro a Stripe.
  2. Stripe autoriza o captura el pago según el modelo de negocio FTGO.
  3. El sistema actualiza el pedido a estado “pagado” o equivalente y registra la transacción.
  4. Se emiten notificaciones de recibo al consumidor (Notifications §3.7).
- **Flujos alternativos:**
  - **2a. Pasarela caída (NFR-04):** el pedido **permanece confirmado**; el cobro se encola para reintento; el consumidor recibe confirmación de pedido con indicación de pago pendiente; no se bloquea la toma de pedidos.
  - **2b. Pago rechazado (tarjeta inválida, fondos insuficientes):** el sistema informa al consumidor, mantiene el pedido en estado que permita reintentar pago o cancelar; **no** se modela como UC separado (misma meta de negocio: completar cobro del mismo pedido).
  - **2c. Rechazo de ticket (UC-02):** si el restaurante rechazó antes del cobro efectivo, se cancela o revierte el cargo según política.
- **Postcondiciones:**
  1. La transacción queda registrada (éxito, pendiente en cola o fallida con motivo).
  2. El estado del pedido refleja el resultado del pago de forma consistente con el agregado del pedido [PRD NFR-06].
- **Criterios de aceptación (BDD):**
  - **Given** un pedido confirmado con total válido y Stripe operativo
  - **When** el sistema procesa el pago en el checkout
  - **Then** el pedido queda en estado pagado y se registra el id de transacción de Stripe sin almacenar datos de tarjeta en FTGO [PRD NFR-09]

---

### UC-05: Consultar tracking en tiempo real del pedido

- **Actor primario:** Consumidor
- **Capacidad PRD:** Delivery (§3.5)
- **Origen:** PRD NFR-01 (latencia UX), NFR-02 (disponibilidad tracking 99,5 %); stakeholder Consumidor [Brief §A.2]; Brief §A.5 (tracking en tiempo real)
- **Precondiciones:**
  1. El consumidor tiene un pedido activo (estados posteriores a UC-01).
  2. El pedido tiene asignación de courier o está en preparación con actualizaciones publicadas.
- **Flujo principal:**
  1. El consumidor abre el detalle del pedido en la app.
  2. El sistema muestra estado actual (confirmado, en preparación, listo, en camino, entregado) y, si aplica, posición estimada del courier.
  3. El sistema actualiza la vista en tiempo real con latencia percibida **< 200 ms p95** en acciones de consulta/refresh [PRD NFR-01].
  4. Las actualizaciones de estado provienen de Order Fulfillment y Delivery con trazabilidad (correlation ID [PRD NFR-07]).
- **Flujos alternativos:**
  - **2a. Tracking degradado (NFR-02):** si el subsistema de tracking no cumple 99,9 %, el consumidor ve último estado conocido y mensaje de actualización demorada; SLA de tracking **99,5 %** [PRD NFR-02].
  - **2b. Mapas no disponibles:** se muestra estado textual y ETA sin mapa en vivo [PRD NFR-04].
- **Postcondiciones:**
  1. El consumidor dispone de visibilidad coherente del progreso del pedido hasta entrega o cancelación.
- **Criterios de aceptación (BDD):**
  - **Given** un consumidor con pedido activo asignado a courier en ruta
  - **When** el consumidor consulta el tracking en la app
  - **Then** el sistema muestra estado y ubicación estimada con respuesta **< 200 ms p95** y actualizaciones en tiempo real cuando el subsistema está disponible [PRD NFR-01, NFR-02]

---

## 4. Trazabilidad PRD ↔ FSD

| UC | User story / PRD | NFRs relacionados |
|----|------------------|-------------------|
| UC-01 | US-01, PRD §3.3 | NFR-01, NFR-02, NFR-06, NFR-07 |
| UC-02 | US-02, PRD §3.4 | NFR-06, Notifications §3.7 |
| UC-03 | US-03, PRD §3.5 | NFR-04, NFR-05 |
| UC-04 | PRD §3.6, Brief checkout | NFR-04, NFR-06, NFR-09 |
| UC-05 | PRD §3.5, Brief tracking | NFR-01, NFR-02, NFR-04, NFR-07 |

---

## Registro de cambios

| Versión | Fecha | Autor | Cambio |
|---------|-------|-------|--------|
| v0.2 | 2026-05-24 | LFSD generado vía PR-FSD-FTGO-001 | 5 UCs con GWT; derivados UC-04/UC-05 desde PRD y brief |
