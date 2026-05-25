---
name: c4_model
description: >
  Autor y validador de diagramas C4 (Context, Container, Component) en Mermaid. 
  Activar cuando el usuario edita un archivo `*.mmd` con cabecera `C4Context`, `C4Container` o `C4Component`, 
  o cuando pide explícitamente "diagrama C4 nivel N". Consume FSD y PRD; produce el bloque Mermaid 
  correspondiente con tabla de trazabilidad UC ↔ contenedor y validación cruzada contra el FSD.
allowed-tools:
  - read
  - edit
model-tier: sonnet
fsd-version-min: v2.1
status: stable
owner: Lizbeth Tatiana Granados
---

# Skill: c4_model (autor + validador C4 Mermaid)

> **Convención de tu estructura**: Este skill vive en `.agents/skills/c4_model/skill.md` para ser consumido por Antigravity / Claude Code en tu repositorio local.

## 1. Cuándo activarlo (triggers)
- DURANTE: edición o creación de `*.mmd` con cabecera `C4Context`, `C4Container` o `C4Component`.
- ARRANCA cuando: el usuario invoca `"@c4_model de <sistema>"` o abre un archivo `.mmd` con cabecera C4.
- NO ACTIVAR cuando: el usuario está en fase de descubrimiento de negocio (BRD/MRD); el skill asume FSD y PRD ya redactados.

## 2. Entradas obligatorias (Inputs)
El usuario MUST proporcionar al menos una de:
- Ruta al FSD: `docs/FSD.md` (todo o sección específica).
- Pegado de las 3 user stories más críticas del PRD/FSD.
- Nivel C4 deseado (1 = Contexto, 2 = Contenedores, 3 = Componentes).
Si falta cualquiera, responder: *"Necesito el FSD o las 3 UC críticas + nivel C4 deseado antes de dibujar."*

## 3. Fuentes de verdad (orden de precedencia)
1. Fragmento del FSD (UC, BR, NFR, diccionario).
2. PRD vigente (capacidades, restricciones de producto).
3. ADRs vigentes en `docs/adr/`.
4. Convenciones del repositorio (paquetes, módulos existentes).

## 4. Procedimiento
1. **`discovery`** — Identificar las 3 UC más críticas del FSD y los actores/sistemas externos.
2. **`draft`** — Emitir borrador Mermaid del nivel solicitado (con tecnología y protocolo en cada relación).
3. **`validate`** — Cruzar contra el FSD: cada UC tiene su contenedor; cada contenedor cita el UC que justifica su existencia; reportar gaps.
4. **`refine`** — Cerrar gaps y refinar el modelo. Bajar a nivel 3 si el contenedor crítico es identificable.

## 5. Salida esperada
- Bloque(s) Mermaid C4 listo(s) para guardar en `docs/diagrams/c4_level[_].mmd`.
- Tabla de trazabilidad UC ↔ Contenedor obligatoria al final:

| UC del FSD | Contenedor C4 | Justificación (1 línea) |
|------------|---------------|--------------------------|
| FSD-UC-001 | `api-gateway` | enforce JWT por NFR-007  |

## 6. Verificación (criterios de "bien hecho")
- Cabecera Mermaid coincide con el nivel solicitado (`C4Context` para nivel 1, etc.); cero mezcla de niveles.
- Cada `Container` o `Component` tiene tecnología explícita (no "DB", sí "PostgreSQL 16") y protocolo en `Rel` (no "usa", sí "HTTPS/REST").
- Cada UC crítico tiene su contenedor; los gaps están documentados.
- El archivo `.mmd` es diff-friendly: una sentencia por línea, indentación consistente.

## 7. Anti-patrones específicos
- **Alucinación de contenedores**: añadir servicios que ningún UC justifica.
- **Sobre-detalle prematuro**: bajar a nivel 4 (Código). Está explícitamente fuera del alcance.
- **Mezcla de niveles**: clases en un `C4Container`, contenedores dentro de un `C4Component`.
- **Tecnología genérica**: "DB", "API", "Frontend" sin versión ni stack concreto.

## 8. Mini ejemplo de invocación
> "@c4_model Genera el C4 nivel 2 para FTGO. UC críticos: UC-01, UC-04, UC-05. Stack: Spring Boot, PostgreSQL, Kafka. Usa los ADRs de `docs/adr/`."

## 9. Modos de fallo conocidos
- El FSD no menciona un actor o sistema externo que aparece en el PRD → STOP, pedir aclaración.
- Dos UC distintos se mapean al mismo contenedor sin justificación → reportar como gap y proponer split.
- Usuario pide **Nivel 4 (Code)** → responder con la advertencia del anti-patrón "Sobre-detalle prematuro".

## 10. Registro de cambios del Skill
| Versión | Fecha | Autor | Cambio |
|---------|-------------|---------|-----------------------------------------|
| 0.1.0 | 24/05/2026 | Lizbeth Tatiana Granados | Versión inicial adaptada de c4.pdf para Antigravity respetando SKILL_TEMPLATE.md |