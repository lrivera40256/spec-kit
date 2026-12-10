# Investigación técnica: Dashboard principal

**Funcionalidad**: `001-dashboard-principal`  
**Fecha**: 2026-12-7
**Alcance**: decisiones técnicas para planificar las consultas del dashboard; no se implementa código.

## Decisiones

| Tema | Decisión | Justificación y alternativas |
|---|---|---|
| Organización de la interfaz | Componentes React reutilizables para indicadores, alertas, acciones rápidas y movimientos. Tipar props y respuestas con TypeScript. | React documenta componentes como unidades de interfaz y soporte de TypeScript/JSX. Se conserva el stack acordado; no se añade una biblioteca de componentes. Alternativas de framework quedan fuera de alcance. [React: TypeScript](https://react.dev/learn/typescript) |
| Herramientas del cliente | Vite para desarrollo y compilación; Tailwind mediante su plugin de Vite. | Vite proporciona servidor de desarrollo y compilación; Tailwind documenta la integración con Vite como una de sus rutas de instalación. Se prefiere frente a integrar Tailwind por PostCSS o CLI porque Vite ya está acordado. [Vite](https://vite.dev/guide/), [Tailwind con Vite](https://tailwindcss.com/docs/installation/using-vite) |
| Backend HTTP | Separar los endpoints con routers Express por módulo y mantener controladores delgados. Centralizar manejo de errores HTTP; las promesas rechazadas deben llegar al middleware de error según la versión de Express seleccionada. | Express documenta rutas asociadas a métodos HTTP y middleware; su guía actual de Express 5 describe la propagación de errores en handlers asíncronos. No se depende de un proveedor HTTP adicional. La versión exacta de Express debe fijarse al crear los manifiestos. [Routing](https://expressjs.com/en/5x/guide/routing/), [Error handling](https://expressjs.com/en/5x/guide/error-handling/) |
| Recursos REST | Un recurso GET independiente por indicador, más recursos separados para alertas y movimientos. | La especificación requiere que el error de un indicador no se presente como cero ni oculte otros resultados válidos. Rutas independientes preservan un status HTTP por indicador; una respuesta agregada única podría ocultar fallos parciales. Express permite asociar rutas GET a handlers independientes. [Express routing](https://expressjs.com/en/5x/guide/routing/) |
| Agregaciones PostgreSQL/Prisma | Filtrar registros fuente antes de agrupar; calcular conteos y agrupar repuestos por tipo en el backend. Enumerar los tipos de repuesto registrados además de sus agregados, para representar el caso de cero unidades. | Prisma documenta `count`, agregaciones y `groupBy`; recomienda reducir filas antes del agrupamiento. Un agrupamiento de unidades existentes no produce grupos con cero filas, por lo que la consulta debe partir también del catálogo de tipos. Los conteos vacíos deben representarse como cero según la especificación. Confirmar las API exactas con la versión de Prisma que se adopte. [Prisma: agregación y agrupamiento](https://www.prisma.io/docs/orm/v7/prisma-client/queries/aggregation-grouping-summarizing) |
| Reglas del dashboard | Calcular reglas una sola vez en la capa de servicio a partir de resultados de repositorios. No persistir una tabla de alertas ni replicar cálculos en React, salvo que el diseño futuro del sistema requiera historial de alertas. | Las alertas especificadas son derivadas de existencias, garantías y estado de entrega. Evitar almacenamiento duplicado reduce el riesgo de que la alerta quede activa después de cambiar su dato fuente. No se implementa el ciclo de vida de los módulos fuente. |
| Pruebas de API | Vitest para suites y Supertest para ejercitar la aplicación HTTP sin depender de un servidor externo persistente. | Vitest es compatible con Vite y dispone de ambiente `node`; Supertest presenta una API de pruebas HTTP para servidores Node. Esto permite comprobar respuestas, autorización y errores por endpoint. [Vitest](https://vitest.dev/guide/), [Supertest](https://github.com/forwardemail/supertest) |
| Pruebas de interfaz | Usar Vitest con un entorno DOM simulado para estados de carga, vacío, error y acciones. `jsdom` es la opción propuesta; confirmar durante la implementación si se agrega React Testing Library para consultas de accesibilidad e interacciones. | Vitest incluye entornos `node`, `jsdom` y `happy-dom`; `jsdom`/`happy-dom` son dependencias separadas. Se prefiere no introducir ahora una biblioteca de pruebas de componentes no acordada. [Vitest: entorno](https://vitest.dev/guide/environment.html) |
| Contrato HTTP | Mantener el contrato como Markdown en `contracts/dashboard-api.md`, con rutas, esquemas, errores y reglas. | Es suficiente para este API interno y no introduce OpenAPI ni generación de código como dependencia. OpenAPI puede evaluarse si se requiere validación/generación automática en una etapa posterior. |
| Versiones del runtime | No fijar versiones exactas de paquetes en esta etapa. Al seleccionar versiones, verificar la matriz de compatibilidad; la guía actual de Vitest requiere Node.js `>=22.12.0` y Vite `>=6.4.0`. | Vite y Vitest publican sus propias restricciones de runtime. La versión definitiva debe elegirse y bloquearse al crear los manifiestos, no inferirse solo de este plan. [Vite](https://vite.dev/guide/), [Vitest](https://vitest.dev/guide/) |
| Comandos de guía | Los ejemplos de [quickstart.md](./quickstart.md) usan npm de forma ilustrativa. | Vite, Tailwind y Vitest documentan npm, yarn, pnpm y otras alternativas; no hay manifiestos existentes que indiquen una selección del equipo. npm no se considera aprobado hasta definirlo al crear el proyecto. |

## Dependencias

### Acordadas

- Cliente: React, TypeScript, Vite y Tailwind CSS.
- Servidor: Node.js, Express y TypeScript.
- Persistencia: PostgreSQL y Prisma.
- Comunicación: HTTP con REST/JSON.
- Pruebas: Vitest y Supertest.

### Propuestas o por confirmar

- Versión de Node.js y versiones concretas de dependencias, verificadas contra la matriz Vite/Vitest al iniciar la implementación.
- Entorno DOM de pruebas: `jsdom` (o `happy-dom` si se justifica por compatibilidad y comportamiento).
- Utilidad para pruebas de componentes React, si el equipo decide usarla.
- Proveedor/mecanismo de autenticación ya existente; no se selecciona uno nuevo.
- Paquete de contratos OpenAPI, si el equipo aprueba la generación de esquemas a partir del contrato.
- Nombre/estructura definitiva de los comandos de scripts y administrador de paquetes; el repositorio aún no tiene manifiestos ni fuente.

## Alternativas descartadas para este plan

- **Endpoint agregado único**: dificulta aislar errores por sección frente al comportamiento exigido.
- **Alertas persistidas**: duplica el estado fuente y puede dejar avisos obsoletos; no se requiere historial de alertas.
- **Cálculos en frontend**: duplicaría reglas y expondría resultados inconsistentes entre clientes.
- **Implementar garantías, reparaciones, inventario o asignaciones**: excede el alcance; se consultan como dependencias.
- **OpenAPI obligatorio**: agrega una herramienta no acordada; se deja como alternativa futura.

## Límites de la investigación

La documentación oficial respalda las capacidades de las herramientas, pero no define reglas del negocio, estados existentes de la base de datos, volumen de operación ni configuración del proveedor de identidad TIVIT/CHEC. Esos datos se conservan como decisiones pendientes en [plan.md](./plan.md) y no se sustituyen por supuestos técnicos.
