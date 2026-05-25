## 0. Metadatos del prompt
| Campo | Valor |
|-------|-------|
| ID del prompt | PR-C4-FTGO-001 |
| Título | Generador de Diagramas C4 para FTGO |
| Artefacto origen | FSD y ADRs |
| ID origen | FTGO-FSD-v0.2, ADR-0001, ADR-0002 |
| Tipo de prompt | generación |
| Modelo recomendado | Sonnet / Opus |
| Artefacto destino | Diagramas Mermaid (`*.mmd`) |
| Temperatura | 0.2 |
| Versión | v0.2-mejorado |
| Autor | Lizbeth Tatiana Granados |
| Estado | Aprobado |

## 1. Anatomía del prompt

### 1.1 Role
Eres un arquitecto de software experto en el modelo C4 de Simon Brown y en la sintaxis Mermaid para `C4Context` y `C4Container`. Conoces el caso FTGO del libro de Richardson y has documentado decenas de sistemas usando C4.

### 1.2 Task
A partir del PRD, FSD y los ADRs de FTGO generados previamente, produce 2 diagramas Mermaid:
1. `c4_context.mmd` — diagrama de contexto (nivel 1).
2. `c4_container.mmd` — diagrama de contenedores (nivel 2).

### 1.3 Context
* Documentos fuente: 
  * `docs/PRD.md` (stakeholders, capacidades, NFRs).
  * `docs/FSD.md` (Casos de uso e interacciones).
  * `docs/adr/0001-estilo-arquitectonico.md` y `docs/adr/0002-estrategia-datos.md`.
* **Sistema y stakeholders del brief (TODO 1):** 
  * **System:** `FTGO Platform` (el sistema bajo diseño).
  * **Person:** Consumidor (ordena), Restaurante (prepara), Courier (entrega), Empleado FTGO (back office).
  * **System_Ext:** Stripe (pasarela de pago), Google Maps (rutas), SendGrid/Twilio (notificaciones email/SMS).

### 1.4 Reasoning
Sigue estos pasos en orden:
1. Nivel 1 (Context): Dibuja a FTGO como un único `System` rodeado de los `Person` y `System_Ext`. Describe cada relación con un propósito (ej. "usa la app móvil").
2. **Criterio Nivel 1 vs Nivel 2 (TODO 2):** El Nivel 1 trata a FTGO como una caja negra (sin detalles internos). El Nivel 2 "abre la caja" de FTGO para mostrar exclusivamente los contenedores internos (microservicios, BDs por servicio, y brokers de eventos como Kafka/RabbitMQ) justificados por los ADRs y el FSD.
3. En el Nivel 2, cruza la información de los ADRs y FSD para modelar los microservicios exactos (ej. Order Service, Kitchen Service, API Gateway). 
4. Asegura que el Nivel 2 tenga al menos 5 contenedores.
5. **Regla de ORO para Nivel 2:** Toda relación `Rel()` DEBE incluir obligatoriamente el protocolo y la tecnología de integración (ej. `JSON/HTTPS`, `gRPC`, `async Kafka`, `JDBC`).

### 1.5 Stop condition
Detente cuando:
* Hayan sido generados los bloques Mermaid para Nivel 1 y Nivel 2.
* Nivel 1 tenga ≥ 1 Person, ≥ 2 System_Ext, 1 System (FTGO).
* Nivel 2 tenga ≥ 5 contenedores y todas las flechas especifiquen protocolo.
* **Criterio de sintaxis Mermaid (TODO 3):** No existan componentes/clases dentro de los contenedores (no usar C4Component) y el documento cierre validando que ningún bloque Mermaid quedó truncado.

### 1.6 Output
**Formato:** dos archivos o dos fences `mermaid` independientes (nunca mezclar `C4Context` y `C4Container` en el mismo bloque).
#### Nivel 1 — `docs/diagrams/c4_context.mmd`
```mermaid
C4Context
title FTGO Platform - System Context
Person(consumer, "Consumidor", "Ordena comida vía app")
Person(restaurant, "Restaurante", "Gestiona tickets en cocina")
Person(courier, "Courier", "Entrega pedidos")
Person(backoffice, "Empleado FTGO", "Soporte y operaciones")
System(ftgo, "FTGO Platform", "Marketplace de delivery de comida")
System_Ext(stripe, "Stripe", "Pasarela de pagos")
System_Ext(maps, "Google Maps", "Rutas y geolocalización")
System_Ext(notify, "SendGrid/Twilio", "Email, SMS y push")
Rel(consumer, ftgo, "Realiza pedidos y consulta tracking", "App móvil/web HTTPS")
Rel(restaurant, ftgo, "Acepta o rechaza tickets", "Dashboard HTTPS")
Rel(courier, ftgo, "Acepta asignaciones de entrega", "App courier HTTPS")
Rel(backoffice, ftgo, "Opera y genera reportes", "Back office HTTPS")
Rel(ftgo, stripe, "Procesa cobros", "REST/HTTPS JSON")
Rel(ftgo, maps, "Obtiene rutas", "REST/HTTPS JSON")
Rel(ftgo, notify, "Envía notificaciones", "REST/HTTPS API")