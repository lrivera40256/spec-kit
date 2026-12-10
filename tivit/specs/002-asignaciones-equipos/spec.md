# Especificación de funcionalidad: Gestión de asignaciones de equipos

**Feature Branch**: `002-asignaciones-equipos`

**Created**: 2026-12-7

**Status**: Draft

**Input**: User description: Consulta de asignaciones existentes y registro trazable de entrega de equipos de cómputo a colaboradores.

## Clarifications

### Session 2026-12-7

- Q: ¿Qué tipos de activos pueden prestarse o asignarse a los colaboradores? → A: Equipos de escritorio, portátiles, tablets, monitores y accesorios como cargadores.
- Q: ¿Qué identificadores tiene cada equipo o repuesto? → A: Número de serie e ID interno.
- Q: ¿Qué identificadores puede usar el técnico para localizar un equipo durante la asignación? → A: Puede buscarlo por número de serie o por ID interno.

## Escenarios de usuario y pruebas *(obligatorio)*

### Historia de usuario 1 - Consultar asignaciones existentes (Prioridad: P1)

Como técnico de bodega y soporte, quiero consultar y filtrar las asignaciones existentes para identificar quién tiene cada equipo y cuál es su estado.

**Por qué esta prioridad**: La consulta aporta visibilidad diaria y es la pantalla de entrada al proceso de asignación.

**Prueba independiente**: Cargar asignaciones de referencia y comparar el listado, sus indicadores, búsquedas y filtros con los registros correspondientes.

**Escenarios de aceptación**:

1. **Dado** que hay asignaciones registradas, **cuando** el técnico abre la vista principal, **entonces** ve el equipo, el colaborador asociado y el estado de cada asignación.
2. **Dado** que hay asignaciones de distintos estados, **cuando** el técnico aplica una búsqueda o filtro, **entonces** el listado presenta únicamente las asignaciones que coinciden y los indicadores se basan en registros reales.
3. **Dado** que no hay asignaciones coincidentes, **cuando** el técnico consulta o filtra, **entonces** ve un estado sin resultados, no datos de ejemplo del mockup.
4. **Dado** que ocurre un error al consultar las asignaciones, **cuando** se carga la vista, **entonces** el sistema informa el error sin presentarlo como un listado vacío válido.

### Historia de usuario 2 - Identificar al colaborador receptor (Prioridad: P1)

Como técnico de bodega y soporte, quiero buscar al colaborador por su documento de identificación y revisar su información para asociar la entrega con la persona correcta.

**Por qué esta prioridad**: La identidad correcta del receptor es necesaria para mantener la integridad y trazabilidad de la asignación.

**Prueba independiente**: Buscar un colaborador existente y otro inexistente, comprobar la información presentada y verificar si se permite avanzar.

**Escenarios de aceptación**:

1. **Dado** un documento asociado a un colaborador válido, **cuando** el técnico lo busca, **entonces** ve la información disponible del colaborador y puede continuar.
2. **Dado** un documento sin colaborador válido asociado, **cuando** el técnico realiza la búsqueda, **entonces** se informa que no hay un colaborador válido y no se puede continuar con la asignación.
3. **Dado** que la consulta del colaborador falla, **cuando** el técnico busca por documento, **entonces** se informa el error y no se trata como un colaborador inexistente.
4. **Dado** que se ha encontrado al colaborador, **cuando** el técnico continúa el proceso, **entonces** el colaborador es únicamente el receptor de la entrega y no necesita acceder directamente al sistema.

### Historia de usuario 3 - Seleccionar y verificar el equipo (Prioridad: P1)

Como técnico de bodega y soporte, quiero buscar un equipo por número de serie o ID interno, revisar su información y registrar su estado físico para confirmar que puede asignarse.

**Por qué esta prioridad**: La disponibilidad del activo debe verificarse antes de asociarlo con un colaborador para evitar asignaciones contradictorias.

**Prueba independiente**: Buscar un equipo disponible tanto por su número de serie como por su ID interno, y comprobar que el mismo registro puede identificarse con cualquiera de los dos. Repetir con equipos ya asignados, no disponibles e inexistentes.

**Escenarios de aceptación**:

