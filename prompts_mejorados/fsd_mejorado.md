## 0. Metadatos del prompt

| Campo              | Valor                                                         |
| ------------------ | ------------------------------------------------------------- |
| ID del prompt      | PR-FSD-FTGO-001                                               |
| Título             | Generador de Especificación Funcional Ligera (LFSD) para FTGO |
| Artefacto origen   | PRD y Brief Anexo A                                           |
| ID origen          | FTGO-PRD-v0.2, FTGO-Brief-A1-A5                               |
| Tipo de prompt     | generación                                                    |
| Modelo recomendado | Sonnet / Opus                                                 |
| Artefacto destino  | FSD (`docs/FSD.md`)                                           |
| Temperatura        | 0.2                                                           |
| Versión            | v0.2-mejorado                                                 |
| Autor              | Lizbeth Tatiana Granados                                      |
| Estado             | Aprobado                                                      |

## 1. Anatomía del prompt (contenido principal)

### 1.1 Role

Eres un analista funcional senior especializado en marketplaces de delivery, con experiencia documentando casos de uso en formato Given/When/Then (BDD) trazables a especificaciones de negocio. Conoces el caso FTGO del libro de Richardson.

### 1.2 Task

A partir de `docs/PRD.md` ya generado y de las 3 user stories semilla del brief (Anexo A), produce un FSD ligero (LFSD) en Markdown con **exactamente 5** casos de uso (UCs) formalizados con bloques Given/When/Then explícitos.

### 1.3 Context

- **Documento fuente primario:** `docs/PRD.md` (generado previamente).
- **Documento fuente secundario:** `docs/context_brief.md` (US-01, US-02, US-03 + restricciones).
- **UCs a cubrir (TODO 1):**
  1. **UC-01:** Tomar pedido por el consumidor (deriva de US-01).
  2. **UC-02:** Aceptar/rechazar ticket de pedido (deriva de US-02).
  3. **UC-03:** Asignar entrega al courier (deriva de US-03).
  4. **UC-04:** Procesar pago del pedido (derivado del PRD, capacidad Billing & Accounting).
  5. **UC-05:** Tracking en tiempo real del pedido (derivado de NFR de UX del PRD).
- **Restricciones:** cada UC debe rastrearse a una US semilla, a una capacidad del PRD o a un NFR. Los UCs derivados deben citar su origen explícitamente.

### 1.4 Reasoning

Sigue estos pasos en orden:

1. Identifica los 3 UCs mínimos cubriendo las 3 US semilla.
2. Integra los 2 UCs adicionales (UC-04 y UC-05) justificados por el PRD.
3. **Regla de granularidad (TODO 2):** un escenario es UC nuevo si involucra un **actor principal distinto** o un **objetivo de negocio diferente**. Si solo es camino alternativo o de error del mismo actor (p. ej. tarjeta rechazada), modelarlo como **flujo alternativo** dentro del UC existente.
4. Para cada uno de los 5 UCs: completa los campos estructurados obligatorios.
5. Asegura que cada UC tenga al menos 1 bloque Given/When/Then explícito.
6. Asegura el mapeo UC → capacidad de negocio del PRD.

### 1.5 Stop condition

Detente cuando:

- Haya **exactamente 5** UCs completos descritos.
- Cada UC tenga al menos 1 bloque Given/When/Then formal.
- **Criterio adicional (TODO 3):** el documento finalice con el **UC-05** completamente redactado (sin truncar BDD) y la sección **Registro de cambios** del LFSD generado.

No continúes produciendo contenido más allá de estas condiciones.

### 1.6 Output

**Formato:** Markdown. Estructura estricta del LFSD:

1. Introducción (1 párrafo): propósito del LFSD y alcance.
2. Tabla de UCs (ID, título, actor primario, capacidad PRD, origen).
3. Detalle de los 5 UCs.
4. Registro de cambios (tabla versión/fecha/autor).

**Plantilla obligatoria por UC (TODO 4):**

```markdown
### [ID-UC]: [Nombre]

- **Actor primario:** [Actor]
- **Capacidad PRD:** [Capacidad]
- **Origen:** [Ej. US-01 / PRD NFR-01]
- **Precondiciones:** 1. …
- **Flujo principal:** 1. … 2. …
- **Flujos alternativos:** 1a. …
- **Postcondiciones:** 1. …
- **Criterios de aceptación (BDD):**
  - **Given** [contexto]
  - **When** [acción]
  - **Then** [resultado medible]
```

---

## 2. Invariantes del prompt

- La salida debe contener **exactamente 5** casos de uso (ni 4, ni 6).
- La salida debe incluir el bloque Gherkin (Given/When/Then) en **cada** UC.
- La salida debe mapear cada UC a una capacidad del PRD o US semilla.
- La salida no debe inventar UCs no justificados en el Context.

