# Modelo de datos: Dashboard principal

## Propósito y límites

Este es un modelo conceptual para las consultas del dashboard y para reutilizar la identidad de activos en futuras asignaciones. No es un esquema Prisma ni una migración. El dashboard lee datos existentes; los módulos de inventario, garantías, reparaciones/entregas, movimientos y usuarios son propietarios de sus registros y quedan fuera de la implementación de esta funcionalidad.

Los equipos y repuestos deben conservar tanto número de serie como ID interno, conforme a la aclaración de la especificación de asignaciones. Los datos importados desde Excel deben limpiarse antes de considerarse fuente válida.

## Entidades y relaciones

| Entidad | Atributos o datos relevantes | Relaciones y uso |
|---|---|---|
| **InventoryItem (activo inventariable)** | `internalId`; `serialNumber`; `kind`; `typeId`; identificación descriptiva necesaria para la lista. | Registro común para equipos, periféricos y repuestos. `internalId` y `serialNumber` son obligatorios y únicos tras limpiar los datos. Futuras asignaciones referencian este registro en vez de crear otra identidad del equipo. |
| **InventoryType (tipo de inventario)** | `id`; `name`; clasificación `kind` para distinguir equipo/periférico de repuesto. | Un activo pertenece a su clasificación. Para alertas de stock, se agregan unidades por cada tipo de repuesto, sin usar el total global. El catálogo de tipos permite representar una categoría registrada con cero unidades. |
| **InventoryStatus (estado fuente)** | `itemId`; `status` o condición fuente que determina si un equipo está en bodega y si una unidad de repuesto cuenta como existencia disponible. | Alimenta los indicadores de equipos disponibles y repuestos, además de la alerta por tipo. El mapeo de estados existentes a “en bodega” y “disponible” debe confirmarse antes de implementar. |
| **WarrantyRecord (garantía)** | `itemId`; fechas/datos de vigencia (`validFrom`, `validUntil`) que exponga el módulo fuente. | Alimenta el conteo de equipos en garantía y alertas cuya fecha de vencimiento cae dentro de los cinco días previos, incluido el quinto. El dashboard no crea ni modifica garantías. |
| **ReadyForReturnRecord (estado de reparación/entrega)** | `itemId`; `status` fuente que representa “arreglado y listo para volver”. | Alimenta el conteo de entregas pendientes y genera una alerta por cada equipo que cumpla esa condición. Es una proyección de lectura; el proceso de mantenimiento o devolución no forma parte del dashboard. |
| **InventoryMovement (movimiento)** | `itemId`; `type`; `occurredAt`; `responsibleUserId`. | Cada movimiento mostrado referencia el activo y al responsable. La interfaz ordena por fecha descendente; cantidad máxima y período exacto siguen pendientes. |
| **InternalUser (usuario interno)** | `id`; `displayName`; datos de identidad expuestos por el sistema de autenticación vigente. | Aporta el responsable de movimientos y determina si la sesión tiene autorización para acceder al dashboard. Roles y proveedor de identidad no se remodelan en esta funcionalidad. |
| **SparePartStock (proyección por tipo)** | `typeId`; `availableUnits`. | Conteo calculado de unidades disponibles para un tipo registrado. `availableUnits` es un entero no negativo e incluye cero cuando el tipo existe sin unidades disponibles. No se persiste como inventario separado. |
| **DashboardIndicator (proyección)** | `availableEquipment`; `sparePartUnitsInStock`; `activeWarranties`; `pendingDeliveries`. | Objeto de respuesta calculado al consultar, no tabla persistida. Son conteos no negativos; conteos sin registros son cero. |
| **DashboardAlert (proyección)** | `type` (`LOW_STOCK`, `WARRANTY_EXPIRING`, `PENDING_DELIVERY`); `summary`; `relatedRecordId`; `availableUnits` para stock; `priority` según política pendiente. | Objeto derivado de datos fuente; no se persiste. Un error consultando la fuente genera error en el recurso de alertas, no una lista vacía. |

