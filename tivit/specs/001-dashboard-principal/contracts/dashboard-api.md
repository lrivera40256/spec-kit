# Contrato REST: Dashboard principal

## Generalidades

- Base del recurso: `/api/dashboard`.
- Transporte: HTTP con JSON.
- Todos los recursos son de solo lectura y requieren una sesión interna autorizada.
- Cada recurso se consulta independientemente para que un error no oculte resultados válidos de las otras secciones.
- Los nombres y valores de ejemplo no son datos estáticos del dashboard.
- La autenticación se integra con el mecanismo interno existente, aún por identificar. No se prescribe un proveedor.

## Recursos

### `GET /api/dashboard/indicators/available-equipment`

Devuelve el conteo de equipos en bodega.

**Respuesta `200 OK`**

```json
{
  "value": 0
}
```

### `GET /api/dashboard/indicators/spare-parts-in-stock`

Devuelve las unidades de repuestos en stock. El valor cuenta unidades, no tipos.

**Respuesta `200 OK`**: `{"value": 0}`.

### `GET /api/dashboard/indicators/active-warranties`

Devuelve los equipos con garantía vigente.

**Respuesta `200 OK`**: `{"value": 0}`.

### `GET /api/dashboard/indicators/pending-deliveries`

Devuelve los equipos arreglados y listos para volver.

**Respuesta `200 OK`**: `{"value": 0}`.

Los conteos sin registros responden `0`. Cada recurso informa su propio error; un fallo no responde `200` con cero y no afecta los otros tres indicadores.

### `GET /api/dashboard/alerts`

Devuelve las alertas activas calculadas a partir de inventario, garantías y estado de reparación/entrega.

**Respuesta `200 OK`**

La siguiente estructura ilustra los campos; el texto de `priority` es un marcador documental y no un valor válido hasta que se apruebe la política de prioridades.

```json
{
  "items": [
    {
      "id": "identificador-del-registro",
      "type": "LOW_STOCK",
      "priority": "pendiente-de-regla-aprobada",
      "summary": "Resumen del registro relacionado",
      "relatedRecordId": "identificador-del-registro",
      "availableUnits": 3
    }
  ]
}
```

`type` admite `LOW_STOCK`, `WARRANTY_EXPIRING` y `PENDING_DELIVERY`. Los atributos específicos del resumen dependen del tipo de alerta. `priority` queda condicionado a la aprobación de niveles y reglas de prioridad, que no están definidos en la especificación; no debe inferirse del umbral de stock ni de los días de garantía. Si no hay alertas, `items` es una lista vacía. Para stock, el backend genera una alerta por cada tipo de repuesto registrado con unidades disponibles `<= 3`; por encima de tres no existe alerta activa. Para garantía se aplica la ventana aprobada de cinco días, incluido el quinto. Para entrega, la alerta existe cuando el equipo está arreglado y listo para volver.

### `GET /api/dashboard/recent-movements`

Devuelve los movimientos en orden descendente por fecha.

**Respuesta `200 OK`**

```json
{
  "items": [
    {
      "id": "identificador-del-movimiento",
      "asset": {
        "internalId": "id-interno",
        "serialNumber": "serial",
        "displayName": "identificación descriptiva"
      },
      "type": "tipo-de-movimiento",
      "occurredAt": "2026-12-7T12:00:00Z",
      "responsible": {
        "id": "identificador-interno",
        "displayName": "responsable"
      }
    }
  ]
}
```

`items` es una lista vacía cuando no hay movimientos. Los campos conservan la trazabilidad requerida. El límite de elementos, paginación y período de corte no se han definido; estos parámetros/defaults deben acordarse antes de publicar una versión estable del endpoint. El contrato no fija un máximo ni un rango temporal.

## Errores

Cada recurso informa su propio resultado HTTP. El frontend debe distinguir una respuesta vacía válida de una respuesta de error.

| Código HTTP | Significado |
|---|---|
| `400` | Parámetro de consulta inválido, una vez acordados parámetros y validaciones. |
| `401` | No hay una sesión autenticada. |
| `403` | La identidad no está autorizada como usuario interno. |
| `5xx` | Falló la consulta o el servicio. No se convierten fallos en cero ni listas vacías. |

**Formato de error**

```json
{
  "error": {
    "code": "DASHBOARD_QUERY_FAILED",
    "message": "No fue posible consultar esta sección."
  }
}
```

Los mensajes para el cliente no contienen detalles internos de base de datos. El código concreto por causa se estabiliza durante la implementación.

## Decisiones pendientes

- Niveles y reglas de `priority`.
- Límite, paginación y período de los movimientos recientes.
- Zona horaria/semántica temporal de alertas de garantía y formato final de fechas de movimiento.
- Identificación y mapeo de campos/estados de los módulos fuente.
- Integración de autenticación/autorización.

## Verificación del contrato

- Supertest verifica status, forma de respuesta y resultados de cada recurso.
- Un fallo de un indicador no cambia la respuesta de los otros indicadores; un fallo de alertas no cambia indicadores o movimientos, y viceversa.
- Verificar rechazo de sesión no autorizada, conteos vacíos, errores de consulta y orden temporal de movimientos.
- Verificar el límite de stock con 0, 2, 3 y 4 unidades por tipo; no agregar varios tipos antes de comparar con el umbral.
