# Criterios para unir reglas

Lee esto solo cuando dudes si dos reglas se pueden unir.

## Se pueden unir si
- Dan el mismo resultado para todas las entradas posibles, aunque vivan en sitios distintos.
- Solo difieren en un valor que se puede guardar como parámetro (por ejemplo, un umbral por país).
- Tienen el mismo estado (Mantener, Cambiar…) y el mismo dueño de negocio.

## No se unen si
- Una es Mantener y otra Cambiar o Eliminar.
- Una tiene efectos secundarios (correo, auditoría) que la otra no tiene.
- Aplican en momentos distintos del flujo (antes o después de guardar) y el orden importa.
- Hay una duda D-xxx abierta sobre cualquiera de las dos.
- Unirlas obligaría a elegir qué comportamiento sobrevive: eso es una contradicción, no una unión.

## Duplicada en varias capas
La misma validación en frontend, servicio y SP suele ser una sola regla de negocio. Consolídala en una CR y
anota en qué capas existía: el servicio nuevo decide dónde la aplica, pero la base de datos puede seguir
exigiéndola.

## Siempre
- Cada R-xxx termina en una sola CR o en «Eliminadas». Mientras hay una contradicción abierta, las reglas
  afectadas quedan en espera, no en una CR.
- Si dudas, no unas: déjala independiente y anótalo.