Los nombres en formato `Entidad.campo` son identificadores conceptuales para mantener trazabilidad entre requisitos, tareas y el futuro esquema Prisma. No fijan tipos SQL, nulabilidad, claves técnicas ni nombres de tablas fuente.

## Reglas de derivación

1. **Equipos disponibles**: contar los equipos cuyo estado fuente corresponda a “en bodega”. La definición de clases de activo incluidas y el mapeo del estado fuente deben aprobarse con los responsables del inventario.
2. **Repuestos en stock**: expresar el indicador en unidades registradas que correspondan a existencias; confirmar el mapeo a disponibilidad de inventario.
3. **Stock bajo**: enumerar cada tipo de repuesto registrado y obtener `SparePartStock.availableUnits`. Generar alerta para cada tipo con `availableUnits <= 3`; no sumar existencias de tipos diferentes. Un tipo registrado sin unidades debe producir el conteo cero y evaluarse con el umbral; el tipo inexistente no tiene registro que alertar.
4. **Garantías activas**: contar equipos cuya garantía fuente se encuentre vigente. Para alerta, incluir vencimientos dentro de los cinco días previos, inclusive el quinto día. La zona horaria y semántica calendario/hora deben definirse antes de codificar la comparación.
5. **Entregas pendientes**: contar y alertar equipos que el registro fuente identifique como arreglados y listos para volver. No deducirlo de otros estados no acordados.
6. **Movimientos**: cada elemento incluye activo, tipo, fecha y responsable; ordenar del más reciente al más antiguo. No fijar cantidad ni período hasta decisión de producto.
7. **Errores y datos vacíos**: un conteo válido sin coincidencias vale cero; una lista sin coincidencias vale vacía; un fallo de consulta se representa como error para esa sección.
8. **Alertas y prioridad**: las categorías de alerta están definidas, pero niveles de prioridad y su asignación no. No derivar severidades hasta aprobar una regla.

## Relaciones conceptuales

```text
InventoryType 1 ── * InventoryItem
InventoryItem 1 ── * InventoryMovement
InventoryItem 1 ── * WarrantyRecord (cardinalidad real por confirmar en el módulo fuente)
InventoryItem 1 ── * ReadyForReturnRecord (cardinalidad real por confirmar en el módulo fuente)
InternalUser 1 ── * InventoryMovement (como responsable)
```

La cardinalidad de garantías y registros de reparación se muestra como posibilidad conceptual; el modelo fuente determinará si existe una o varias filas por activo. No se deduce una regla de unicidad que no esté especificada.

## Validaciones e integridad

- Mantener `InventoryItem.internalId` y `InventoryItem.serialNumber` como identificadores consultables y únicos al normalizar los datos.
- La categoría de repuesto debe ser identificable para agrupar existencias individualmente.
- Los conteos y agrupaciones deben ejecutarse sobre datos fuente vigentes; no cachear valores estáticos del mockup.
- Para pruebas, usar fixtures aislados que incluyan tipos con 0, 2, 3 y 4 unidades disponibles, más tipos independientes para detectar sumas globales incorrectas.
- Las restricciones concretas de unicidad, nulos y tipos de dato se definirán al reconciliar este modelo con el esquema fuente y la futura funcionalidad de asignaciones.

## Dependencias externas al dashboard

- **Inventario**: identidad del activo, clasificación, ubicación y disponibilidad.
- **Garantías**: datos de vigencia y vencimiento.
- **Reparación/entrega**: estado “arreglado y listo para volver”.
- **Movimientos**: tipo, activo, fecha y técnico responsable.
- **Identidad/autorización**: usuario interno autorizado.

Para validar el dashboard aisladamente, las pruebas usan registros sintéticos con esos campos conceptuales; no se crean módulos de inventario, garantías, reparación, entregas ni usuarios.
