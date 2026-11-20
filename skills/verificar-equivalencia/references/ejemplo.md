# Ejemplo: verificar equivalencia

Todos los nombres y datos de este ejemplo son inventados. Servicio viejo: `sp_recibir_producto`. Nuevo: `POST /v2/inventory/receive`.

## Estado inicial (ambas bases de pruebas)

Producto 456 con stock 100. Producto 999 no existe.

## Casos y resultado

| Caso | Regla | Entrada | Viejo | Nuevo | Resultado |
|---|---|---|---|---|---|
| 1 | R-001 | `{ productId: 456, quantity: 50 }` | stock 150, recibo RECEIVED, 1 fila en audit_log | igual | Igual |
| 2 | R-001 | `{ productId: 456, quantity: 0 }` | Error «La cantidad debe ser positiva», sin cambios | igual | Igual |
| 3 | R-002 | `{ productId: 999, quantity: 50 }` | Error «Producto no encontrado» | Error 404, mismo mensaje | Igual |
| 4 | R-005 | `{ productId: 456, quantity: 100 }` | descuento 3 % | descuento 5 % | **Diferencia no esperada** |
| 5 | R-003 | Fallo provocado en el kardex | rollback: stock sin cambios | stock 150, kardex vacío | **Diferencia no esperada** |

## Reporte por regla (`docs/equivalencia.md`)

| Regla | Casos | Resultado |
|---|---|---|
| R-001 | 1, 2 | Igual |
| R-002 | 3 | Igual |
| R-003 | 5 | Diferente: el nuevo no revierte el stock si falla el kardex |
| R-005 | 4 | Diferente: 100 unidades dan 3 % en el viejo y 5 % en el nuevo |

**DETENTE.** La persona responde: R-005 es un error del viejo (el negocio quiere 5 %), así que pasa a «Cambiar».
R-003 es un bug del nuevo: se corrige con `/tests-primero` y se vuelve a ejecutar el caso 5.
