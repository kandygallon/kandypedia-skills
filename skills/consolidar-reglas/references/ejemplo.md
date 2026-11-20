# Ejemplo: consolidar reglas

Todos los nombres y datos de este ejemplo son inventados. Es el mismo caso de `extraer-reglas` (recepción de
inventario), después de leer también los stored procedures.

## Entrada: `docs/reglas.md` (resumen)

| ID | Regla | Dónde | Estado |
|---|---|---|---|
| R-001 | La cantidad debe ser mayor que 0 | Frontend y `inventory.validator.ts` | Mantener |
| R-020 | La cantidad debe ser mayor que 0 | `sp_recibir_producto` | Mantener |
| R-002 | El producto debe existir y no estar archivado | `inventory.service.ts` | Mantener (separar mensajes) |
| R-050 | Los productos archivados no se procesan | Consulta de `inventory.service.ts` | Mantener |
| R-023 | No se recibe un producto archivado | Filtro en `sp_recibir_producto` | Mantener |
| R-010 | Stock nuevo = stock actual + cantidad | `stock.calculator.ts` | Mantener |
| R-030 | El stock y el movimiento de inventario se guardan juntos o ninguno | Transacción en `sp_recibir_producto` | Mantener |
| R-011 | Descuento del 5 % si cantidad ≥ 100 | `pricing.service.ts` | Mantener |
| R-021 | Descuento del 3 % si cantidad ≥ 100 | `sp_calcular_descuento` | Mantener |
| R-022 | Descuento del 8 % si cantidad ≥ 500 | `sp_calcular_descuento` | Mantener |

## Salida: `docs/reglas-consolidadas.md`

Resumen: 10 reglas originales → 3 consolidadas, 1 contradicción y 1 regla en espera.

| CR | Reemplaza a | Grupo | Estado |
|---|---|---|---|
| CR-001 | R-001, R-020 | Duplicada | Por confirmar |
| CR-002 | R-002, R-050, R-023 | Duplicada | Por confirmar |
| CR-003 | R-010, R-030 | Dependiente | Por confirmar |
| Contradicción | R-011, R-021 | Contradictoria | Sin resolver |
| En espera | R-022 | Unible con R-011 | Espera a la contradicción |

### CR-001: La cantidad recibida debe ser mayor que 0
Reemplaza a R-001 y R-020: mismo comportamiento en servicio y SP. El servicio nuevo la valida en la API; la base
de datos puede seguir exigiéndola. **Se pierde:** nada.

### CR-002: Solo se recibe un producto que existe y no está archivado
Reemplaza a R-002, R-050 y R-023: la misma regla en tres capas. **Cambia:** dos mensajes distintos, «Producto no
encontrado» y «Producto archivado» (lo pedía R-002).

### CR-003: Actualizar el stock y registrar el movimiento, juntos
R-010 calcula el stock y R-030 obliga a guardarlo junto con el movimiento: se implementan juntas. **Se pierde:**
nada.

### Contradicción: descuento para cantidad ≥ 100
- R-011 (servicio): 5 %. R-021 (SP): 3 %.
- Entrada `quantity = 100` → el servicio dice 5 %, el SP dice 3 %.
- Pregunta para quien conoce el negocio: ¿cuál se aplica hoy y cuál debe aplicarse?
- **R-022 espera:** se uniría con R-011 en una tabla de tramos, pero solo si R-011 sobrevive.

**DETENTE.** La persona aprueba CR-001, CR-002 y CR-003, y responde que el 5 % es el correcto.

Se actualiza el documento:
- **CR-004: Descuento por volumen escalonado** (R-011, R-022): una tabla de tramos (≥ 100 → 5 %, ≥ 500 → 8 %).
  Aprobada.
- **Eliminadas:** R-021 (el SP aplicaba 3 %). En `docs/reglas.md` pasa a «Eliminar».
- Comprobado: las 10 reglas tienen destino (9 en una CR, 1 en Eliminadas).
