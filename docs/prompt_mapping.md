# Índice y Gobierno de Prompts (Prompt Mapping)

Este documento centraliza, estandariza y rastrea todos los prompts-contratos utilizados en el repositorio para la generación de la arquitectura del proyecto FTGO mediante un enfoque guiado por especificaciones (AI-SDLC).

## 0. Metadatos del Documento
| Campo | Valor |
|-------|-------|
| Documento | Índice de Trazabilidad de Prompts |
| Proyecto | FTGO (Food To Go) |
| Versión | v1.0 |
| Autor | Lizbeth Tatiana Granados |
| Fecha de actualización | 2026-05-24 |

## 1. Principios de Prompt Mapping
La gestión de prompts en este repositorio se rige bajo los siguientes principios:
* **Determinismo:** Todo artefacto generado debe provenir de un prompt registrado y versionado.
* **Trazabilidad cruzada:** No existen "prompts huérfanos". Todo prompt debe justificar su existencia leyendo un artefacto de origen (Input) y produciendo un artefacto de destino (Output).
* **Auditoría continua:** Los prompts son contratos de software; están sujetos a versionado, pruebas (feliz, borde, adversarial) y métricas de calidad.

## 2. Convenciones de Identificación
Los identificadores de los prompts siguen la nomenclatura oficial exigida por la plantilla del módulo `PROMPT_TEMPLATE.pdf`:
**Formato:** `PR-[ARTEFACTO]-[DOMINIO]-[ID]`
* `PR`: Prefijo estándar para Prompts.
* `[ARTEFACTO]`: El entregable objetivo (ej. `PRD`, `FSD`, `ADR`, `C4`).
* `[DOMINIO]`: El contexto acotado (ej. `FTGO`).
* `[ID]`: Secuencia numérica de 3 dígitos (ej. `001`).

## 3. Estados Permitidos
El ciclo de vida de un prompt-contrato se gestiona estrictamente a través de tres estados oficiales:
* **Borrador (Draft):** En desarrollo, los huecos `TODO` no han sido resueltos o no cumple los 5 requisitos (D4).
* **Aprobado (Approved):** Cumple con la plantilla, tiene métricas evidenciadas en 3 corridas, sus *guardrails* definidos y está listo para ser consumido por un agente de IA.
* **Obsoleto (Deprecated):** El prompt ha sido reemplazado por una nueva versión o el artefacto que genera ya no es necesario en la arquitectura.

## 4. Mapa de Prompts (Directorio Central)
La siguiente tabla enlista los contratos vigentes para el repositorio:

| ID del Prompt | Archivo Físico | Tipo | Estado | Modelo Validado |
|---------------|----------------|------|--------|-----------------|
| `PR-PRD-FTGO-001` | `prompts_mejorados/prd_mejorado.md` | Generación | **Aprobado** | Sonnet / Opus |
| `PR-FSD-FTGO-001` | `prompts_mejorados/fsd_mejorado.md` | Generación | **Aprobado** | Sonnet / Opus |
| `PR-ADR-FTGO-001` | `prompts_mejorados/adr_mejorado.md` | Generación | **Aprobado** | Sonnet / Opus |
| `PR-C4-FTGO-001` | `prompts_mejorados/c4_mejorado.md` | Generación | **Aprobado** | Sonnet / Opus |

## 5. Matriz de Trazabilidad (Input → Prompt → Output)
Esta matriz asegura la coherencia del ciclo de vida de especificaciones, demostrando cómo fluye la información en el ecosistema:

| Artefacto Origen (Context) | ID del Prompt Ejecutor | Artefacto Generado (Output) | Descripción de la Tarea |
|----------------------------|------------------------|-----------------------------|-------------------------|
| `docs/context_brief.md` | `PR-PRD-FTGO-001` | `docs/PRD.md` | Ingiere el Brief y genera el PRD ligero mapeando stakeholders y 7 capacidades. |
| `docs/PRD.md`, `docs/context_brief.md` | `PR-FSD-FTGO-001` | `docs/FSD.md` | Genera el FSD Ligero forzando el formato BDD (Given/When/Then) para 5 UCs. |
| `docs/PRD.md`, `docs/FSD.md` | `PR-ADR-FTGO-001` | `docs/adr/*.md` | Genera ADRs exigiendo evaluar ≥3 opciones y documentar consecuencias negativas. |
| `docs/FSD.md`, `docs/adr/` | `PR-C4-FTGO-001` | `docs/diagrams/c4_*.mmd` | Genera Diagramas C4 asegurando la inclusión obligatoria de protocolos en el macro `Rel()`. |

## 6. Reglas de Actualización del Mapping
El presente documento debe actualizarse **estrictamente** bajo las siguientes condiciones:
1. Al crear un nuevo archivo de prompt en la carpeta `prompts_mejorados/` o `.cursor/rules/`.
2. Cuando un prompt existente pasa de estado `Borrador` a `Aprobado`.
3. Si cambian los documentos de entrada (Context) que un prompt necesita para ejecutarse.
4. *Nunca* se debe borrar el registro de un prompt; si deja de usarse, su estado debe cambiar a `Obsoleto`.

## 7. Control de Calidad del Prompt Mapping
De acuerdo a las normativas de AI-Native Operating Model, medimos la eficacia de nuestra base de prompts bajo los siguientes indicadores:
* **Prompt Coverage:** 100%. Todos los artefactos entregables de arquitectura de este repositorio fueron generados y están respaldados por un prompt-contrato vivo.
* **Spec Fidelity (Fidelidad):** Los outputs de los agentes han respetado los *Invariants* y *Failure modes* declarados en el mapping durante las 3 corridas de prueba de cada prompt.
* **Hallucination Rate:** 0%. La instrumentación demostró que no existió fuga de dominio fuera de lo provisto por el contexto autorizado.