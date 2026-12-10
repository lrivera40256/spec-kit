# Plan de implementación: Dashboard principal

**Branch**: `001-dashboard-principal` | **Fecha**: 2026-12-7 | **Spec**: [spec.md](./spec.md)

**Input**: Especificación de funcionalidad en `specs/001-dashboard-principal/spec.md`.

## Resumen

Implementar el dashboard interno como una vista de consulta que presenta cuatro indicadores, alertas derivadas de reglas aprobadas, movimientos recientes y navegación a los puntos de inicio existentes. La solución será cliente-servidor: React consumirá endpoints REST de un backend modular Express; los servicios calcularán los datos desde PostgreSQL mediante Prisma. Cada indicador, el centro de alertas y los movimientos tendrán consultas independientes para comunicar errores parciales sin sustituirlos por datos vacíos o estáticos.

El diseño conservará como referencia visual el mockup final de la página 5 del primer avance. Los procesos de asignación, inventario, garantías, reparaciones, ingresos y escaneo no se implementan en esta funcionalidad; sus datos se consumen mediante dependencias de lectura y fixtures de prueba. El modelo común de activos conservará número de serie e ID interno para su uso futuro por asignaciones.

## Contexto técnico

**Lenguaje/Versiones**: TypeScript para frontend y backend. Para las versiones actuales documentadas, reservar Node.js `>=22.12.0` para Vitest; confirmar compatibilidad y fijar las versiones exactas al crear manifiestos.

**Dependencias principales**: React, Vite, Tailwind CSS; Node.js, Express; Prisma. No se agrega una biblioteca de componentes ni un proveedor de autenticación sin acuerdo.

**Almacenamiento**: PostgreSQL. Prisma será la capa de acceso a datos.

**Pruebas**: Vitest para frontend, servicios y utilidades; Supertest para endpoints Express. Se propone un entorno DOM (`jsdom`) y una biblioteca de pruebas de React como dependencias de desarrollo por confirmar. Las pruebas de integración usarán PostgreSQL de prueba con fixtures aislados.

**Plataforma destino**: Aplicación web interna con cliente React y servidor Node.js. Navegadores, infraestructura de despliegue y proveedor de identidad están pendientes de definición.

**Tipo de proyecto**: Aplicación web cliente-servidor con monolito modular.

**Objetivos de rendimiento**: No se acordaron SLO ni umbrales de latencia. Las consultas deben ser acotadas por sección y evitar leer históricos completos para renderizar el dashboard; el rendimiento objetivo se establecerá cuando se conozcan volúmenes y entorno.

**Restricciones**:
- El dashboard consulta; no modifica registros del inventario ni completa procesos de otros módulos.
- Los indicadores y alertas se derivan de los datos persistidos, nunca de valores del mockup.
- El acceso se limita a usuarios internos autorizados. Para ellos, todos los accesos del dashboard estarán activos por ahora.
- Las reglas de stock se aplican por tipo de repuesto: alerta activa con existencias disponibles `<= 3`.
- La alerta de garantía usa la ventana aprobada de cinco días antes del vencimiento, incluido el quinto día.
- La alerta de entrega corresponde a equipos arreglados y listos para volver.
- Los fallos de consulta deben distinguirse de un resultado vacío y aislarse por sección.
- No se incluyen mantenimiento, garantías, ingreso, escaneo, asignaciones completas, migración de Excel ni integraciones de compras/contabilidad.

**Escala/alcance**: No se especificaron cantidad de usuarios, volumen de activos, retención ni cardinalidad de movimientos. El alcance es una pantalla y sus consultas REST, no los módulos fuente.

## Comprobación de constitución

| Principio | Aplicación en el plan | Estado |
|---|---|---|
| Integridad de los datos | Calcular cifras y alertas desde datos persistidos; agregar stock por tipo, sin sumar tipos para evaluar el umbral. | Cumple |
| Trazabilidad | Cada movimiento mostrado debe conservar activo, tipo, fecha y responsable desde su fuente. | Cumple |
| Seguridad y control de acceso | Proteger la ruta del dashboard con el mecanismo de identidad/autorización interno existente; no abrir acceso a colaboradores ni proveedores. | Cumple; integración de identidad pendiente |
| Usabilidad | Mantener la estructura del mockup y contemplar carga, vacío y error por sección. | Cumple |
| Consistencia visual | Usar el mockup final de la página 5 como referencia para composición y navegación. | Cumple |
| Calidad y verificabilidad | Trazar requisitos a pruebas unitarias, de integración y de aceptación automatizadas. | Cumple |
| Respeto del alcance | Mantener los módulos de inventario, garantías, reparación, ingreso, escaneo y asignaciones como dependencias de lectura, sin implementarlos. | Cumple |

**Resultado del gate previo a investigación**: aprobado. No se identifican conflictos con la constitución ni se requieren excepciones.

