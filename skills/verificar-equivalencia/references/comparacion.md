# Qué comparar y cómo

Lee esto solo cuando necesites decidir qué comparar entre el sistema viejo y el nuevo.

## Dónde comparar
En el mismo punto en los dos sistemas: normalmente el endpoint que usa el frontend, viejo contra nuevo. No
compares el error que devuelve un SP con el código HTTP del servicio nuevo: son capas distintas y te dará
«igual» o «distinto» por la razón equivocada.

## Qué comparar
- **Respuesta:** código de estado, cuerpo, mensajes de error y su orden.
- **Estado de la base de datos:** las tablas que toca el flujo, antes y después. Incluye tablas de auditoría,
  movimientos, saldos y las que modifican los triggers.
- **Efectos externos:** correos, webhooks y llamadas a otros servicios. Usa un registro o simulador; no envíes
  nada real.
- **Transacciones:** en un caso de error a la mitad, comprueba que ambos sistemas dejan la base igual (todo o nada).

## Diferencias aceptables (anótalas, no las ignores)
- Fechas y horas generadas, ids autoincrementales y GUID: compara el formato, no el valor.
- Orden de filas sin `ORDER BY`: compara como conjunto.
- Redondeos: compara con la tolerancia que la persona confirme.

## Cómo volver al estado inicial
- **Script de datos:** borra y vuelve a cargar los datos inventados de las tablas del flujo antes de cada caso.
- **Respaldo:** restaura una copia de la base de pruebas antes de cada caso.
- Lo que sea más rápido en tu entorno, pero el mismo para los dos sistemas. Si no se puede restaurar, para:
  un caso que parte de otro estado no compara nada.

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
