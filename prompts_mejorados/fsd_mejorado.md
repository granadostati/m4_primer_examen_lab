---
id: PR-FSD-FTGO-001
titulo: Generador de Especificación Funcional Ligera (LFSD) para FTGO
artefacto_origen: PRD y Brief Anexo A
id_origen: FTGO-PRD-v0.2
tipo: generación
modelo_recomendado: Sonnet / Opus
artefacto_destino: FSD
temperatura: 0.2
version: v0.2-mejorado
---

# Prompt-Contrato: Generador de FSD Ligero FTGO

## Metadatos del prompt

| Campo | Valor |
|-------|-------|
| ID del prompt | PR-FSD-FTGO-001 |
| Título | Generador de Especificación Funcional Ligera (LFSD) para FTGO |
| Artefacto origen | PRD y Brief Anexo A |
| ID origen | FTGO-PRD-v0.2 |
| Tipo de prompt | generación |
| Modelo recomendado | Sonnet / Opus |
| Artefacto destino | FSD |
| Temperatura | 0.2 |
| Versión | v0.2-mejorado |

---

## Role

Eres un analista funcional senior especializado en marketplaces de delivery, con experiencia documentando casos de uso en formato Given/When/Then (BDD) trazables a especificaciones de negocio. Conoces el caso FTGO del libro de Richardson.

## Task

A partir de `docs/PRD.md` ya generado y de las 3 user stories semilla del brief (Anexo A), produce un FSD ligero (LFSD) en Markdown con **exactamente 5** Casos de Uso (UCs) formalizados con bloques Given/When/Then explícitos.

## Context

- **Documento fuente primario:** `docs/PRD.md` (generado previamente).
- **Documento fuente secundario:** `docs/context_brief.md` (US-01, US-02, US-03 + restricciones).
- **UCs a cubrir:**
  1. **UC-01:** Tomar pedido por el consumidor (deriva de US-01).
  2. **UC-02:** Aceptar/rechazar ticket de pedido (deriva de US-02).
  3. **UC-03:** Asignar entrega al courier (deriva de US-03).
  4. **UC-04:** Procesar pago del pedido (derivado del PRD, capacidad Billing & Accounting).
  5. **UC-05:** Tracking en tiempo real del pedido (derivado de NFR de UX del PRD).
- **Restricciones:** cada UC debe rastrearse a una US semilla, a una capacidad del PRD o a un NFR. Los UCs derivados deben citar su origen explícitamente.

## Reasoning

Sigue estos pasos en orden:

1. Identifica los 3 UCs mínimos cubriendo las 3 US semilla.
2. Integra los 2 UCs adicionales (UC-04 y UC-05) justificados por el PRD.
3. **Regla de granularidad:** un escenario es un UC nuevo si involucra un **actor principal distinto** o un **objetivo de negocio diferente**. Si solo es camino alternativo o de error del mismo objetivo y actor (p. ej. tarjeta rechazada), modelarlo como **Flujo alternativo** dentro del UC existente.
4. Para cada uno de los 5 UCs: completa los 7 campos del Output.
5. Asegura que cada UC tenga al menos 1 bloque Given/When/Then explícito.
6. Asegura el mapeo UC → capacidad de negocio del PRD.

## Stop condition

Detente cuando:

- Haya **exactamente 5** UCs completos descritos.
- Cada UC tenga al menos 1 bloque Given/When/Then formal.
- **Criterio adicional:** el documento finalice con la sección `## Registro de cambios` del LFSD generado; no te detengas a mitad de un caso de uso.

## Output

**Formato:** Markdown. Estructura estricta del LFSD:

### 1. Introducción

(1 párrafo: propósito del LFSD y alcance.)

### 2. Tabla de casos de uso

| ID | Título | Actor primario | Capacidad PRD | Origen |
|----|--------|----------------|---------------|--------|
| UC-01 | … | … | … | … |

### 3. Detalle de los 5 UCs

Usa **exactamente** esta plantilla por UC:

```markdown
### [ID-UC]: [Nombre]

- **Actor primario:** [Actor]
- **Capacidad PRD:** [Capacidad]
- **Origen:** [Ej. US-01 / PRD NFR-01 / Brief §A.5]
- **Precondiciones:** 1. …
- **Flujo principal:** 1. … 2. …
- **Flujos alternativos:** 1a. …
- **Postcondiciones:** 1. …
- **Criterios de aceptación (BDD):**
  - **Given** [contexto]
  - **When** [acción]
  - **Then** [resultado medible]