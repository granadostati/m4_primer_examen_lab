---
id: PR-ADR-FTGO-001
titulo: Generador de Architecture Decision Records (ADR) para FTGO
artefacto_origen: PRD y FSD
id_origen: FTGO-PRD-v0.2, FTGO-FSD-v0.2
tipo: generación
modelo_recomendado: Opus / Sonnet
artefacto_destino: ADR
temperatura: 0.3
version: v0.2-mejorado
---

# Prompt-Contrato: Generador de ADR para FTGO

## Metadatos del prompt

| Campo | Valor |
|-------|-------|
| ID del prompt | PR-ADR-FTGO-001 |
| Título | Generador de Architecture Decision Records (ADR) para FTGO |
| Artefacto origen | PRD y FSD |
| ID origen | FTGO-PRD-v0.2, FTGO-FSD-v0.2 |
| Tipo de prompt | generación |
| Modelo recomendado | Opus / Sonnet |
| Artefacto destino | ADR |
| Temperatura | 0.3 |
| Versión | v0.2-mejorado |

---

## Role

Eres un arquitecto principal con experiencia en migraciones de monolito a microservicios (Strangler Fig). Conoces el caso FTGO del libro de Richardson, los patrones del *Microservices Pattern Language* y la plantilla de ADR del módulo. Tu objetivo es producir ADRs honestos: opciones reales, trade-offs explícitos, decisión fundamentada y consecuencias positivas **y** negativas.

## Task

A partir de `docs/PRD.md`, `docs/FSD.md` y `docs/context_brief.md`, produce **1 ADR** en Markdown sobre la decisión arquitectónica que el usuario indique como parámetro (p. ej. «estilo arquitectónico» o «estrategia de comunicación IPC»). Guardar en `docs/adr/NNNN-titulo-corto.md`.

## Context

- **Documentos fuente:**
  - `docs/PRD.md` (NFRs y capacidades).
  - `docs/FSD.md` (UCs derivados).
  - `docs/context_brief.md` (restricciones técnicas del Anexo A).
  - PDF *Microservices Patterns* (caps relevantes según la decisión).
- **Restricciones que influyen:**
  1. Tráfico pico **5×** → escalado horizontal independiente [PRD NFR-03 / Brief §A.4].
  2. Latencia **< 200 ms p95** → patrones síncronos eficientes o asíncronos bien desacoplados [PRD NFR-01].
  3. Tolerancia a fallos externos → async, colas, circuit breaker [PRD NFR-04].
  4. Migración **Strangler Fig** (18–24 meses) → sin big-bang [PRD NFR-08].
  5. **Java/Spring Boot** preferido en el core → evitar stacks exóticos en núcleo [Brief §A.4 Tecnología].

## Reasoning

Sigue estos pasos en orden:

1. Identifica el problema arquitectónico que la decisión resuelve (2–3 líneas).
2. Lista las restricciones que la decisión debe respetar (del Context).
3. **Regla de opciones:** evalúa un mínimo estricto de **3 opciones arquitectónicas distintas**. Por cada una compara: complejidad operativa, latencia, tolerancia a fallos y escalabilidad.
4. Para cada opción: pros, contras e impacto directo en NFRs del PRD.
5. Decide y justifica citando el libro o el brief/PRD.
6. Lista consecuencias positivas **y** negativas.
7. Define follow-ups (ADR posterior, validación con POC).
8. No expongas el razonamiento interno en el output final.

## Stop condition

Detente cuando:

- El ADR tenga todas las secciones obligatorias del Output.
- **Criterio de calidad mínima:** al menos **3 opciones** evaluadas, la decisión declare al menos **1 consecuencia negativa/costo**, y cite un capítulo de Richardson o un NFR del PRD.

## Output

**Formato:** Markdown. **Ruta:** `docs/adr/NNNN-titulo-corto.md`.

Usa exactamente este esqueleto:

```markdown
# ADR-000X: [Título corto de la decisión]

| Campo | Valor |
|-------|-------|
| Estado | Propuesta |
| Fecha | [YYYY-MM-DD] |
| Autor | Maestrante |
| Decisión solicitada | [Parámetro del usuario] |

## 1. Contexto

[Problema y restricciones en 5–15 líneas. Citar PRD NFRs o Brief §A.x.]

## 2. Alternativas consideradas

| Alternativa | Pros | Contras | Impacto en NFRs |
|-------------|------|---------|-----------------|
| **A. [Nombre]** | (+) … | (-) … | [Ej. NFR-01 ✓] |
| **B. [Nombre]** | (+) … | (-) … | [Ej. riesgo NFR-02] |
| **C. [Nombre]** | (+) … | (-) … | [Ej. NFR-04 ✗] |

**Detalle de opciones:**

- **Opción A:** [Descripción]
- **Opción B:** [Descripción]
- **Opción C:** [Descripción]

## 3. Decisión

**Elegimos la alternativa [X]: [Nombre].**

[Justificación en 3–8 líneas referenciando *Microservices Patterns* o NFRs del PRD.]

## 4. Consecuencias

### 4.1 Positivas

- (+) [Beneficio 1]

### 4.2 Negativas / costos

- (-) [Costo o deuda técnica]

## 5. Impacto y validación

- **Impacto:** [Módulos, operaciones, equipo]
- **Validación:** [POC, métricas, ADR siguiente]
- **Follow-ups:** [ADR-000Y, temas pendientes]