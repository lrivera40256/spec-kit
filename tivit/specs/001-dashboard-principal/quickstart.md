# Guía de validación rápida: Dashboard principal

## Estado

Esta guía define cómo validar la funcionalidad cuando se implemente. En esta etapa no existe código fuente, manifiestos de paquetes ni base de datos del producto; por ello, los comandos son el objetivo de ejecución posterior y no se ejecutaron.

## Prerrequisitos de implementación

- Node.js en una versión compatible con las versiones seleccionadas de Vite y Vitest. La guía actual de Vitest documenta Node.js `>=22.12.0`; confirmar nuevamente al fijar dependencias.
- PostgreSQL de pruebas aislado del entorno productivo.
- Dependencias acordadas: React, TypeScript, Vite, Tailwind CSS, Express, Prisma, Vitest y Supertest.
- Los ejemplos de comandos de abajo usan npm; la selección de administrador de paquetes del equipo está pendiente.
- El proyecto deberá definir los scripts indicados o equivalentes.
- Configurar la URL de conexión a la base de pruebas mediante el mecanismo elegido para Prisma. No incluir credenciales reales en el repositorio.
- Cargar fixtures sintéticos para activos, tipos de repuesto, garantías, estado de reparación/entrega, movimientos y usuarios internos.

## Preparación prevista

Una vez creados los manifiestos y scripts, desde la raíz del proyecto:

Configurar primero la conexión a la base de prueba y aplicar solo las migraciones aprobadas. No incluir credenciales reales en el repositorio.

```powershell
Set-Location backend
npm ci
npx prisma migrate deploy
```

Cargar fixtures aislados; no reutilizar números, nombres ni movimientos ilustrativos del mockup como datos operativos.

## Validaciones automatizadas previstas

Los manifiestos deben exponer scripts equivalentes a estos:

```powershell
Set-Location backend
npm run test
npm run test:integration
Set-Location ..\frontend
npm run test -- --run
```

Para iniciar la interfaz después de levantar el backend:

```powershell
Set-Location frontend
npm run dev
```

En otra terminal, compilar y levantar el backend mediante los scripts definidos durante la implementación:

```powershell
Set-Location backend
npm run build
npm start
```

Los comandos son una propuesta de guía, no se pueden ejecutar hasta que exista código y se acuerden el administrador de paquetes, los scripts y la configuración.

### 1. Indicadores

- Preparar cero y varios registros para equipos en bodega, unidades de repuesto, garantías vigentes y equipos listos para volver.
- Consultar por separado `GET /api/dashboard/indicators/available-equipment`, `GET /api/dashboard/indicators/spare-parts-in-stock`, `GET /api/dashboard/indicators/active-warranties` y `GET /api/dashboard/indicators/pending-deliveries`; comparar cada conteo con sus fixtures.
- Verificar que un conteo sin registros sea cero y que un fallo de consulta no produzca un resultado cero válido.
- Simular el fallo de un indicador y confirmar que las otras tres respuestas siguen disponibles.

### 2. Stock crítico por tipo

Crear tipos de repuesto independientes con 0, 2, 3 y 4 unidades disponibles:

- 0, 2 y 3: deben tener alerta activa.
- 4: no debe tener alerta activa.
- Combinar tipos de modo que el total supere tres, pero uno de ellos permanezca bajo el límite; la alerta de ese tipo debe seguir activa.
- Cambiar un tipo de 3 a 4 y consultar de nuevo; su alerta debe desaparecer.

### 3. Garantías y entregas pendientes

- Verificar la inclusión/exclusión en el límite del quinto día de garantía usando un reloj controlado; fijar zona horaria una vez aprobada.
- Crear equipos con y sin condición fuente “arreglado y listo para volver”; solo los primeros incrementan el indicador y generan alerta de entrega.
- Confirmar que no se crean ni modifican registros de garantías, reparación o entrega.

### 4. Movimientos

- Cargar movimientos con fechas distintas y comprobar orden descendente, activo, tipo, fecha y responsable.
- Ejecutar sin movimientos y verificar lista vacía.
- Probar el límite y período solo después de acordar esos valores; no usar el número del mockup como regla.

### 5. Estados del frontend y autorización

- Probar carga, datos, vacío y error independientemente para indicadores, alertas y movimientos.
- Fallar una consulta y comprobar que las demás secciones conservan sus datos.
- Confirmar que los accesos rápidos están activos para el usuario interno autorizado y conducen a sus puntos de inicio, sin completar los flujos externos al dashboard.
- Confirmar denegación del dashboard a una identidad no autorizada y del API cuando falte autorización.

### 6. Referencia visual

- Comparar distribución, colores y jerarquía del dashboard con el mockup final de la página 5 del primer avance.
- Verificar que no aparezcan datos de ejemplo cuando la base está vacía ni cuando una sección falla.

## Resultado esperado

La verificación se considera satisfactoria cuando los escenarios cubiertos cumplen los criterios de aceptación y SC-001 a SC-007 de [spec.md](./spec.md), con respuestas de error diferenciadas de estados vacíos y sin implementar procesos fuera del alcance.

## Referencias

- [Contrato REST](./contracts/dashboard-api.md)
- [Modelo conceptual](./data-model.md)
- [Plan técnico y decisiones pendientes](./plan.md)
- [Especificación funcional](./spec.md)