1. **Dado** el número de serie de un equipo existente y disponible, **cuando** el técnico lo consulta, **entonces** ve la información del equipo y puede registrar su estado físico.
2. **Dado** el ID interno de un equipo existente y disponible, **cuando** el técnico lo consulta, **entonces** ve el mismo registro de equipo y puede registrar su estado físico.
3. **Dado** un número de serie o ID interno sin coincidencia, **cuando** el técnico lo consulta, **entonces** se informa que no se encontró el equipo y no se puede continuar.
4. **Dado** un equipo ya asignado o no disponible, **cuando** el técnico intenta seleccionarlo, **entonces** el sistema impide continuar con su asignación, independientemente del identificador usado.
5. **Dado** que el número de serie o ID interno coincide con registros de inventario duplicados o inconsistentes, **cuando** el técnico realiza la búsqueda, **entonces** el sistema no selecciona automáticamente un equipo ni permite continuar sin identificar un único registro.
6. **Dado** que un equipo se asignó a otra operación mientras el formulario estaba abierto, **cuando** el técnico confirma la asignación, **entonces** la disponibilidad se vuelve a validar y no se registra una asignación contradictoria.

### Historia de usuario 4 - Registrar y confirmar la entrega (Prioridad: P1)

Como técnico de bodega y soporte, quiero completar los detalles de entrega y confirmar la asignación para dejar registrada la relación entre el equipo, el colaborador y el responsable de la operación.

**Por qué esta prioridad**: Este flujo concreta la entrega y genera los registros necesarios para actualizar inventario y conservar el historial.

**Prueba independiente**: Completar los pasos con colaborador y equipo válidos, confirmar y comprobar la asignación, disponibilidad, movimiento y acta resultantes.

**Escenarios de aceptación**:

1. **Dado** un colaborador válido, un equipo disponible y los datos requeridos completos, **cuando** el técnico confirma, **entonces** el sistema asocia equipo y colaborador, registra al técnico responsable, actualiza la disponibilidad y añade el movimiento al historial.
2. **Dado** que falta información obligatoria, **cuando** el técnico intenta continuar o confirmar, **entonces** se identifica lo que falta y no se registra la asignación.
3. **Dado** que el técnico vuelve a un paso anterior, **cuando** regresa a los pasos siguientes, **entonces** se conserva la información ya diligenciada.
4. **Dado** que el técnico cancela el proceso antes de confirmar, **cuando** abandona el flujo, **entonces** no se crea una asignación ni se modifica la disponibilidad del equipo.
5. **Dado** que ocurre un error al registrar la asignación o generar el acta, **cuando** el sistema procesa la confirmación, **entonces** informa el error y no deja una asignación parcial ni una actualización contradictoria del inventario.
6. **Dado** que la asignación se registra correctamente, **cuando** termina la confirmación, **entonces** se genera el acta de entrega asociada a esa asignación.

### Casos límite

- El documento de identificación no corresponde a ningún colaborador o encuentra más de un registro.
- La consulta de colaborador o equipo falla y no debe confundirse con un resultado inexistente.
- El número de serie o el ID interno está vacío, es incorrecto o no encuentra un registro de inventario.
- El número de serie y el ID interno del mismo activo deben llevar al mismo registro del equipo.
- Un identificador coincide con registros de inventario duplicados o inconsistentes; no debe seleccionarse un equipo incorrecto.
- La disponibilidad cambia después de seleccionar el equipo y antes de confirmar.
- Falta uno o más datos requeridos en distintos pasos.
- El técnico vuelve varias veces entre pasos o cancela después de haber diligenciado información.
- Se produce un error durante el registro, la actualización de disponibilidad, el historial o la generación del acta.
- Se intenta confirmar dos veces la misma asignación o repetirla después de un error.
- No existen asignaciones o no hay resultados para una búsqueda o filtro.

## Requisitos *(obligatorio)*

### Requisitos funcionales

