---
description: "Tareas de implementación del Dashboard principal"
---

# Tasks: Dashboard principal

**Input**: Documentos de diseño de `specs/001-dashboard-principal/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/)

**Tests**: Se incluyen tareas de pruebas porque el plan técnico solicita pruebas unitarias, de integración, autorización, estados vacíos y errores. En cada historia, preparar y ejecutar sus pruebas antes de implementar; deben fallar por ausencia del comportamiento esperado.

**Organización**: Las tareas están agrupadas por historia de usuario y siguen su prioridad. Los archivos son rutas objetivo del plan; el repositorio todavía no contiene aplicación fuente.

## Formato

- `[P]`: puede ejecutarse en paralelo con tareas que no modifiquen sus mismos archivos ni dependan de su resultado.
- `[US1]`–`[US4]`: identifica la historia descrita en `spec.md`.
- Toda tarea indica los archivos que debe crear, modificar o validar.

## Phase 1: Setup

**Propósito**: acordar y crear la estructura base de frontend y backend.

- [ ] T001 Confirmar versión compatible de Node.js, administrador de paquetes y herramientas DOM de prueba; registrar las decisiones en `specs/001-dashboard-principal/plan.md`, `specs/001-dashboard-principal/research.md` y `specs/001-dashboard-principal/quickstart.md`.
- [ ] T002 [P] Crear el manifiesto y scripts del cliente con React, TypeScript, Vite, Tailwind CSS y Vitest en `frontend/package.json`.
- [ ] T003 [P] Crear el manifiesto y scripts del servidor con Express, TypeScript, Prisma, Vitest y Supertest en `backend/package.json`.
- [ ] T004 Configurar Vite, React/TypeScript y Tailwind según las versiones acordadas en `frontend/vite.config.ts`, `frontend/tsconfig.json` y `frontend/src/index.css`.
- [ ] T005 Configurar compilación TypeScript y ejecución de Vitest del backend en `backend/tsconfig.json` y `backend/vitest.config.ts`.

---

## Phase 2: Foundational

**Propósito**: confirmar las dependencias de datos/autorización y preparar infraestructura común antes de las historias.

- [ ] T006 Confirmar con responsables de los módulos fuente qué campos/estados representan equipos en bodega, stock disponible, vigencia de garantía y equipo arreglado/listo para volver; actualizar los mapeos en `specs/001-dashboard-principal/data-model.md` y las dependencias en `specs/001-dashboard-principal/plan.md`.
- [ ] T007 Identificar el mecanismo interno existente de autenticación/autorización y cómo se reconoce a un usuario autorizado; documentar la integración en `specs/001-dashboard-principal/plan.md` y `specs/001-dashboard-principal/contracts/dashboard-api.md` sin seleccionar un proveedor nuevo.
- [ ] T008 Mapear los modelos Prisma de lectura a las fuentes aprobadas en `backend/prisma/schema.prisma`, incluyendo activos, tipos, disponibilidad, garantía, entrega lista, movimientos y usuarios conforme a `data-model.md` (`InventoryItem.internalId`, `InventoryItem.serialNumber`, `InventoryItem.kind`, `InventoryItem.typeId`, `InventoryType.id`, `InventoryType.name`, `InventoryType.kind`, `InventoryStatus.itemId`, `InventoryStatus.status`, `WarrantyRecord.itemId`, `WarrantyRecord.validFrom`, `WarrantyRecord.validUntil`, `ReadyForReturnRecord.itemId`, `ReadyForReturnRecord.status`, `InventoryMovement.itemId`, `InventoryMovement.type`, `InventoryMovement.occurredAt`, `InventoryMovement.responsibleUserId`, `InternalUser.id`, `InternalUser.displayName`); reutilizar tablas existentes y no duplicar módulos ni datos.
- [ ] T009 Crear solo las migraciones aprobadas para el modelo compartido en `backend/prisma/migrations/<timestamp>_shared_inventory/migration.sql`, después de validar el mapeo fuente de T006.
- [ ] T010 Implementar el middleware que valida la identidad autorizada existente en `backend/src/middleware/requireInternalUser.ts`, sin añadir acceso para colaboradores o proveedores.
- [ ] T011 Configurar la instancia Express, montaje del router del dashboard y middleware central de errores en `backend/src/app.ts` y `backend/src/middleware/errorHandler.ts`.
- [ ] T012 Configurar PostgreSQL de pruebas y fixtures sintéticos para activos, tipos, disponibilidad, garantías, entregas, movimientos y usuarios en `backend/src/infrastructure/database/prisma.ts`, `backend/tests/setup.ts` y `backend/tests/fixtures/dashboard.ts`; no implementar la lógica de los módulos fuente ni usar credenciales reales o datos del mockup.

**Checkpoint**: herramientas, modelo compartido, acceso interno, manejo de errores y fixtures están listos; las reglas comerciales pendientes aún deben resolverse en la historia correspondiente.

---

## Phase 3: User Story 1 - Consultar el estado general del inventario (Prioridad: P1, MVP)

**Meta**: mostrar los cuatro indicadores calculados desde registros reales y manejar cero/error sin datos estáticos.

**Prueba independiente**: con fixtures, cada valor coincide con sus registros fuente; conteos vacíos responden cero; un error en una consulta se presenta como error de esa sección, no como cero.

### Pruebas de User Story 1

- [ ] T013 [P] [US1] Agregar pruebas unitarias de conteos con fixtures vacíos y poblados en `backend/tests/unit/modules/dashboard/dashboard.service.test.ts`; cubrir los cuatro campos de `DashboardIndicator` según `data-model.md` (`DashboardIndicator.availableEquipment`, `DashboardIndicator.sparePartUnitsInStock`, `DashboardIndicator.activeWarranties`, `DashboardIndicator.pendingDeliveries`).
- [ ] T014 [P] [US1] Agregar pruebas Supertest de éxito, conteos vacíos y fallos independientes para `GET /api/dashboard/indicators/available-equipment`, `GET /api/dashboard/indicators/spare-parts-in-stock`, `GET /api/dashboard/indicators/active-warranties` y `GET /api/dashboard/indicators/pending-deliveries` en `backend/tests/integration/modules/dashboard/indicators.test.ts`.
- [ ] T015 [P] [US1] Probar estados de carga, datos, cero y error de las tarjetas de indicadores en `frontend/src/features/dashboard/components/IndicatorCards.test.tsx`.

### Implementación de User Story 1

- [ ] T016 [US1] Implementar consultas Prisma independientes por indicador en `backend/src/modules/dashboard/dashboard.repository.ts`, usando los mapeos aprobados y `data-model.md` (`InventoryStatus.itemId`, `InventoryStatus.status`, `SparePartStock.typeId`, `SparePartStock.availableUnits`); un fallo de una consulta no debe hacer fallar las otras.
- [ ] T017 [US1] Implementar un cálculo de servicio independiente por indicador en `backend/src/modules/dashboard/dashboard.service.ts`, conforme a `data-model.md` (`DashboardIndicator.availableEquipment`, `DashboardIndicator.sparePartUnitsInStock`, `DashboardIndicator.activeWarranties`, `DashboardIndicator.pendingDeliveries`) y `specs/001-dashboard-principal/spec.md` (FR-014, FR-015); no convertir errores en ceros válidos.
- [ ] T018 [US1] Exponer los cuatro recursos GET de indicadores y propagar fallos independientemente en `backend/src/modules/dashboard/dashboard.controller.ts` y `backend/src/modules/dashboard/dashboard.routes.ts`, conforme a `specs/001-dashboard-principal/contracts/dashboard-api.md`.
- [ ] T019 [US1] Crear el cliente tipado para los cuatro endpoints de indicadores y conservar éxito/error por tarjeta en `frontend/src/features/dashboard/services/dashboardApi.ts`.
- [ ] T020 [US1] Implementar las tarjetas y su integración inicial con la página en `frontend/src/features/dashboard/components/IndicatorCards.tsx` y `frontend/src/features/dashboard/pages/DashboardPage.tsx`, siguiendo el mockup y los estados de `spec.md`.

**Checkpoint**: los indicadores funcionan y se verifican independientemente del centro de alertas, movimientos y accesos rápidos.

---

## Phase 4: User Story 2 - Revisar alertas operativas (Prioridad: P1)

**Meta**: mostrar alertas calculadas para stock por tipo, garantías próximas a vencer y equipos arreglados/listos para volver.

**Prueba independiente**: cada tipo de alerta aparece solo cuando cumple su regla; el stock se evalúa por tipo con límites 0, 2, 3 y 4; lista vacía y error se distinguen.

### Decisión pendiente previa a la implementación

- [ ] T021 [US2] Resolver niveles/reglas de prioridad y semántica temporal/zona horaria de garantías; actualizar la decisión en `specs/001-dashboard-principal/spec.md`, `specs/001-dashboard-principal/data-model.md` y `specs/001-dashboard-principal/contracts/dashboard-api.md` antes de codificar esos comportamientos.

### Pruebas de User Story 2
- [ ] T022 [P] [US2] Agregar pruebas unitarias para stock por tipo (0, 2, 3 y 4), garantía dentro/fuera del límite aprobado y estado de entrega listo/no listo en `backend/tests/unit/modules/dashboard/dashboard.alerts.test.ts`; cubrir `SparePartStock.availableUnits`, `WarrantyRecord.validUntil`, `ReadyForReturnRecord.status` y `DashboardAlert.type` según `data-model.md`.
- [ ] T023 [P] [US2] Agregar pruebas Supertest de alertas activas, lista vacía, umbral por tipo y error del endpoint en `backend/tests/integration/modules/dashboard/alerts.test.ts`.
- [ ] T024 [P] [US2] Probar los estados de carga, vacío, error y categorías visuales del centro de alertas en `frontend/src/features/dashboard/components/AlertCenter.test.tsx`.

### Implementación de User Story 2

- [ ] T025 [US2] Implementar consultas de stock agrupadas por tipo, garantías y equipos listos para volver en `backend/src/modules/dashboard/dashboard.repository.ts`, aplicando los mapeos aprobados y `data-model.md` (`SparePartStock.typeId`, `SparePartStock.availableUnits`, `WarrantyRecord.itemId`, `WarrantyRecord.validFrom`, `WarrantyRecord.validUntil`, `ReadyForReturnRecord.itemId`, `ReadyForReturnRecord.status`).
- [ ] T026 [US2] Implementar la composición de alertas en `backend/src/modules/dashboard/dashboard.service.ts` aplicando las reglas de `specs/001-dashboard-principal/spec.md` (FR-005) y construir los campos definidos en `data-model.md` (`DashboardAlert.type`, `DashboardAlert.summary`, `DashboardAlert.relatedRecordId`, `DashboardAlert.availableUnits`, `DashboardAlert.priority`) usando la prioridad aprobada en T021.
- [ ] T027 [US2] Exponer `GET /api/dashboard/alerts` con respuesta vacía válida y errores separados en `backend/src/modules/dashboard/dashboard.controller.ts` y `backend/src/modules/dashboard/dashboard.routes.ts`, según `specs/001-dashboard-principal/contracts/dashboard-api.md`.
- [ ] T028 [US2] Implementar el centro de alertas con identificación visual por tipo/prioridad y estado vacío/error en `frontend/src/features/dashboard/components/AlertCenter.tsx` e integrarlo en `frontend/src/features/dashboard/pages/DashboardPage.tsx`; no inventar una severidad antes de resolver T021.

**Checkpoint**: alertas de stock, garantía y entrega son independientes de los movimientos y se pueden validar con fixtures.

---

## Phase 5: User Story 3 - Consultar movimientos recientes (Prioridad: P2)

**Meta**: mostrar movimientos reales en orden descendente con activo, tipo, fecha y responsable.

**Prueba independiente**: confirmar orden y trazabilidad con varios registros; sin registros aparece vacío; el error se diferencia del vacío.

### Decisión pendiente previa a la implementación

- [ ] T029 [US3] Acordar cantidad, paginación y período de movimientos “recientes”; actualizar `specs/001-dashboard-principal/spec.md`, `specs/001-dashboard-principal/plan.md` y `specs/001-dashboard-principal/contracts/dashboard-api.md` sin usar la cantidad del mockup como regla.

### Pruebas de User Story 3
- [ ] T030 [P] [US3] Agregar pruebas unitarias de mapeo, orden y lista vacía en `backend/tests/unit/modules/dashboard/dashboard.movements.test.ts`; verificar `InventoryMovement.itemId`, `InventoryMovement.type`, `InventoryMovement.occurredAt` e `InventoryMovement.responsibleUserId` según `data-model.md`.
- [ ] T031 [P] [US3] Agregar pruebas Supertest de respuesta trazable, orden, vacío y error para `GET /api/dashboard/recent-movements` en `backend/tests/integration/modules/dashboard/recentMovements.test.ts`.
- [ ] T032 [P] [US3] Probar estados de carga, vacío, error y visualización de los campos requeridos en `frontend/src/features/dashboard/components/RecentMovements.test.tsx`.

### Implementación de User Story 3

- [ ] T033 [US3] Implementar consulta acotada y ordenada de movimientos en `backend/src/modules/dashboard/dashboard.repository.ts`; incluir activo, tipo, fecha y responsable conforme a `data-model.md` (`InventoryMovement.itemId`, `InventoryMovement.type`, `InventoryMovement.occurredAt`, `InventoryMovement.responsibleUserId`) y aplicar solo el límite/período aprobado en T029.
- [ ] T034 [US3] Implementar el mapeo del resultado de movimientos en `backend/src/modules/dashboard/dashboard.service.ts`, sin ocultar fallos como lista vacía y conservando activo, tipo, fecha y responsable de `data-model.md` (`InventoryMovement.itemId`, `InventoryMovement.type`, `InventoryMovement.occurredAt`, `InventoryMovement.responsibleUserId`, `InternalUser.id`, `InternalUser.displayName`).
- [ ] T035 [US3] Exponer `GET /api/dashboard/recent-movements` con los parámetros acordados en `backend/src/modules/dashboard/dashboard.controller.ts` y `backend/src/modules/dashboard/dashboard.routes.ts`, según `specs/001-dashboard-principal/contracts/dashboard-api.md`.
- [ ] T036 [US3] Implementar la lista de movimientos, tipos visualmente distinguibles y estado vacío/error en `frontend/src/features/dashboard/components/RecentMovements.tsx`; integrarla en `frontend/src/features/dashboard/pages/DashboardPage.tsx`.

**Checkpoint**: los movimientos muestran trazabilidad y no dependen de datos estáticos ni de procesos de asignación.

---

## Phase 6: User Story 4 - Iniciar una acción o navegar a un módulo (Prioridad: P2)

**Meta**: habilitar accesos rápidos y navegación a módulos existentes sin implementar sus procesos.

**Prueba independiente**: los usuarios internos autorizados ven activos todos los accesos y llegan a sus destinos; los no autorizados no acceden al dashboard; las acciones no completan procesos externos.

### Decisión de destinos previa a la implementación

- [ ] T037 [US4] Confirmar las rutas existentes de asignación, escaneo, ingreso y destinos de alertas/movimientos; documentar los destinos aprobados en `specs/001-dashboard-principal/plan.md` antes de enlazarlos.

### Pruebas de User Story 4
- [ ] T038 [P] [US4] Probar que todos los accesos rápidos están activos para el usuario autorizado y enlazan a los destinos aprobados en `frontend/src/features/dashboard/components/QuickActions.test.tsx`.
- [ ] T039 [P] [US4] Probar que las rutas del dashboard y sus recursos deniegan solicitudes sin autorización interna en `backend/tests/integration/modules/dashboard/dashboard.authorization.test.ts`.

### Implementación de User Story 4

- [ ] T040 [US4] Implementar el mapa de destinos aprobado y las acciones para asignación, escaneo e ingreso en `frontend/src/features/dashboard/services/dashboardNavigation.ts` y `frontend/src/features/dashboard/components/QuickActions.tsx`; enlazar a puntos de inicio sin crear ni completar esos procesos.
- [ ] T041 [US4] Añadir navegación desde alertas y movimientos hacia sus módulos correspondientes en `frontend/src/features/dashboard/components/AlertCenter.tsx` y `frontend/src/features/dashboard/components/RecentMovements.tsx`, manteniendo los destinos definidos en T037.
- [ ] T042 [US4] Integrar las acciones rápidas y los estados de autorización en `frontend/src/features/dashboard/pages/DashboardPage.tsx`, comprobando que solo usuarios autorizados llegan a la página.

**Checkpoint**: el dashboard ofrece los destinos aprobados, pero no implementa ni ejecuta los flujos externos.

---

## Phase 7: Polish y validación transversal

**Propósito**: comprobar los criterios de aceptación y mantener la documentación alineada sin ampliar el alcance.

- [ ] T043 Ejecutar las suites Vitest y Supertest, corregir fallos de aceptación y validar los comandos reales en `specs/001-dashboard-principal/quickstart.md`.
- [ ] T044 Comparar distribución, colores, estados vacíos/errores y ausencia de datos de muestra con el mockup de la página 5; registrar los resultados en `specs/001-dashboard-principal/quickstart.md`.
- [ ] T045 Revisar que ninguna pantalla o endpoint del dashboard modifique datos ni implemente inventario, garantías, reparaciones, ingresos, escaneo o asignaciones completas; actualizar las exclusiones en `specs/001-dashboard-principal/plan.md` si la revisión encuentra desviaciones.
- [ ] T046 Registrar en `specs/001-dashboard-principal/plan.md` los volúmenes y SLO solo si fueron aprobados; si siguen pendientes, conservarlos explícitamente sin inventar umbrales.

## Dependencias y orden de ejecución

### Dependencias entre fases

- **Setup (Fase 1)**: T001 precede a la creación de manifiestos; T002 y T003 pueden realizarse en paralelo después de T001. T004 depende de T002 y T005 depende de T003.
- **Foundational (Fase 2)**: depende de Setup y bloquea historias. T008 requiere la resolución de mapeos de T006; T009 depende de T008 y de la aprobación de migración; T010 requiere la decisión de identidad de T007; T011 integra la infraestructura; T012 requiere el modelo y entorno de prueba.
- **US1 (Fase 3)**: depende de la infraestructura fundacional; es el incremento MVP.
- **US2 (Fase 4)**: depende del modelo y mapeos fundacionales; la prioridad/semántica temporal de T021 debe resolverse antes de implementar las reglas. Las tareas de integración de página usan la base de US1.
- **US3 (Fase 5)**: depende de la base de consultas y página de US1/US2; T029 debe cerrarse antes de fijar límites o períodos.
- **US4 (Fase 6)**: depende de destinos aprobados en T037 y de los componentes de alertas/movimientos de historias anteriores.
- **Polish (Fase 7)**: depende de las historias que se vayan a entregar.

### Dependencias de historias de usuario

- **US1 (P1)**: después de Foundational; no depende de otra historia y es MVP.
- **US2 (P1)**: después de US1 en esta implementación porque comparte el servicio, repositorio, router y página del dashboard; requiere resolver T021.
- **US3 (P2)**: después de US2 para evitar conflictos en los archivos compartidos del backend y `DashboardPage`; requiere resolver T029.
- **US4 (P2)**: después de US2 y US3 porque conecta accesos y destinos con sus componentes.

### Oportunidades de paralelización

- T002/T003; T004/T005, una vez cumplidas sus respectivas dependencias.
- Las pruebas unitarias, de endpoint y de interfaz de cada historia usan archivos separados y pueden prepararse en paralelo después de acordar las reglas de esa historia.
- En US1, la consulta del repositorio y el cliente de API pueden desarrollarse en paralelo después de definir el contrato; la integración depende de ambos.
- Evitar desarrollo paralelo sobre `dashboard.service.ts`, `dashboard.repository.ts`, `dashboard.routes.ts` y `DashboardPage.tsx`, que son compartidos entre historias.

## Ejemplos de trabajo en paralelo

### Setup

```text
T002 frontend/package.json
T003 backend/package.json
```

### Pruebas de User Story 1

```text
T013 backend/tests/unit/modules/dashboard/dashboard.service.test.ts
T014 backend/tests/integration/modules/dashboard/indicators.test.ts
T015 frontend/src/features/dashboard/components/IndicatorCards.test.tsx
```

### Pruebas de User Story 2

```text
T022 backend/tests/unit/modules/dashboard/dashboard.alerts.test.ts
T023 backend/tests/integration/modules/dashboard/alerts.test.ts
T024 frontend/src/features/dashboard/components/AlertCenter.test.tsx
```

### Pruebas de User Story 3

```text
T030 backend/tests/unit/modules/dashboard/dashboard.movements.test.ts
T031 backend/tests/integration/modules/dashboard/recentMovements.test.ts
T032 frontend/src/features/dashboard/components/RecentMovements.test.tsx
```

### Pruebas de User Story 4

```text
T038 frontend/src/features/dashboard/components/QuickActions.test.tsx
T039 backend/tests/integration/modules/dashboard/dashboard.authorization.test.ts
```

## Estrategia de implementación

### MVP

1. Completar Setup y Foundational, incluida la identidad compartida del activo, el acceso interno y el mapeo de datos.
2. Completar US1 y validar independientemente los cuatro indicadores, estados vacíos y errores.
3. Continuar con alertas (US2), movimientos (US3) y navegación (US4), cerrando sus decisiones pendientes antes de fijar los comportamientos afectados.

### Entrega incremental

Cada historia se valida con sus fixtures y endpoints propios. El MVP no contiene datos de mockup como valores operativos. Las historias posteriores agregan alertas, trazabilidad de movimientos y navegación sin introducir procesos de otros módulos.

## Notas

- Cada tarea es un checkbox con ID secuencial; `[P]` aparece únicamente cuando los archivos y dependencias permiten paralelizar.
- Las historias usan etiquetas `[US1]`–`[US4]` de acuerdo con `spec.md`.
- Los campos con restricciones se vinculan expresamente con su entidad/campo en `data-model.md`.
- Las tareas de decisión requieren confirmación del responsable de producto/sistema; no autorizan inventar valores o estados.
- No se crea una tarea para implementar módulos completos de inventario, garantías, reparación, ingresos, escaneo o asignaciones.
