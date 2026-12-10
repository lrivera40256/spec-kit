# Especificación de funcionalidad: Dashboard principal

**Feature Branch**: `001-dashboard-principal`

**Created**: 2026-12-7

**Status**: Draft

**Input**: User description: Dashboard principal para consultar indicadores, alertas y movimientos de inventario, e iniciar accesos rápidos con navegación según permisos.

## Clarifications

### Session 2026-12-7

- Q: ¿Cómo debe calcularse la alerta de stock bajo por tipo de repuesto? → A: Calcularla independientemente para cada tipo de repuesto; activarla cuando sus existencias disponibles sean iguales o inferiores a tres unidades y dejar de mostrarla como activa cuando superen tres unidades.
- Q: ¿Se mantienen los cuatro indicadores originales del dashboard? → A: Sí: equipos disponibles, repuestos en stock, garantías activas y entregas pendientes.
- Q: ¿Qué condiciones representan los indicadores de equipos disponibles, garantías activas y entregas pendientes? → A: Equipos disponibles son los que están en bodega; garantías activas son equipos que están en garantía; entregas pendientes son equipos arreglados y listos para volver.
- Q: ¿Qué permisos deben estar activos en el dashboard por ahora? → A: De momento, todos los accesos deben estar activos para los usuarios internos autorizados.
- Q: ¿Debe existir una alerta independiente para entregas pendientes y qué condición la activa? → A: Sí; se activa cuando un equipo está arreglado y listo para volver.

## Escenarios de usuario y pruebas *(obligatorio)*

### Historia de usuario 1 - Consultar el estado general del inventario (Prioridad: P1)

Como técnico de bodega y soporte o líder de TIVIT/CHEC, quiero consultar de un vistazo los indicadores del inventario para conocer su estado operativo.

**Por qué esta prioridad**: Es el propósito principal del dashboard y permite detectar el estado general sin consultar manualmente varios registros.

**Prueba independiente**: Cargar registros de referencia con definiciones aprobadas, abrir el dashboard y comparar cada indicador con el resultado esperado; repetir sin registros.

**Escenarios de aceptación**:

1. **Dado** un usuario interno autorizado y registros que cumplen las definiciones aprobadas, **cuando** abre el dashboard, **entonces** ve los indicadores de equipos disponibles, repuestos en stock, garantías activas y entregas pendientes con valores derivados de esos registros.
2. **Dado** que no existen registros para un indicador, **cuando** se consulta el dashboard, **entonces** el indicador representa el valor vacío correspondiente (cero para un conteo) y no un valor de ejemplo del mockup.
3. **Dado** que falla la consulta de un indicador, **cuando** carga el dashboard, **entonces** se informa el error para ese indicador y no se presenta un dato de ejemplo o un cero como si fuera un resultado consultado.

### Historia de usuario 2 - Revisar alertas operativas (Prioridad: P1)

Como técnico de bodega y soporte o líder de TIVIT/CHEC, quiero ver alertas relevantes para identificar stock crítico, garantías próximas a vencer y entregas pendientes.

**Por qué esta prioridad**: Las alertas destacan asuntos que requieren atención y son una de las funciones centrales del mockup final.

**Prueba independiente**: Proporcionar registros que cumplan y que no cumplan las reglas de alerta aprobadas, y comprobar la lista, su identificación visual y el estado vacío.

**Escenarios de aceptación**:

1. **Dado** que existen registros que cumplen las reglas aprobadas para una alerta, **cuando** se consulta el centro de alertas, **entonces** se muestra la alerta con su tipo identificable y un resumen del registro relacionado.
2. **Dado** que ningún registro cumple las reglas de alerta, **cuando** se consulta el centro de alertas, **entonces** se informa claramente que no hay alertas y no se muestran ejemplos del mockup.
3. **Dado** que falla la consulta de alertas, **cuando** carga el dashboard, **entonces** el centro de alertas presenta un estado de error distinto del estado sin alertas.
4. **Dado** un tipo de repuesto con exactamente tres unidades disponibles, **cuando** se evalúan las alertas, **entonces** aparece una alerta activa para ese tipo.
5. **Dado** varios tipos de repuesto con existencias distintas, **cuando** se evalúan las alertas, **entonces** cada tipo se compara individualmente con el límite de tres y no se usa el total agregado de repuestos.
6. **Dado** un tipo de repuesto cuya alerta estaba activa y cuyas existencias disponibles superan tres unidades, **cuando** se actualizan las alertas, **entonces** deja de aparecer como alerta activa.
7. **Dado** un equipo arreglado y listo para volver, **cuando** se consulta el centro de alertas, **entonces** aparece como entrega pendiente; equipos que no cumplen esa condición no generan esa alerta.

### Historia de usuario 3 - Consultar movimientos recientes (Prioridad: P2)

Como técnico de bodega y soporte o líder de TIVIT/CHEC, quiero consultar los movimientos recientes para seguir la actividad del inventario.

**Por qué esta prioridad**: La consulta facilita la trazabilidad diaria, después de la lectura del resumen y de las alertas.

**Prueba independiente**: Cargar movimientos de distintos tipos y comprobar que el dashboard identifica el activo, el tipo de movimiento, la fecha y el responsable; repetir sin movimientos.

**Escenarios de aceptación**:

1. **Dado** que existen movimientos registrados, **cuando** se consulta la sección de movimientos recientes, **entonces** se muestran movimientos reales identificables por activo, tipo, fecha y responsable, con una distinción visual entre tipos.
2. **Dado** que no hay movimientos registrados, **cuando** se consulta la sección, **entonces** se informa claramente que no hay movimientos recientes y no se muestran ejemplos del mockup.
3. **Dado** que falla la consulta de movimientos, **cuando** carga el dashboard, **entonces** la sección presenta un estado de error distinto del estado vacío.

### Historia de usuario 4 - Iniciar una acción o navegar a un módulo (Prioridad: P2)

Como usuario interno autorizado, quiero iniciar desde el dashboard una asignación, el escaneo de un activo o el registro de un ingreso, y navegar a los módulos permitidos para reducir pasos en mi trabajo.

**Por qué esta prioridad**: Los accesos directos apoyan la operación diaria, pero no reemplazan los procesos completos fuera del alcance de esta funcionalidad.

**Prueba independiente**: Como usuario interno autorizado, activar cada acceso rápido y comprobar su destino; repetir el acceso al dashboard como usuario no autorizado.

**Escenarios de aceptación**:

1. **Dado** un usuario interno autorizado, **cuando** activa cualquiera de los accesos rápidos, **entonces** se le dirige al punto de inicio correspondiente, sin ejecutar ni completar el proceso fuera del dashboard.
2. **Dado** un usuario no autorizado, **cuando** intenta acceder al dashboard, **entonces** se le deniega el acceso.
3. **Dado** un usuario interno autorizado y un acceso desde una alerta o movimiento a su módulo relacionado, **cuando** lo activa, **entonces** se le dirige al módulo correspondiente.

### Casos límite

- Hay activos registrados, pero no existen garantías, entregas pendientes, alertas o movimientos.
- Una o más consultas fallan mientras otras se completan correctamente; la sección con error no debe confundirse con una sección sin resultados.
- Los datos cambian entre dos consultas consecutivas; los indicadores y listas deben reflejar los registros consultados y no valores guardados en el mockup.
- Un tipo de repuesto tiene exactamente tres unidades disponibles; debe generar alerta, mientras que uno con más de tres no debe conservarla como activa.
- El total agregado de existencias es superior a tres, pero uno o más tipos individuales tienen tres unidades o menos; la evaluación debe realizarse por tipo.
- Un tipo de repuesto pasa de tres unidades o menos a más de tres; su alerta deja de estar activa.
- Un equipo está arreglado y listo para volver; genera alerta de entrega pendiente mientras cumpla esa condición.
- Un usuario tiene permiso para algunos accesos directos, pero no para otros.
- Un mismo activo está asociado a más de un registro operativo; cada alerta o movimiento debe conservar el tipo y el contexto del registro que representa.