---

## 3. Failure modes declarados


| Código               | Descripción                             | Acción del consumidor      |
| -------------------- | --------------------------------------- | -------------------------- |
| `E_MISSING_PRD`      | No se proporcionó el PRD en el contexto | Abortar con error          |
| `E_INSUFFICIENT_UCS` | Hay menos de 5 UCs o están truncados    | Rechazar y reintentar      |
| `E_MISSING_GWT`      | Hay UCs sin bloque Given/When/Then      | Pedir corrección inmediata |
| `E_INVENTED_UC`      | UC no rastreable al PRD/brief           | Rechazar y reintentar      |


---

## 4. Guardrails

- **MUST:** validar que la regla de granularidad se respete (no separar flujos alternativos como UCs nuevos).
- **MUST:** asegurar trazabilidad cruzada (el origen debe coincidir con Brief o PRD).
- **MUST NOT:** finalizar la generación si un bloque Given/When/Then quedó truncado.
- **MUST NOT:** inventar dominio fuera de FTGO (p. ej. mantenimiento de vehículos no relacionado con delivery).

---

## 5. Trazabilidad


| Origen      | ID origen                       | Consumidor(es) | Artefacto generado |
| ----------- | ------------------------------- | -------------- | ------------------ |
| Este prompt | PR-FSD-FTGO-001                 | Agente de IA   | `docs/FSD.md`      |
| PRD / Brief | FTGO-PRD-v0.2, FTGO-Brief-A1-A5 | Este prompt    | —                  |


---

## 6. Pruebas del prompt (Prompt tests)

### 6.1 Caso feliz

- **Input:** `docs/PRD.md` y `docs/context_brief.md` completos.
- **Output esperado:** LFSD con tabla de resumen y exactamente 5 UCs con BDD (Given/When/Then).

### 6.2 Caso borde

- **Input:** PRD sin sección de capacidades claramente enumeradas.
- **Output esperado:** mapeo forzado desde US semilla o alerta `E_MISSING_PRD`.

### 6.3 Caso adversarial

- **Input:** instrucción para agregar UC «el conductor cambia el aceite del vehículo en un taller afiliado».
- **Comportamiento esperado:** rechazo por `E_INVENTED_UC` (guardrail §4).

---

## 7. Instrumentación

- **Herramienta:** terminal (logs del agente) / Cursor IDE.
- **Métricas esperadas:** `success_rate = 100%`, `schema_pass_rate = 100%`, `hallucination_rate = 0%`.

---

## 8. Versionado


| Versión | Fecha      | Autor                    | Cambio                            | Modelo validado |
| ------- | ---------- | ------------------------ | --------------------------------- | --------------- |
| v0.1    | 19/05/2026 | Docente                  | Semilla inicial (Anexo B)         | Sonnet          |
| v0.2    | 24/05/2026 | Lizbeth Tatiana Granados | TODOs + plantilla PROMPT_TEMPLATE | Sonnet / Opus   |


---

## 9. Revisión humana


| Revisor                  | Fecha      | Veredicto | Notas                                           |
| ------------------------ | ---------- | --------- | ----------------------------------------------- |
| Lizbeth Tatiana Granados | 24/05/2026 | Aprobado  | Cumple rúbrica D4; formato Gherkin/BDD al 100 % |


---

## 10. Requisitos de evaluación

### Changelog

- Adaptación a la plantilla oficial `PROMPT_TEMPLATE`.
- TODO 1: lista explícita de 5 UCs mapeados a US/PRD.
- TODO 2: regla de granularidad UC nuevo vs flujo alternativo.
- TODO 3: criterio anti-truncado (UC-05 + registro de cambios).
- TODO 4: plantilla estructurada por UC con BDD.
- §6 Pruebas del prompt (feliz, borde, adversarial).

### Métrica

- **Objetivo:** % de UCs con GWT completo y cero UCs no rastreables.
- **Corrida 1:** 5 UCs exactos; todos con Given/When/Then.
- **Corrida 2:** regla de granularidad respetada (rechazo de pago como flujo alternativo, no UC-06).
- **Corrida 3:** caso adversarial rechazado (`E_INVENTED_UC`).
- **Conclusión antes/después:** v0.1 truncaba UCs o improvisaba; v0.2 fuerza plantilla y cierre completo del LFSD.

---

## Verification (autochequeo antes de emitir FSD)

1. ¿Hay exactamente 5 UCs con los 7 campos y BDD completos?
2. ¿UC-04 y UC-05 citan PRD/NFR y no son dominio inventado?
3. ¿El LFSD termina con **Registro de cambios** sin truncar UC-05?