## Decisiones técnicas y diseño

- **Cliente**: página de dashboard compuesta por componentes reutilizables para indicadores, centro de alertas, acciones rápidas y movimientos recientes. La capa de presentación consumirá contratos tipados del backend; no duplicará reglas de alertas ni conteo.
- **Consulta independiente**: exponer un recurso GET independiente por indicador, además de recursos separados para alertas y movimientos. Así un fallo de un indicador no oculta los demás indicadores ni los resultados de otras secciones.
- **Backend modular**: mantener el módulo `dashboard` con rutas/controladores HTTP, validación de entrada, servicios de aplicación y repositorios Prisma. El servicio contiene reglas del dashboard; el repositorio consulta y agrupa datos.
- **Datos compartidos**: definir un registro común de activo inventariable con identificador interno y número de serie únicos. Distinguir equipos y repuestos por su clasificación; agrupar existencias por tipo de repuesto. Las entidades de asignación futuras podrán referenciar el mismo activo.
- **Dependencias de lectura**: el módulo consulta datos ya mantenidos por inventario, garantías/reparación, entregas, usuarios y movimientos. Los módulos de origen quedan fuera de esta entrega; sus límites de lectura se documentan en [data-model.md](./data-model.md).
- **Errores**: devolver un error HTTP por recurso fallido; el frontend mantiene el estado/error de ese recurso separado. No convertir errores en listas vacías, ceros ni fixtures.
- **Fixtures**: preparar datos sintéticos aislados para equipos, repuestos, garantías, entregas y movimientos, suficientes para ejecutar los criterios de aceptación sin implementar los módulos fuente.
- **Contratos**: describir rutas, parámetros, respuestas y errores en [contracts/dashboard-api.md](./contracts/dashboard-api.md), sin añadir una dependencia de generación de código.

## Decisiones pendientes antes de implementación

Estas decisiones no alteran las reglas confirmadas y se dejan visibles para no inventar comportamiento:

1. **Movimientos “recientes”**: acordar cantidad máxima, paginación y si existe un período de corte. La especificación solo establece orden descendente por fecha y explícitamente no convierte el número del mockup en una regla.
2. **Prioridad visual de alertas**: la especificación pide distinguir tipo y prioridad, pero no define niveles ni su asignación a cada tipo. No asignar severidades hasta su aprobación.
3. **Fechas y zona horaria**: acordar zona horaria y semántica de límites de fecha para la ventana de garantía de cinco días y la ordenación de movimientos.
4. **Mapeo de datos fuente**: confirmar las columnas/estados existentes que representan disponibilidad en bodega, existencias disponibles por tipo, vigencia de garantía y estado “arreglado y listo para volver”.
5. **Autorización**: identificar el mecanismo de autenticación/autorización interno ya existente y la forma de representar a un usuario autorizado; no seleccionar un proveedor por anticipado.
6. **Volumen y SLO**: acordar volumen esperado y metas de latencia una vez conocida la infraestructura. Hasta entonces, no se declara un umbral cuantitativo.
7. **Herramientas de interfaz y scripts**: confirmar el administrador de paquetes y la biblioteca de pruebas de componentes React. Los comandos de [quickstart.md](./quickstart.md) ilustran npm y deben ajustarse si el equipo selecciona otra opción.

Estas decisiones deben cerrarse antes de fijar valores predeterminados que afecten los resultados. Mientras tanto, el contrato evita asumir un rango temporal, una escala de prioridades o un proveedor de identidad.

## Estructura del proyecto

### Documentación de esta funcionalidad

```text
specs/001-dashboard-principal/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── contracts/
    └── dashboard-api.md
```

### Código fuente previsto (no creado en esta etapa)

```text
frontend/
├── src/
│   ├── app/
│   └── features/dashboard/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── types/
└── tests/

backend/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── src/
│   ├── app.ts
│   ├── modules/dashboard/
│   │   ├── dashboard.routes.ts
│   │   ├── dashboard.controller.ts
│   │   ├── dashboard.service.ts
│   │   ├── dashboard.repository.ts
│   │   └── dashboard.types.ts
│   └── infrastructure/
│       └── database/
└── tests/
    ├── unit/
    └── integration/
```

**Decisión de estructura**: separar frontend y backend conforme a la arquitectura cliente-servidor acordada, manteniendo el backend como un solo despliegue modular. Las carpetas son una estructura objetivo, no directorios existentes ni trabajo de implementación. No se crea un paquete compartido ni se implementan módulos de origen solo para el dashboard.

## Verificación posterior al diseño

**Resultado del gate posterior a diseño**: aprobado. El diseño mantiene acceso interno, visualización coherente, pruebas verificables, datos trazables y alcance limitado. La integración con autenticación y los mapeos de datos fuente se registran como dependencias pendientes, no como decisiones asumidas.