- **FR-001**: El sistema MUST permitir el acceso a la gestión de asignaciones únicamente a personal interno autorizado; el técnico de bodega y soporte es el actor que registra la entrega.
- **FR-002**: El sistema MUST tratar al colaborador como receptor del equipo, no como usuario directo de la plataforma.
- **FR-003**: La vista principal MUST listar las asignaciones existentes e identificar en cada registro el equipo, el colaborador y el estado de la asignación.
- **FR-004**: La vista principal MUST presentar indicadores de asignaciones basados en los registros reales del sistema, no en cifras del mockup. La referencia visual muestra activos asignados, entregas en proceso y devoluciones pendientes; esta vista no inicia ni procesa devoluciones.
- **FR-005**: El técnico MUST poder buscar asignaciones por colaborador, activo o serial y filtrar el listado por estado, siguiendo la referencia visual aprobada.
- **FR-006**: La vista principal MUST ofrecer acceso al proceso de nueva asignación.
- **FR-007**: El paso de colaborador MUST permitir buscar por documento de identificación y mostrar la información del registro encontrado.
- **FR-008**: El sistema MUST impedir continuar si no encuentra un único colaborador válido para el documento consultado. **[NEEDS CLARIFICATION: ¿Qué condiciones determinan que un colaborador es válido (por ejemplo, registro existente y estado activo) y qué información del colaborador debe mostrarse?]**
- **FR-009**: Los registros de equipos y repuestos del inventario MUST contar con número de serie e ID interno. El paso de equipo MUST permitir buscar un equipo existente usando cualquiera de esos identificadores y mostrar la información del registro encontrado; si la búsqueda no identifica un único equipo, MUST impedir que se seleccione uno automáticamente.
- **FR-010**: El sistema MUST verificar que el equipo esté disponible antes de permitir continuar y volver a verificarlo al confirmar la asignación.
- **FR-011**: El paso de equipo MUST permitir registrar el estado físico. El mockup final presenta las opciones “Nuevo”, “En condiciones”, “Usado” y “Reparado”. **[NEEDS CLARIFICATION: ¿Qué estados del inventario hacen que un equipo esté disponible para asignación y son estas cuatro opciones la lista aprobada de estado físico?]**
- **FR-012**: El sistema MUST impedir continuar si el equipo no existe, ya está asignado o no cumple la regla de disponibilidad aprobada.
- **FR-013**: El paso de entrega MUST permitir registrar la fecha definida para la entrega, seleccionar el lugar, seleccionar los accesorios incluidos y registrar observaciones. **[NEEDS CLARIFICATION: La solicitud pide fecha de entrega, pero el mockup muestra “Fecha de devolución” / “fecha estimada de devolución”. ¿Qué fecha se debe capturar? ¿Cuáles de estos campos son obligatorios y el acta debe capturar la firma del colaborador o solo generarse para su firma fuera del sistema?]**
- **FR-014**: El sistema MUST permitir regresar a los pasos anteriores sin perder los datos diligenciados.
- **FR-015**: Antes de registrar, el sistema MUST validar la información requerida e identificar los campos incompletos sin crear una asignación.
- **FR-016**: Al confirmar una asignación válida, el sistema MUST asociar el equipo con el colaborador y registrar al técnico responsable y los datos de entrega definidos.
- **FR-017**: Al confirmar, el sistema MUST actualizar la disponibilidad del equipo para reflejar que ya no puede asignarse y registrar el movimiento correspondiente en el historial del activo.
- **FR-018**: El sistema MUST generar un acta de entrega asociada a la asignación confirmada.
- **FR-019**: El sistema MUST impedir asignaciones duplicadas o contradictorias y no debe permitir asignar un equipo que ya no esté disponible al momento de confirmar.
- **FR-020**: Si falla el registro de la asignación, el cambio de disponibilidad, el movimiento o la generación del acta, el sistema MUST informar el error y no dejar un resultado parcial o exitoso sin todos los registros requeridos.
- **FR-021**: Si el técnico cancela antes de confirmar, el sistema MUST finalizar el proceso sin crear la asignación ni alterar la disponibilidad del equipo.
- **FR-022**: Esta funcionalidad MUST limitarse a consultar asignaciones y registrar nuevas entregas; no incluye registrar equipos nuevos, procesar devoluciones, mantenimientos ni gestionar garantías.
- **FR-023**: El flujo de nueva asignación MUST conservar los tres pasos de los mockups finales: colaborador, equipo y detalles de la entrega. La búsqueda por cualquiera de los dos identificadores se realiza dentro del paso de equipo y no agrega pasos ni procesos.
- **FR-024**: El flujo MUST permitir asignar equipos de escritorio, portátiles, tablets, monitores y accesorios como cargadores cuando estén registrados en el inventario y disponibles; no debe crear ni registrar equipos o repuestos nuevos.
- **FR-025**: La interfaz MUST seguir como referencia los mockups finales de asignaciones de las páginas 6 y 7 del primer avance y el proceso de asignación descrito en los diagramas del segundo avance. Los datos visibles en los mockups son ilustrativos, no valores iniciales del sistema.

