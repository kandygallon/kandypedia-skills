# Guía: leer stored procedures

Lee esto solo cuando el flujo llegue a un SP. Todos los nombres de ejemplo son inventados.

## Antes de leer

1. Saca el código **completo** del SP (no solo la firma) y el de cada SP que llama. Si no tienes acceso,
   pídelo: no adivines su contenido.
2. Dibuja la cadena de llamadas: `pantalla → endpoint → sp_recibir → sp_validar_stock → sp_actualizar_kardex`.
3. Anota parámetros de entrada y de salida, y qué devuelve (resultset, `OUTPUT`, código de retorno, `RAISERROR`).

## Qué buscar y qué regla suele esconder

| En el SP | Regla que puede esconder |
|---|---|
| `IF` / `CASE` / `WHERE` | Validaciones, filtros y estados permitidos (`WHERE estado <> 'ANULADO'`) |
| Valores fijos (`= 5`, `'A'`) | Umbrales, porcentajes y códigos de estado del negocio |
| `BEGIN TRAN` / `COMMIT` / `ROLLBACK` | Qué se hace todo o nada, y qué pasa si algo falla a la mitad |
| `TRY…CATCH` / manejo de errores | Errores que se tragan en silencio o se convierten en otro código |
| Cursores y `WHILE` | Reglas que se aplican fila por fila, con orden relevante (`ORDER BY` del cursor) |
| Tablas temporales (`#tmp`, variables tabla) | Pasos intermedios: filtros, cálculos y deduplicación antes del resultado |
| `INSERT` / `UPDATE` / `DELETE` | Efectos sobre otras tablas: auditoría, kardex, saldos |
| Triggers de las tablas que toca | Reglas que se ejecutan sin que nadie las llame (auditoría, cascadas, validaciones) |
| `EXEC otro_sp` | Reglas repartidas: la regla completa es la suma de todos los SP de la cadena |
| `SELECT … WITH (NOLOCK)`, niveles de aislamiento | Lecturas sucias aceptadas: puede cambiar el resultado bajo concurrencia |
| Fechas (`GETDATE()`), usuario (`SUSER_NAME()`) | Dependencia del momento o de quién ejecuta |
| Valores por defecto de parámetros y `NULL` | Qué pasa cuando el frontend no manda un dato |

## Cómo documentarlo en `docs/reglas.md`

- Una regla por comportamiento de negocio, no por línea de SQL.
- En **Ubicación en el legacy**: nombre del SP, líneas y la cadena de llamadas.
- Si la regla depende de un trigger, anota el trigger y la tabla.
- Si el resultado depende del orden de un cursor o de datos de tablas de configuración, dilo en **Casos especiales**.

## Qué va a dudas (D-xxx)

- Un `NOLOCK` o un `CATCH` vacío: ¿es intencional?
- Código comentado o rama que parece muerta: ¿se usa todavía?
- Un trigger que modifica datos: ¿otro sistema depende de ese efecto?
- Un valor fijo sin explicación: ¿qué significa para el negocio?

## Ejemplo mínimo

```
Cadena:  Pantalla Recepción → POST /api/inventory/receive → sp_recibir_producto → sp_actualizar_kardex
Fragmento de sp_recibir_producto:
  IF @cantidad <= 0 RAISERROR('La cantidad debe ser positiva', 16, 1)
  BEGIN TRAN
    UPDATE stock SET cantidad = cantidad + @cantidad WHERE producto_id = @producto_id AND archivado = 0
    EXEC sp_actualizar_kardex @producto_id, @cantidad
  COMMIT
Reglas:  R-001 cantidad positiva · R-002 no se recibe producto archivado (filtro implícito)
         R-003 stock y kardex se actualizan juntos o ninguno (transacción)
Duda:    D-001 si el producto está archivado, el UPDATE no afecta filas y no hay error. ¿Es intencional?
```
