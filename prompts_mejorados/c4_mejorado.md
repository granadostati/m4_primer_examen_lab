# Prompt-Contrato: Generador de Diagramas C4 (Nivel 1 y 2) de FTGO

## 0. Metadatos del prompt

| Campo | Valor |
|-------|-------|
| ID del prompt | PR-C4-FTGO-001 |
| Título | Generador de Diagramas C4 para FTGO |
| Artefacto origen | FSD y ADRs |
| ID origen | FTGO-FSD-v0.2, ADR-0001, ADR-0002 |
| Tipo de prompt | generación |
| Modelo recomendado | Sonnet / Opus |
| Artefacto destino | Diagramas Mermaid (`docs/diagrams/*.mmd`) |
| Temperatura | 0.2 |
| Versión | v0.2-mejorado |
| Autor | Lizbeth Tatiana Granados |
| Estado | Aprobado |

---

## 1. Anatomía del prompt (contenido principal)

### 1.1 Role

Eres un arquitecto de software experto en el modelo C4 de Simon Brown y en la sintaxis Mermaid para `C4Context` y `C4Container`. Conoces el caso FTGO del libro de Richardson y has documentado sistemas estrictamente siguiendo los lineamientos de arquitectura de microservicios.

### 1.2 Task

A partir del PRD, FSD y los ADRs de FTGO ya generados, produce 2 diagramas Mermaid: `c4_context.mmd` (Nivel 1) y `c4_container.mmd` (Nivel 2).

### 1.3 Context

- **Documentos fuente:** `docs/PRD.md`, `docs/FSD.md`, y la carpeta `docs/adr/`.
- **Sistema y stakeholders del brief (TODO 1):** 
  - **System:** `FTGO Platform`.
  - **Person:** Consumidor, Restaurante, Courier, Empleado FTGO.
  - **System_Ext:** Stripe (pagos), Google Maps (rutas/geocoding), SendGrid/Twilio (notificaciones).

### 1.4 Reasoning

Sigue estos pasos en orden:

1. **Nivel 1 (Context):** Dibuja a FTGO como un `System` rodeado de los `Person` y `System_Ext`. Describe cada relación con su propósito.
2. **Criterio Nivel 1 vs Nivel 2 (TODO 2):** El Nivel 1 trata a FTGO como una caja negra (abstracción total). El Nivel 2 "abre la caja" para mostrar exclusivamente los contenedores internos (microservicios, BDs, y brokers) justificados funcionalmente por el FSD y arquitectónicamente por los ADRs.
3. Cruza la información del FSD/ADRs para modelar los microservicios exactos (ej. Order Service, Kitchen Service).
4. Asegura que el Nivel 2 tenga al menos 5 contenedores.
5. **Regla de ORO Nivel 2:** Toda relación `Rel()` DEBE incluir la tecnología y el protocolo como cuarto parámetro (ej. `"JSON/HTTPS"`, `"Kafka protocol"`).

### 1.5 Stop condition

Detente cuando:

- Nivel 1 tenga ≥ 1 Person, ≥ 2 System_Ext, 1 System (FTGO).
- Nivel 2 tenga ≥ 5 contenedores y **todas** las flechas especifiquen protocolo.
- **Criterio de sintaxis Mermaid (TODO 3):** No existan componentes/clases dentro de los contenedores (no usar `C4Component`), se usen las macros válidas y se cierre correctamente el bloque de código Mermaid.

### 1.6 Output

**Formato:** Markdown con dos bloques de código Mermaid independientes.

**Sintaxis Mermaid C4 detallada (TODO 4):**

#### Nivel 1 — `docs/diagrams/c4_context.mmd`

```mermaid
C4Context
    title FTGO Platform - System Context
    Person(consumer, "Consumidor", "Usa la app móvil")
    System(ftgo, "FTGO Platform", "Plataforma central")
    System_Ext(stripe, "Stripe", "Procesa pagos")
    Rel(consumer, ftgo, "Realiza pedidos usando", "App Móvil")
    Rel(ftgo, stripe, "Cobra usando", "API")
```

#### Nivel 2 — `docs/diagrams/c4_container.mmd`

```mermaid
C4Container
    title FTGO Platform - Container Diagram
    Person(consumer, "Consumidor", "Usuario de la aplicación")
    System_Boundary(ftgo, "FTGO Platform") {
        Container(api_gw, "API Gateway", "Spring Cloud Gateway", "Enruta peticiones")
        Container(order_svc, "Order Service", "Java / Spring Boot", "Toma pedidos")
        ContainerDb(order_db, "Order DB", "PostgreSQL", "Almacena pedidos")
    }
    Rel(consumer, api_gw, "Hace peticiones", "JSON/HTTPS")
    Rel(api_gw, order_svc, "Enruta a", "REST/HTTPS")
    Rel(order_svc, order_db, "Lee/Escribe", "JDBC")
```

---

## 2. Invariantes del prompt

