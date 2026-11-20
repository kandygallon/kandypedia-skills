# Ejemplo: verificar equivalencia

Todos los nombres y datos de este ejemplo son inventados. Es el mismo caso de `extraer-reglas` y
`consolidar-reglas` (recepción de inventario).

- **Viejo:** `POST /api/inventory/receive`, que llama a `sp_recibir_producto`.
- **Nuevo:** `POST /v2/inventory/receive`.
- Se compara en el endpoint de cada uno. Antes de cada caso, un script vuelve a cargar los datos de prueba.

## Estado inicial (ambas bases de pruebas)

Producto 456 con stock 100. Producto 789 archivado. Producto 999 no existe.

## Diferencias esperadas (decididas antes)

- **CR-002:** el nuevo separa «Producto no encontrado» de «Producto archivado».
- **R-021, eliminada:** el viejo aplica un 3 % para 100 unidades o más; el nuevo, un 5 % (R-011).

## Casos y resultado

| Caso | Regla (CR) | Entrada | Viejo | Nuevo | Resultado |
|---|---|---|---|---|---|
| 1 | R-001 (CR-001) | `{ productId: 456, quantity: 50 }` | 200, stock 150, 1 movimiento | igual | Igual |
| 2 | R-001 (CR-001) | `{ productId: 456, quantity: 0 }` | 400 «La cantidad debe ser positiva», sin cambios | igual | Igual |
| 3 | R-002 (CR-002) | `{ productId: 999, quantity: 50 }` | 404 «Producto no encontrado» | igual | Igual |
| 4 | R-050 (CR-002) | `{ productId: 789, quantity: 50 }` | 404 «Producto no encontrado» | 404 «Producto archivado» | Diferencia esperada |
| 5 | R-011, R-021 | `{ productId: 456, quantity: 100 }` | descuento 3 % | descuento 5 % | Diferencia esperada |
| 6 | R-022 (CR-004) | `{ productId: 456, quantity: 500 }` | descuento 8 % | descuento 5 % | **Diferencia no esperada** |
| 7 | R-030 (CR-003) | Fallo provocado al registrar el movimiento | 500, stock sin cambios | 500, stock 150 y ningún movimiento | **Diferencia no esperada** |

## Reporte por regla (`docs/equivalencia.md`)

| Regla | CR | Casos | Resultado |
|---|---|---|---|
| R-001 | CR-001 | 1, 2 | Igual |
| R-002 | CR-002 | 3 | Igual |
| R-050 | CR-002 | 4 | Diferencia esperada (mensajes separados) |
| R-011 / R-021 | CR-004 / Eliminada | 5 | Diferencia esperada (el negocio quiere 5 %) |
| R-022 | CR-004 | 6 | Diferente: el nuevo no aplica el tramo de 500 unidades |
| R-030 | CR-003 | 7 | Diferente: el nuevo no revierte el stock si falla el movimiento |

**DETENTE.** La persona confirma que los casos 6 y 7 son bugs del nuevo. Se corrigen con `/tests-primero` y se
vuelven a ejecutar los casos 6 y 7. Después, la persona abre el servicio nuevo y prueba una recepción a mano.