## Requisitos *(obligatorio)*

### Requisitos funcionales

- **FR-001**: El sistema MUST permitir el acceso al dashboard únicamente a usuarios internos autorizados.
- **FR-002**: El dashboard MUST mostrar indicadores de equipos disponibles, repuestos en stock, garantías activas y entregas pendientes a partir de los registros consultados en el sistema.
- **FR-003**: El dashboard MUST conservar los cuatro indicadores originales: equipos disponibles, repuestos en stock, garantías activas y entregas pendientes. Para estos indicadores, se consideran disponibles los equipos en bodega, activos los equipos que están en garantía y pendientes de entrega los equipos arreglados y listos para volver. El stock de repuestos se expresa en unidades.
- **FR-004**: El dashboard MUST obtener sus valores de registros del sistema y MUST NOT usar los números, fechas, personas ni registros de ejemplo del mockup como datos operativos.
- **FR-005**: El centro de alertas MUST contemplar stock bajo, garantías próximas a vencer y entregas pendientes a partir de los registros del sistema. La alerta de stock MUST calcularse por cada tipo de repuesto de forma independiente y estar activa cuando sus existencias disponibles sean iguales o inferiores a tres unidades; cuando superen tres unidades, MUST dejar de aparecer como activa. La alerta de garantía cubre los cinco días previos al vencimiento, incluido el quinto día. La alerta de entrega MUST activarse cuando un equipo está arreglado y listo para volver.
- **FR-006**: Cada alerta MUST identificarse por tipo y prioridad con una presentación visual distinguible, e incluir un resumen del registro asociado cuando exista.
- **FR-007**: Si no hay alertas que cumplan las reglas aprobadas, el centro de alertas MUST presentar un estado vacío comprensible y no mostrar ejemplos del mockup.
- **FR-008**: El dashboard MUST mostrar los movimientos recientes registrados, identificando el activo, tipo de movimiento, fecha y responsable conforme a la trazabilidad exigida por el proyecto.
- **FR-009**: Los distintos tipos de movimientos MUST tener una identificación visual distinguible, conforme a la referencia visual aprobada.
- **FR-010**: Si no hay movimientos registrados, la sección MUST presentar un estado vacío comprensible y no mostrar ejemplos del mockup.
- **FR-011**: El dashboard MUST ofrecer accesos rápidos para iniciar una asignación de equipo, escanear un activo y registrar un ingreso.
- **FR-012**: El dashboard MUST permitir navegar desde sus elementos a los módulos o puntos de inicio correspondientes, sin implementar los procesos completos de asignaciones, escaneo, ingresos, mantenimiento o garantías.
- **FR-013**: El sistema MUST limitar el dashboard a usuarios internos autorizados. Por ahora, todos los accesos rápidos y destinos de navegación del dashboard deben estar activos para esos usuarios.
- **FR-014**: Si no existen registros para un indicador de conteo, el dashboard MUST mostrar el resultado correspondiente a cero; las listas sin registros MUST mostrar su estado vacío.
- **FR-015**: Si una consulta falla, el dashboard MUST comunicar el error en la sección afectada y MUST NOT presentarlo como un resultado vacío ni sustituirlo por datos estáticos del mockup.
- **FR-016**: La composición visual del dashboard MUST seguir como referencia el mockup final “Dashboard principal”, ubicado en la página 5 del primer avance. Los datos de muestra del mockup son exclusivamente visuales.
- **FR-017**: El alcance MUST limitarse a la presentación de información, sus consultas y la navegación iniciada desde el dashboard; no incluye completar los procesos de asignación, mantenimiento, garantías, ingreso o escaneo.

