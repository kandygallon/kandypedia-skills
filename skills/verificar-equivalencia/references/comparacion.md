# Qué comparar y cómo

Lee esto solo cuando necesites decidir qué comparar entre el sistema viejo y el nuevo.

## Qué comparar
- **Respuesta:** código de estado, cuerpo, mensajes de error y su orden.
- **Estado de la base de datos:** las tablas que toca el flujo, antes y después. Incluye tablas de auditoría,
  kardex, saldos y las que modifican los triggers.
- **Efectos externos:** correos, webhooks y llamadas a otros servicios. Usa un registro o simulador; no envíes
  nada real.
- **Transacciones:** en un caso de error a la mitad, comprueba que ambos sistemas dejan la base igual (todo o nada).

## Diferencias aceptables (anótalas, no las ignores)
- Fechas y horas generadas, ids autoincrementales y GUID: compara el formato, no el valor.
- Orden de filas sin `ORDER BY`: compara como conjunto.
- Redondeos: compara con la tolerancia que la persona confirme.

## Cómo comparar el estado de la base
```bash
# Ejemplo: volcar la tabla antes y después, y comparar
# (adapta el comando a tu motor de base de datos)
diff antes.csv despues.csv
```
Compara solo columnas de negocio; descarta las de fecha de modificación y las autogeneradas.

## Casos que no se olvidan
- Entradas nulas, vacías y en el límite exacto de cada umbral.
- Registros que no existen, archivados o cerrados.
- Dos ejecuciones iguales seguidas (¿repite el efecto o lo rechaza?).
- Un fallo provocado a la mitad del flujo.
