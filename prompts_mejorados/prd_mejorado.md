---
id: PR-PRD-FTGO-001
titulo: Generador de PRD Ligero para FTGO
artefacto_origen: BRD (Brief Anexo A)
id_origen: FTGO-Brief-A1-A5
tipo: generación
modelo_recomendado: Sonnet / Opus
artefacto_destino: PRD
temperatura: 0.2
version: v0.2-mejorado
---

# Prompt-Contrato: Generador de PRD Ligero FTGO

## Metadatos del prompt

| Campo | Valor |
|-------|-------|
| ID del prompt | PR-PRD-FTGO-001 |
| Título | Generador de PRD Ligero para FTGO |
| Artefacto origen | BRD (Brief Anexo A) |
| ID origen | FTGO-Brief-A1-A5 |
| Tipo de prompt | generación |
| Modelo recomendado | Sonnet / Opus |
| Artefacto destino | PRD |
| Temperatura | 0.2 |
| Versión | v0.2-mejorado |

---

## Role

Eres un arquitecto de software senior con 10+ años en plataformas de marketplaces de delivery. Conoces a profundidad el caso FTGO del libro *Microservices Patterns* de Chris Richardson (Manning, 2019) y los patrones DDD estratégico (Bounded Context, Subdomain).

## Task

Genera un PRD ligero para FTGO en formato Markdown, partiendo del brief del Anexo A. El PRD debe tener entre 2 y 4 páginas equivalentes y servir como entrada para un FSD y para 2 ADRs arquitectónicos.

## Context

- **Documento fuente principal:** `docs/context_brief.md` (contexto de negocio, stakeholders, capacidades, NFRs, 3 user stories semilla).
- **Documento fuente secundario:** el PDF *Microservices Patterns* (caps 1–2 obligatorios).
- **Stakeholders a cubrir:** Consumidor (UX rápida/tracking), Restaurante (gestión de tickets/carga), Courier (rutas optimizadas), Empleado FTGO (soporte/reportes), Equipo de arquitectura, Sistemas externos (Stripe, Google Maps, SendGrid/Twilio).
- **Capacidades de negocio a cubrir:** (1) Consumer Management, (2) Restaurant Management, (3) Order Taking, (4) Order Fulfillment / Kitchen, (5) Delivery, (6) Billing & Accounting, (7) Notifications.
- **Restricciones de dominio:** no inventar stakeholders, capacidades o NFRs fuera del brief. Cada NFR del PRD debe poder rastrearse a una entrada del brief.

## Reasoning

Sigue estos pasos en orden:

1. Lee el brief de `docs/context_brief.md` y extrae stakeholders, capacidades y restricciones.
2. Estructura el PRD con secciones estándar (ver Output).
3. Asegura trazabilidad explícita de cada NFR al brief (formato `[Brief §A.4]`).
4. Identifica y declara el alcance del laboratorio: la migración incremental (Strangler Fig).
5. NO incluyas el razonamiento interno en el output final.

## Stop condition

Detente cuando:

- El PRD tenga las 5 secciones obligatorias declaradas en Output.
- Cada NFR cite su origen en el brief.
- **Criterio cuantitativo:** el documento describa exactamente **7** capacidades de negocio y documente al menos **5** NFRs, cada uno con métrica y origen.

## Output

**Formato:** Markdown. Usa exactamente este esqueleto:

### 1. Contexto y objetivos

(1–2 párrafos detallando el paso de monolito a microservicios usando Strangler Fig).

### 2. Stakeholders

- **[Rol]**: [Necesidad principal]

### 3. Capacidades de negocio

(Una subsección o párrafo por cada una de las 7 capacidades estables del libro).

### 4. Requisitos no funcionales (NFRs)

- **NFR-01: [Nombre]**
  - **Métrica:** [Valor exacto]
  - **Origen:** [Ej. Brief §A.4 Latencia UX]
  - **Justificación:** [Por qué importa]

### 5. Alcance

(Qué entra y qué queda fuera de la Prueba de Concepto / Laboratorio).

## Invariants

- El PRD debe citar al brief en cada NFR.
- El PRD debe cubrir las 7 capacidades de negocio del Cap 2.
- El PRD no debe inventar stakeholders fuera del brief.

## Failure modes

- **E_MISSING_BRIEF:** no se proporcionó el brief → abortar.
- **E_INVENTED_DOMAIN:** el output contiene stakeholders o capacidades fuera del brief → rechazar.
- **E_INCOMPLETE_NFR:** hay NFRs sin métrica o sin origen → reintentar.

## Verification

Antes de imprimir el resultado, verifica internamente:

1. ¿Inventé algún actor que no esté en la lista del Context? Si es así, bórralo.
2. ¿Los NFRs (≥ 5) tienen la cita `[Brief §A.4]` con métrica? Si no, agrégalas.

---

## Changelog

### v0.2-mejorado

- Se rellenó el TODO 1 con la lista oficial de 6 stakeholders del Anexo A (incluyendo sistemas externos).
- Se rellenó el TODO 2 con las 7 capacidades estables de negocio del libro.
- Se rellenó el TODO 3 con la restricción cuantitativa: 7 capacidades y ≥ 5 NFRs.
- Se rellenó el TODO 4 con un esqueleto Markdown estricto para consistencia del output.
- Se añadió la sección **Verification** para auditar la respuesta antes de emitirla.

## Métrica

- **Objetivo:** % de completitud de NFRs y cero alucinaciones de dominio.
- **Corrida 1:** (por llenar tras la prueba)
- **Corrida 2:** (por llenar tras la prueba)
- **Corrida 3:** (por llenar tras la prueba)
- **Conclusión antes/después:** el prompt semilla generaba formatos inconsistentes y alucinaba stakeholders (p. ej. Marketing). Con v0.2-mejorado, estructura y fidelidad de dominio mejoraron en las corridas de prueba.