### Entidades clave

Estas entidades son conceptos relevantes para las consultas del dashboard; esta especificación no define un modelo de datos:

- **Activo de inventario**: equipo, repuesto o periférico cuyos registros alimentan indicadores, alertas y movimientos.
- **Movimiento de inventario**: actividad asociada a un activo, con fecha, responsable y tipo de movimiento.
- **Garantía**: registro relacionado con un activo y consultado para el indicador de garantías activas y las alertas de vencimiento.
- **Entrega**: registro operativo consultado para el indicador y las alertas de entregas pendientes.
- **Alerta**: aviso derivado de un registro y de una regla operativa aprobada, con tipo y prioridad.
- **Usuario, rol y permiso**: contexto utilizado para determinar el acceso al dashboard, los módulos y las acciones rápidas.

## Criterios de éxito *(obligatorio)*

### Resultados medibles

- **SC-001**: En todos los casos de aceptación con datos de referencia, el 100 % de los indicadores coincide con el resultado obtenido al aplicar las definiciones aprobadas a los registros correspondientes.
- **SC-002**: En el 100 % de los casos de prueba de stock, cada tipo de repuesto con existencias disponibles iguales o inferiores a tres tiene una alerta activa, cada tipo con más de tres no la tiene activa y el cálculo no depende del total agregado de repuestos.
- **SC-003**: En las pruebas sin alertas, movimientos o registros para un indicador, cada sección presenta su estado vacío o cero correspondiente y no muestra datos de ejemplo del mockup.
- **SC-004**: En el 100 % de los casos de fallo de consulta, el dashboard identifica la sección afectada como error y no presenta el error como cero, estado vacío ni dato de ejemplo.
- **SC-005**: En el 100 % de las pruebas de navegación, un usuario interno autorizado puede usar todos los accesos del dashboard y llega al punto de inicio previsto; un usuario no autorizado no puede acceder al dashboard.
- **SC-006**: En el 100 % de los movimientos y alertas mostrados en pruebas, el tipo puede distinguirse visualmente y los movimientos muestran activo, fecha y responsable.
- **SC-007**: En el 100 % de las pruebas, los equipos arreglados y listos para volver aparecen como entregas pendientes y los equipos que no cumplen esa condición no generan una alerta de entrega pendiente.

## Supuestos

- El dashboard consulta registros del sistema y no modifica por sí mismo el inventario.
- Se mantienen los cuatro indicadores originales. Los equipos en bodega cuentan como disponibles, los equipos en garantía como garantías activas y los equipos arreglados y listos para volver como entregas pendientes.
- El stock de repuestos se expresa en unidades. El umbral confirmado es de tres unidades por tipo: la alerta está activa con existencias disponibles iguales o inferiores a tres y deja de estarlo cuando superan tres.
- La alerta de garantía cubre los 5 días previos al vencimiento e incluye el quinto día.
- Por ahora, todos los accesos del dashboard están activos para usuarios internos autorizados.
- Si falla la consulta de una sección, se muestra el error en esa sección y se conservan los resultados de otras secciones cuyas consultas sí concluyeron; esto no debe hacer que los resultados parezcan más completos de lo que son.
- Los movimientos se presentan del más reciente al más antiguo. La cantidad visible y el período exacto de “recientes” no están definidos; el número de elementos del mockup es una referencia visual, no una regla.
- Los accesos rápidos conducen al inicio del flujo correspondiente; su ejecución y finalización quedan fuera de esta especificación.
- La referencia visual es el mockup final de dashboard de [Avance1Proy_JLL.pdf](../../../../Avance1/Avance1Proy_JLL.pdf#page=5), titulado “Dashboard principal”. Los números, fechas, nombres y movimientos de esa imagen no son datos reales ni valores predeterminados.
