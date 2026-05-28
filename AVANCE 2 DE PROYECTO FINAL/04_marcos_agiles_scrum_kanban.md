# **4. Marco de ejecución ágil: Scrum + Kanban**

Scrum y Kanban se aplican exclusivamente en los ciclos BML que requieren desarrollo de software: **Ciclo 3 (MVP v1.0)** y **Ciclo 4 (MVP v2.0)**. El Ciclo 1 (prototipo navegable), el Ciclo 2 (entrevistas) y el Ciclo 5 (demo en video) no requieren Sprint formal (Kniberg, 2015; Hammarberg & Sundén, 2014).

## **4.1. Equipo de trabajo — roles en el Sprint**

Cada integrante asume un rol de Scrum definido para la construcción técnica de los MVPs.

| Rol Scrum            | Persona        | Responsabilidad en el Build                                                                              |
| :------------------- | :------------- | :------------------------------------------------------------------------------------------------------- |
| **Product Owner**    | Andrés Mendoza | Define y prioriza las historias de usuario. Acepta los incrementos finales.                               |
| **Scrum Master**     | Sofía Rojas    | Facilita las ceremonias, elimina impedimentos y modera las sesiones de testing y QA.                     |
| **Development Team** | Luis Castro    | Diseño UX/UI y desarrollo del frontend responsivo.                                                       |
| **Development Team** | Carlos Ruiz    | Desarrollo del backend, base de datos, lógica de inventario y validación de criterios de aceptación.     |

## **4.2. Eventos y artefactos de Scrum**

### **4.2.1. Eventos**

Los eventos Scrum se aplican en cada Sprint de desarrollo. La columna de aplicación describe el enfoque para el primer Sprint (Ciclo 3).

| Evento                   | Descripción general                                                        | Aplicación en el Sprint 1 de desarrollo (Ciclo 3)                                                                                                                                                                  |
| :----------------------- | :------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint**               | Ciclo de duración fija que contiene los demás eventos. | Duración de 2 semanas. **Objetivo del Sprint (Sprint Goal):** Desplegar el sistema básico de pedidos e inventario en entorno de prueba. |
| **Sprint Planning**      | Reunión para planear el trabajo del Sprint.                    | El equipo selecciona las historias de usuario del MVP v1.0, integrando los ajustes de UX del Ciclo 2.                                                                                                             |
| **Daily Scrum**          | Reunión diaria de 15 min para coordinar el equipo. | Revisión del avance en el tablero Kanban y resolución de bloqueos en la integración backend-frontend. |
| **Sprint Review**        | Presentación del incremento al cliente/stakeholders. | Demostración del flujo de registro de pedidos y control de stock funcionando en vivo.                                                                                                                   |
| **Sprint Retrospective** | Mejora del proceso de trabajo del equipo. | Análisis de la velocidad del equipo y ajuste de la comunicación entre el diseñador y el desarrollador. |

### **4.2.2. Artefactos**

| Artefacto           | Descripción                                                                                                                                 | Contenido en este proyecto                                                                                                                                                                               |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Product Backlog** | Lista priorizada de requerimientos del sistema.                                                                                           | Módulo de pedidos, gestión de inventario, lista de entregas, dashboard responsivo y base de datos de productos. |
| **Sprint Backlog**  | Tareas seleccionadas para el Sprint actual.                                                                                                | Implementación de la base de datos, creación de formularios de pedido y vista de inventario. |
| **Incremento**      | Resultado funcional del Sprint que cumple el DoD.                                                                                           | Versión usable del sistema desplegada en entorno de prueba, capaz de registrar un pedido y descontar stock. |

## **4.3. Tablero Kanban del Sprint**

El tablero Kanban gestiona el flujo diario de tareas con límites WIP para evitar la saturación y hacer visibles los bloqueos inmediatamente (Hammarberg & Sundén, 2014):

| 📋 Sprint Backlog                | 🔍 En diseño/análisis (WIP ≤ 3)  | ⚙️ En desarrollo (WIP ≤ 5)        | 🧪 En testing (WIP ≤ 3)       | ✅ Done                     |
| :------------------------------- | :------------------------------- | :-------------------------------- | :---------------------------- | :-------------------------- |
| _(historias pendientes)_ | _(prototipado de vistas)_ | _(coding frontend/backend)_ | _(QA y validación)_ | _(DoD cumplida)_ |

**Definición de Done (DoD):** Una tarea se marca como Done cuando:
1. El código está implementado y desplegado en el entorno de prueba.
2. Ha sido verificado por Ana López contra los criterios de aceptación.
3. No presenta errores críticos de usabilidad en dispositivos móviles.

## **4.4. Historias de usuario y gestión de tareas**

- Se utilizan **historias de usuario** (ej. *"Como vendedor, quiero registrar un pedido rápidamente para evitar errores de anotación"*) que se desglosan en tareas técnicas.
- La gestión se realiza en **GitHub Projects**, permitiendo la visibilidad del Product Backlog y el seguimiento del tablero Kanban en tiempo real.

## **4.5. Gestión de tareas incompletas y nuevos Sprints**

Si una tarea no alcanza el estado Done al cierre del Sprint:
- **Tareas bloqueadas:** Regresan al Product Backlog para ser repriorizadas por el PO.
- **Tareas parcialmente avanzadas:** Se analizan en la Retrospective; si son críticas, se trasladan al siguiente Sprint manteniendo el avance.
- **Sprint Goal no alcanzado:** El incremento no se considera válido y se planifica un Sprint correctivo antes de avanzar al siguiente ciclo BML.
