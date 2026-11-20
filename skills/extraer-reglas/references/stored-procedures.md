# Guía: leer stored procedures

Lee esto solo cuando el flujo llegue a un SP. Todos los nombres de ejemplo son inventados. Los ejemplos de
sintaxis cambian según el motor de base de datos: busca el equivalente en el tuyo.

## Antes de leer

1. Saca el código **completo** del SP (no solo la firma) y el de cada SP que llama. Si no tienes acceso,
   pídelo: no adivines su contenido.
2. Dibuja la cadena de llamadas: `pantalla → endpoint → sp_recibir → sp_validar_stock → sp_registrar_movimiento`.
3. Anota parámetros de entrada y de salida, y qué devuelve: filas, parámetros de salida, un código de retorno o
   un error lanzado.

## Qué buscar y qué regla suele esconder

| En el SP | Regla que puede esconder |
|---|---|
| `IF` / `CASE` / `WHERE` | Validaciones, filtros y estados permitidos (`WHERE estado <> 'ANULADO'`) |
| Valores fijos (`= 5`, `'A'`) | Umbrales, porcentajes y códigos de estado del negocio |
| Inicio, confirmación y reversión de transacciones | Qué se hace todo o nada, y qué pasa si algo falla a la mitad |
| Manejo de errores (bloques de captura, errores lanzados) | Errores que se tragan en silencio o se convierten en otro código |
| Cursores y bucles | Reglas que se aplican fila por fila, con un orden que importa (el `ORDER BY` del cursor) |
| Tablas temporales | Pasos intermedios: filtros, cálculos y deduplicación antes del resultado |
| `INSERT` / `UPDATE` / `DELETE` | Efectos sobre otras tablas: auditoría, movimientos, saldos |
| Triggers de las tablas que toca | Reglas que se ejecutan sin que nadie las llame (auditoría, cascadas, validaciones) |
| Llamadas a otro SP | Reglas repartidas: la regla completa es la suma de todos los SP de la cadena |
| Lecturas sin bloqueo o niveles de aislamiento bajos | Lecturas sucias aceptadas: el resultado puede cambiar con concurrencia |
| Fecha actual o usuario que ejecuta | Dependencia del momento o de quién ejecuta |
| Valores por defecto de parámetros y `NULL` | Qué pasa cuando el frontend no manda un dato |

## Cómo documentarlo en `docs/reglas.md`

- Una regla por comportamiento de negocio, no por línea de SQL.
- En **Ubicación en el legacy**: nombre del SP, líneas y la cadena de llamadas.
- Si la regla depende de un trigger, anota el trigger y la tabla.
- Si el resultado depende del orden de un cursor o de datos de tablas de configuración, dilo en **Casos especiales**.
- Si el SP repite una regla que ya encontraste en el servicio, anótala igual con su propio R-xxx: `/consolidar-reglas`
  las une después, y si dicen cosas distintas, esa diferencia es lo más valioso que vas a encontrar.

## Qué va a dudas (D-xxx)

- Una lectura sin bloqueo o un error que se captura y no se hace nada: ¿es intencional?
- Código comentado o rama que parece muerta: ¿se usa todavía?
- Un trigger que modifica datos: ¿otro sistema depende de ese efecto?
- Un valor fijo sin explicación: ¿qué significa para el negocio?

## Ejemplo mínimo

```
Cadena:  Pantalla Recepción → POST /api/inventory/receive → sp_recibir_producto → sp_registrar_movimiento
Lógica de sp_recibir_producto (en pseudocódigo):
  si cantidad <= 0: error «La cantidad debe ser positiva»
  iniciar transacción
    actualizar stock sumando la cantidad, solo si el producto no está archivado
    llamar a sp_registrar_movimiento(producto, cantidad)
  confirmar transacción
Reglas:  R-020 cantidad positiva · R-023 no se recibe producto archivado (filtro implícito)
         R-030 el stock y el movimiento se guardan juntos o ninguno (transacción)
Duda:    D-003 si el producto está archivado, la actualización no afecta filas y no hay error. ¿Es intencional?
```