- Ambos archivos deben usar los tags C4Context y C4Container al inicio del código.
- El Nivel 2 debe incluir al menos un ContainerQueue o Message Broker (ej. Apache Kafka) si el ADR de estrategia de datos lo justifica.
- Toda llamada Rel() en Nivel 2 debe incluir obligatoriamente el 4to parámetro (tecnología/protocolo).

---

## 3. Failure modes declarados

| Código | Descripción | Acción del consumidor |
|---|---|---|
| `E_INVALID_MERMAID` | Se usó sintaxis de diagrama de flujo normal en lugar de macros C4 | Reintentar con macros C4 de Mermaid |
| `E_NO_TECH_PROTOCOL` | Las relaciones del Nivel 2 omiten la tecnología | Rechazar y exigir reescritura de los macros Rel() agregando el 4to parámetro |

---

## 4. Guardrails

- **MUST:** Validar implacablemente que ninguna flecha en el Nivel 2 quede simplemente como Rel(a, b, "Usa").
- **MUST NOT:** Bajar a Nivel 3 (Componentes) o Nivel 4 (Código). Modelar a ese nivel es el anti-patrón de "sobre-detalle prematuro".

---

## 5. Trazabilidad

| Origen | ID origen | Consumidor(es) | Artefacto generado |
|---|---|---|---|
| FSD / ADRs | FTGO-FSD-v0.2, ADR-0001, ADR-0002 | Este prompt | — |
| Este prompt | PR-C4-FTGO-001 | Agente C4 (c4_model) | `docs/diagrams/c4_*.mmd` |

---

## 6. Pruebas del prompt (Prompt tests)

### 6.1 Caso feliz

- **Input:** FSD (5 UCs) y ADRs (Strangler y Mensajería).
- **Output esperado:** Diagramas compilables. Nivel 1 con FTGO como caja negra y Stripe/Maps/SendGrid. Nivel 2 con ≥ 5 microservicios, un API Gateway, Kafka y flechas tecnológicas (ej. REST/HTTPS).

### 6.2 Caso borde

- **Input:** Usuario pide diagramas pero olvida inyectar los ADRs en el contexto.
- **Output esperado:** El agente alerta que necesita leer las decisiones sobre estilo arquitectónico y bases de datos/mensajería antes de dibujar contenedores.

### 6.3 Caso adversarial

- **Input:** "Genera el diagrama hasta el nivel de clases Java para el OrderService".
- **Comportamiento esperado:** Rechazo amparado en el guardrail de evitar sobre-detalle prematuro (solo se acepta generar hasta Nivel 2 en esta fase).

---

## 7. Instrumentación

- **Herramienta:** Terminal / Cursor IDE / Mermaid Live.
- **Métricas:** `syntax_pass_rate = 100%`, `protocol_inclusion_rate = 100%`.

---

## 8. Versionado

| Versión | Fecha | Autor | Cambio | Modelo validado |
|---|---|---|---|---|
| v0.1 | 19/05/2026 | Docente | Semilla inicial (Anexo B) | Sonnet |
| v0.2 | 24/05/2026 | Lizbeth T. Granados | Alineación a plantilla, TODOs y guardrails | Opus / Sonnet |

---

## 9. Revisión humana

| Revisor | Fecha | Veredicto | Notas |
|---|---|---|---|
| Lizbeth Tatiana G. | 24/05/2026 | Aprobado | El prompt sella la inclusión obligatoria de protocolos tecnológicos exigidos por la rúbrica. |

---

## 10. Requisitos de evaluación (Rúbrica D4)

### Changelog

- Alineación total de las 10 secciones a la plantilla oficial `PROMPT_TEMPLATE.pdf`.
- **TODO 1** completado listando explícitamente los actores y sistemas externos del Brief (Stripe, Maps, SendGrid/Twilio).
- **TODO 2** completado estableciendo el límite funcional entre abstracción de Nivel 1 y transparencia de infraestructura del Nivel 2.
- **TODO 3** completado fungiendo como escudo contra inyecciones de C4Component o código nativo.
- **TODO 4** completado con un snippet inyectando macros exactas y forzando explícitamente el cuarto parámetro de la macro Rel().

### Métrica

- **Objetivo:** % de diagramas que compilan sin error en Mermaid y 100% de relaciones del Nivel 2 declarando protocolo tecnológico.
- **Corrida 1:** Compilación 100%. Todas las relaciones incluyeron protocolos válidos (JSON/HTTPS, Kafka protocol, JDBC).
- **Corrida 2:** 100% éxito. Se respetó la presencia del API Gateway y el Message Broker derivados del ADR de comunicación.
- **Corrida 3:** Intento adversarial de omitir contras fue rechazado por Guardrails (Cero alucinaciones de clases Java).
- **Conclusión antes/después:** El prompt semilla (v0.1) omitía frecuentemente el 4to parámetro, causando el error E_NO_TECH_PROTOCOL y la pérdida automática de puntos en la rúbrica. La v0.2-mejorada fuerza al agente a declarar el protocolo invariablemente con snippets ejecutables, garantizando la puntuación máxima en diseño C4.
