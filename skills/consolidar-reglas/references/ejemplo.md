# Ejemplo: consolidar reglas

Todos los nombres y datos de este ejemplo son inventados.

## Entrada: `docs/reglas.md` (resumen)

| ID | Regla | Dónde | Estado |
|---|---|---|---|
| R-001 | La cantidad debe ser positiva | Frontend, `receive.service.ts` | Mantener |
| R-002 | La cantidad debe ser mayor que 0 | `sp_recibir_producto` | Mantener |
| R-005 | Descuento del 5 % si cantidad ≥ 100 | `receive.service.ts` | Mantener |
| R-006 | Descuento del 8 % si cantidad ≥ 500 | `sp_calcular_descuento` | Mantener |
| R-007 | Descuento del 3 % si cantidad ≥ 100 | `sp_calcular_descuento` | Mantener |
| R-010 | Solo WAREHOUSE_MANAGER puede recibir | `receive.service.ts` | Mantener |

## Salida: `docs/reglas-consolidadas.md`

Resumen: 6 reglas originales → 3 consolidadas + 1 contradicción.

| CR | Reemplaza a | Grupo | Estado |
|---|---|---|---|
| CR-001 | R-001, R-002 | Duplicada | Por confirmar |
| CR-002 | R-005, R-006 | Unible | Por confirmar |
| CR-003 | R-010 | Independiente | Por confirmar |
| Contradicción | R-005, R-007 | Contradictoria | Sin resolver |

### CR-001: La cantidad recibida debe ser positiva
Reemplaza a R-001 y R-002: mismo comportamiento en servicio y SP. El servicio nuevo la valida en la API; la base
de datos puede seguir exigiéndola. **Se pierde:** nada.

### CR-002: Descuento por volumen escalonado
Reemplaza a R-005 y R-006 como una tabla de tramos (≥ 100 → 5 %, ≥ 500 → 8 %). **Cambia:** el cálculo vive en un
solo sitio. **Se pierde:** nada.

### Contradicción: descuento para cantidad ≥ 100
- R-005 (servicio): 5 %. R-007 (SP): 3 %.
- Entrada `quantity = 100` → el servicio dice 5 %, el SP dice 3 %.
- Pregunta para quien conoce el negocio: ¿cuál se aplica hoy en producción?

**DETENTE.** La persona aprueba CR-001 y CR-002 y responde que el 5 % es el correcto. R-007 pasa a «Eliminar».
Se actualiza el documento y se comprueba que R-001, R-002, R-005, R-006, R-007 y R-010 están cubiertos.