### Entidades clave

Estas entidades son conceptos relevantes para la funcionalidad; esta especificación no define un modelo de datos:

- **Asignación**: asociación registrada entre un equipo, un colaborador receptor y el técnico responsable, con su estado y datos de entrega.
- **Colaborador**: persona interna identificada por su documento, receptora del equipo y sin acceso directo a la plataforma.
- **Equipo asignable**: equipo de escritorio, portátil, tablet, monitor o accesorio como cargador que está registrado en el inventario; dispone de número de serie e ID interno, y conserva información de disponibilidad y estado físico.
- **Repuesto**: elemento registrado en el inventario e identificado por número de serie e ID interno. Esta especificación no incorpora un flujo independiente para asignar repuestos.
- **Detalle de entrega**: fecha aplicable, lugar, accesorios incluidos y observaciones.
- **Técnico responsable**: usuario interno que ejecuta y queda asociado a la operación.
- **Movimiento de inventario**: registro histórico de la asignación asociado al equipo, fecha y responsable.
- **Acta de entrega**: documento generado como constancia de la asignación.

## Criterios de éxito *(obligatorio)*

### Resultados medibles

- **SC-001**: En el 100 % de las pruebas con asignaciones de referencia, el listado, los indicadores y los resultados de búsqueda y filtro coinciden con los registros correspondientes.
- **SC-002**: En el 100 % de las pruebas con colaborador inexistente o no válido, el proceso no permite avanzar al registro de la asignación.
- **SC-003**: En el 100 % de las pruebas con equipo inexistente, no disponible, ya asignado o identificado de forma ambigua, el equipo no queda asociado a una nueva asignación.
- **SC-004**: En el 100 % de las confirmaciones válidas, la asignación queda asociada al colaborador, equipo y técnico; la disponibilidad cambia; existe un movimiento de historial y se genera el acta.
- **SC-005**: En el 100 % de las pruebas de navegación hacia atrás, los datos previamente diligenciados permanecen disponibles al volver a los pasos siguientes.
- **SC-006**: En el 100 % de las pruebas de cancelación o error de registro, no queda una asignación parcial, un cambio contradictorio de disponibilidad ni un movimiento duplicado.
- **SC-007**: En el 100 % de las pruebas con datos vacíos, búsquedas sin coincidencias o errores de consulta, el resultado se distingue correctamente entre estado vacío, no encontrado y error.
- **SC-008**: En el 100 % de las pruebas de búsqueda, un equipo existente y disponible puede localizarse tanto por su número de serie como por su ID interno, y ambos identificadores conducen al mismo registro.

## Supuestos

- El colaborador y el equipo deben existir previamente como registros consultables; esta funcionalidad no registra colaboradores ni equipos nuevos.
- Los equipos y repuestos registrados cuentan con número de serie e ID interno; en el paso de equipo, el técnico puede localizar el equipo usando cualquiera de esos identificadores.
- El técnico autorizado realiza el proceso dentro del sistema; el colaborador recibe el equipo y el acta, pero no inicia sesión ni opera la plataforma.
- Los indicadores y estados se basan en asignaciones registradas. Las cantidades, fechas, personas, seriales y demás datos de los mockups son ejemplos visuales.
- Los nombres de indicadores de la lista (“Activos asignados”, “En proceso de entrega” y “Devolución pendiente”) se toman del mockup. Consultar esos estados no incluye ejecutar una devolución.
- Una confirmación se considera satisfactoria únicamente si se completan los registros que mantienen coherentes la asignación, la disponibilidad, el historial y el acta.
- Las reglas marcadas con `[NEEDS CLARIFICATION]` fueron indicadas como pendientes de definición y no se asumen para planificar.
- Referencias: [Mockups finales, páginas 6 y 7 del primer avance](../../../../Avance1/Avance1Proy_JLL.pdf#page=6) y [diagramas BPMN y de casos de uso del segundo avance](../../../../Avance1/Avance2Proy_JLL.pdf).
