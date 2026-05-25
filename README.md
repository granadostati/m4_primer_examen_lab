# FTGO — Examen práctico Módulo 4

Este repositorio contiene la resolución del examen práctico del **Módulo 4**, documentando la migración del monolito **FTGO** hacia una arquitectura de microservicios usando el patrón **Strangler Fig**. Todo el diseño fue guiado por especificaciones (AI-SDLC) utilizando **prompts-contrato** estrictos.

---

## 1. Estructura del repositorio

La arquitectura documental sigue una estructura jerárquica lista para ser consumida por humanos y por agentes de IA:

```text
├── .agents/skills/          # Skills nativos para Claude Code / Antigravity
│   └── c4_model/skill.md
├── .cursor/rules/           # Reglas y skills para Cursor
│   └── c4_model.mdc
├── docs/                    # Artefactos oficiales de arquitectura
│   ├── adr/
│   │   ├── 0001-estilo-arquitectonico.md
│   │   └── 0002-estrategia-datos.md
│   ├── diagrams/
│   │   ├── c4_context.mmd
│   │   ├── c4_container.mmd
│   │   └── README.md
│   ├── context_brief.md     # Fuente de verdad (Brief Anexo A)
│   ├── FSD.md               # Especificación funcional ligera (LFSD)
│   ├── PRD.md               # Documento de requisitos del producto
│   └── prompt_mapping.md    # Índice de trazabilidad de prompts
├── prompts_mejorados/       # Prompts-contrato (rúbrica D4)
│   ├── adr_mejorado.md
│   ├── c4_mejorado.md
│   ├── fsd_mejorado.md
│   └── prd_mejorado.md
└── README.md                # Este documento
```

---

## 2. Comandos ejecutables (invocación de prompts)

Comandos usados en el chat del agente (Cursor) para generar artefactos de forma reproducible. Copia y pega en el IDE:

### Generar PRD ligero

```text
Ejecuta el prompt-contrato @prompts_mejorados/prd_mejorado.md. Lee @docs/context_brief.md y genera @docs/PRD.md.
```

### Generar FSD ligero

```text
Ejecuta el prompt-contrato @prompts_mejorados/fsd_mejorado.md. Lee @docs/PRD.md y @docs/context_brief.md y genera @docs/FSD.md.
```

### Generar ADR 0001 (estilo arquitectónico)

```text
Ejecuta @prompts_mejorados/adr_mejorado.md. Lee @docs/PRD.md, @docs/FSD.md y @docs/context_brief.md. Redacta @docs/adr/0001-estilo-arquitectonico.md sobre migración Strangler Fig (monolito → microservicios).
```

### Generar ADR 0002 (estrategia de datos / IPC)

```text
Ejecuta @prompts_mejorados/adr_mejorado.md. Lee @docs/PRD.md, @docs/FSD.md y @docs/context_brief.md. Redacta @docs/adr/0002-estrategia-datos.md (REST síncrono vs mensajería asíncrona). Mínimo 3 alternativas y consecuencias negativas.
```

### Generar diagramas C4 (nivel 1 y 2)

```text
@.cursor/rules/c4_model.mdc Genera C4 nivel 1 y 2 para FTGO. Lee @docs/PRD.md y @docs/FSD.md (UC críticos UC-01, UC-04, UC-05). Revisa @docs/adr/. Guarda en @docs/diagrams/c4_context.mmd y @docs/diagrams/c4_container.mmd. Protocolo en el 4.º parámetro de cada Rel() en nivel 2.
```

---

## 3. Métricas declaradas (evaluación de prompts D4)

Se mejoraron los 4 prompts semilla del examen (TODOs, sección de verificación, changelog y métricas).

| Artefacto | Objetivo de la métrica | Evidencia tras 3 corridas | Conclusión antes/después |
|-----------|------------------------|---------------------------|---------------------------|
| **PRD** | 100 % completitud de NFRs y 0 % alucinaciones de dominio | ≥ 5 NFRs con métrica y `[Brief §A.4]` | El prompt semilla alucinaba roles; el mejorado fija stakeholders y 7 capacidades del Anexo A |
| **FSD** | 100 % de UCs con Given/When/Then | 5 UCs exactos con BDD | El semilla truncaba o improvisaba UCs; el mejorado fuerza plantilla y regla de granularidad |
| **ADRs** | ≥ 3 alternativas y consecuencias negativas explícitas | Monolito / Big-Bang / Strangler (y REST/Kafka/híbrido) con trade-offs | El semilla omitía costos; el mejorado exige honestidad arquitectónica |
| **C4** | 100 % de `Rel()` nivel 2 con protocolo/tecnología | Flechas con `HTTPS REST JSON`, `JDBC PostgreSQL 16`, `async Apache Kafka 3.x` | El semilla mezclaba niveles y omitía el 4.º parámetro; el mejorado separa bloques L1/L2 |

---

## 4. Self-check de la rúbrica del examen

- [x] **Estructura y entrega:** rama `release/exam-lab` en repositorio individual
- [x] **PRD ligero** (`docs/PRD.md`): contexto, stakeholders, 7 capacidades, ≥ 5 NFRs, alcance
- [x] **FSD ligero** (`docs/FSD.md`): 5 UCs con Given/When/Then explícito
- [x] **ADRs** (`docs/adr/`): 2 ADRs con ≥ 3 opciones, trade-offs y consecuencias +/- explícitas
- [x] **Diagramas C4** (`docs/diagrams/`): nivel 1 y 2 en Mermaid; nivel 2 con protocolo en todas las relaciones
- [x] **Prompts mejorados** (`prompts_mejorados/`): 4 prompts con requisitos D4 (TODOs, verificación, changelog, comandos en README, métricas)
- [x] **Trazabilidad:** dominio FTGO sin inventar; citas al brief y a Richardson en PRD/FSD/ADR

---

## Referencias

- Brief: [docs/context_brief.md](docs/context_brief.md)
- Richardson, *Microservices Patterns* (Manning, 2019)
- Repo oficial FTGO: https://github.com/microservices-patterns/ftgo-application
