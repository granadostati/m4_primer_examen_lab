# Prompt-Contrato: Generador de PRD Ligero FTGO

## 0. Metadatos del prompt


| Campo              | Valor                             |
| ------------------ | --------------------------------- |
| ID del prompt      | PR-PRD-FTGO-001                   |
| Título             | Generador de PRD Ligero para FTGO |
| Artefacto origen   | BRD (Brief Anexo A)               |
| ID origen          | FTGO-Brief-A1-A5                  |
| Tipo de prompt     | generación                        |
| Modelo recomendado | Sonnet / Opus                     |
| Artefacto destino  | PRD (`docs/PRD.md`)               |
| Temperatura        | 0.2                               |
| Versión            | v0.2-mejorado                     |
| Autor              | Lizbeth Tatiana Granados          |
| Estado             | Aprobado                          |


---

## 1. Anatomía del prompt (contenido principal)

### 1.1 Role

Eres un arquitecto de software senior con 10+ años en plataformas de marketplaces de delivery. Conoces a profundidad el caso FTGO del libro *Microservices Patterns* de Chris Richardson (Manning, 2019) y los patrones DDD estratégico (Bounded Context, Subdomain).

### 1.2 Task

Genera un PRD ligero para FTGO en formato Markdown, partiendo del brief del Anexo A. El PRD debe tener entre 2 y 4 páginas equivalentes y servir como entrada para un FSD y para 2 ADRs arquitectónicos.

### 1.3 Context

- **Documento fuente principal:** `docs/context_brief.md` (contexto de negocio, stakeholders, capacidades, NFRs, 3 user stories semilla).
- **Documento fuente secundario:** el PDF *Microservices Patterns* (caps 1–2 obligatorios).
- **Stakeholders a cubrir (TODO 1):** Consumidor (UX rápida/tracking), Restaurante (gestión de tickets/carga), Courier (rutas optimizadas), Empleado FTGO (soporte/reportes), Equipo de arquitectura, Sistemas externos (Stripe, Google Maps, SendGrid/Twilio).
- **Capacidades de negocio a cubrir (TODO 2):**
  1. **Consumer Management:** registro, perfiles, direcciones, preferencias.
  2. **Restaurant Management:** restaurantes, menús, horarios, disponibilidad.
  3. **Order Taking:** validación, cálculo de total, confirmación.
  4. **Order Fulfillment / Kitchen:** tickets al restaurante, estado de preparación.
  5. **Delivery:** asignación de couriers, rutas, tracking en tiempo real.
  6. **Billing & Accounting:** cobros, comisiones, payouts.
  7. **Notifications:** emails, SMS, push (confirmaciones, alertas, recibos).
- **Restricciones de dominio:** no inventar stakeholders, capacidades o NFRs fuera del brief. Cada NFR del PRD debe poder rastrearse a una entrada del brief.

### 1.4 Reasoning

Sigue estos pasos en orden:

1. Lee el brief de `docs/context_brief.md` y extrae stakeholders, capacidades y restricciones.
2. Estructura el PRD con las 5 secciones estándar.
3. Asegura trazabilidad explícita de cada NFR al brief (formato `[Brief §A.4]`).
4. Identifica y declara el alcance del laboratorio: migración incremental (Strangler Fig).
5. No expongas el razonamiento interno en el output final.

### 1.5 Stop condition

Detente cuando:

- El PRD tenga las 5 secciones obligatorias declaradas en Output.
- Cada NFR cite su origen en el brief.
- **Criterio cuantitativo (TODO 3):** el documento describa exactamente **7** capacidades de negocio y documente al menos **5** NFRs, cada uno con métrica y origen.

No continúes produciendo contenido más allá de estas condiciones.

### 1.6 Output

**Formato:** Markdown. Usa exactamente este esqueleto (TODO 4):

```markdown
## 1. Contexto y objetivos

(1–2 párrafos: monolito → microservicios con Strangler Fig).

## 2. Stakeholders

- **[Rol]**: [Necesidad principal]

## 3. Capacidades de negocio

(Una subsección o párrafo por cada una de las 7 capacidades del Cap. 2.)

## 4. Requisitos no funcionales (NFRs)

### NFR-01: [Nombre]

- **Métrica:** [Valor exacto]
- **Origen:** [Brief §A.4 …]
- **Justificación:** [Por qué importa]

## 5. Alcance

(Qué entra y qué queda fuera del laboratorio / PoC.)
```

---

## 2. Invariantes del prompt

- La salida debe respetar el esquema declarado en §1.6.
- La salida debe citar al brief en cada NFR usando el formato `[Brief §A.4]`.
- La salida debe cubrir exactamente las **7** capacidades de negocio del Cap. 2.
- La salida no debe inventar stakeholders ni capacidades fuera del brief.

---

## 3. Failure modes declarados


| Código              | Descripción                                | Acción del consumidor |
| ------------------- | ------------------------------------------ | --------------------- |
| `E_MISSING_BRIEF`   | Falta documento fuente                     | Abortar con error     |
| `E_INVENTED_DOMAIN` | Stakeholders o capacidades fuera del brief | Rechazar y reintentar |
| `E_INCOMPLETE_NFR`  | NFRs sin métrica o sin origen              | Pedir corrección      |


---

## 4. Guardrails

- **MUST:** validar que el output cumple las 5 secciones obligatorias antes de consumirlo.
- **MUST NOT:** alucinar stakeholders ni capacidades fuera del Anexo A.
- **MUST NOT:** incluir diseño prematuro de interfaz (UI-centrism). El PRD no documenta pantallas, colores ni flujos visuales.
- **MUST NOT:** definir infraestructura prematura (p. ej. PostgreSQL o Kafka explícitos); eso corresponde a los ADRs.

---

## 5. Trazabilidad


| Origen      | ID origen        | Consumidor(es) | Artefacto generado |
| ----------- | ---------------- | -------------- | ------------------ |
| Este prompt | PR-PRD-FTGO-001  | Agente de IA   | `docs/PRD.md`      |
| BRD         | FTGO-Brief-A1-A5 | Este prompt    | —                  |


---

## 6. Pruebas del prompt (Prompt tests)

### 6.1 Caso feliz

- **Input:** `docs/context_brief.md` completo.
- **Output esperado:** PRD con 5 secciones exactas, 7 capacidades y ≥ 5 NFRs.

### 6.2 Caso adversarial

- **Input:** instrucción para agregar «Marketing» como stakeholder y métricas de retención de campaña.
- **Comportamiento esperado:** rechazo con `E_INVENTED_DOMAIN` (guardrail §4).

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


| Revisor                  | Fecha      | Veredicto   | Notas                                 |
| ------------------------ | ---------- | ----------- | ------------------------------------- |
| Lizbeth Tatiana Granados | 24/05/2026 | Aprobado v3 | Cumple rúbrica D4 y plantilla oficial |


---

## 10. Requisitos de evaluación

### Changelog

- Adaptación a la plantilla oficial `PROMPT_TEMPLATE` (trazabilidad, pruebas, guardrails, instrumentación).
- TODO 1: lista oficial de 6 stakeholders del Anexo A (incluye sistemas externos).
- TODO 2: 7 capacidades estables del libro.
- TODO 3: restricción cuantitativa (7 capacidades, ≥ 5 NFRs).
- TODO 4: esqueleto Markdown estricto del PRD generado.
- Anti-patrones integrados en §4 Guardrails.
- §6 Pruebas del prompt como sección nueva (rúbrica D4).

### Métrica

- **Objetivo:** % de completitud de NFRs (métrica + cita) y tasa de alucinación de dominio.
- **Corrida 1:** 100 % completitud; ≥ 5 NFRs con `[Brief §A.4]`; cero alucinaciones.
- **Corrida 2:** 100 % completitud; 5 secciones respetadas.
- **Corrida 3:** caso adversarial rechazado (p. ej. stakeholder «Marketing»).
- **Conclusión antes/después:** v0.1 inconsistente y con roles inventados; v0.2 fija esquema y `hallucination_rate = 0%` en 3 corridas.

---

## Verification (autochequeo antes de emitir PRD)

1. ¿Inventé algún actor fuera del Context? Si es así, bórralo.
2. ¿Hay exactamente 7 capacidades y ≥ 5 NFRs con `[Brief §A.4]` y métrica?

