---
name: verificar-equivalencia
description: Comprueba que el servicio nuevo se comporta como el viejo: ejecuta las mismas entradas en ambos, compara respuestas y estado de la base de datos, y reporta las diferencias por regla (R-xxx). Úsala cuando el servicio nuevo está implementado, antes de darlo por migrado.
disable-model-invocation: true
---

# Verificar equivalencia

## Cuándo usarla
- El servicio nuevo está implementado y pasó sus tests.
- Hay `docs/reglas.md` (o `docs/reglas-consolidadas.md`) con su checklist regla → test.
- Quieres saber si el nuevo hace lo mismo que el viejo antes de cambiar el tráfico.

**No la uses** si el servicio nuevo está a medias, si no tienes una base de datos de pruebas, o para revisar la
calidad del código (usa `/revision-independiente`).

## Pasos
1. Lee `docs/reglas.md` y su checklist, y `docs/reglas-consolidadas.md` si existe. Trabaja siempre por
   R-xxx y anota a qué CR pertenece cada una. Las reglas con estado «Cambiar» o «Eliminar» (o en
   «Eliminadas») **no** deben ser equivalentes: anota la diferencia esperada.
2. Comprueba el entorno. Ambos sistemas deben usar bases de **pruebas**, nunca producción, con el mismo estado
   inicial y datos inventados. Decide cómo se vuelve a ese estado entre casos (script de datos o respaldo) y
   dónde se compara: en el mismo punto en los dos sistemas, normalmente el endpoint que usa el frontend.

**DETENTE.** Pide a la persona que confirme cómo se ejecuta cada sistema, que las bases son de pruebas y cómo
se restaura el estado inicial. No ejecutes nada hasta que lo confirme.

3. Arma los casos: al menos uno normal y uno frontera o de error por regla, con su R-xxx. Lee
   [references/comparacion.md](references/comparacion.md) solo cuando necesites decidir qué comparar y cómo
   tratar diferencias aceptables (fechas, ids, orden).
4. Para cada caso: restaura el estado inicial, ejecuta la entrada en el viejo y guarda la respuesta y el estado
   de las tablas que toca. Repite en el nuevo desde el mismo estado inicial.
5. Compara respuesta (estado, cuerpo, errores) y efectos: filas cambiadas, auditoría, correos o llamadas a otros
   servicios. Clasifica cada caso: **Igual**, **Diferencia esperada** (regla Cambiar o Eliminar) o
   **Diferencia no esperada**.
6. Escribe `docs/equivalencia.md`: una fila por regla (R-xxx, con su CR) con sus casos, el resultado y, si difiere, la entrada, lo que
   hizo cada sistema y la regla afectada. No corrijas código: solo reporta.

**DETENTE.** Presenta el reporte. La persona decide si cada diferencia es un bug del nuevo, un error del viejo
que no se quiere repetir o una regla que hay que volver a consultar. Que pasen los casos no basta: abre el
servicio nuevo y úsalo.

7. Con sus decisiones, actualiza el reporte y la checklist de `docs/reglas.md` (columna «pasó»).

## Qué produce
- `docs/equivalencia.md` con el resultado por regla, las diferencias y las decisiones de la persona.
- La checklist de `docs/reglas.md` marcada.

## Siguiente
- `/tests-primero` para corregir cada diferencia que la persona apruebe arreglar.
- `/revision-independiente` y `/antes-del-merge` antes de integrar.
- `/bitacora` al cerrar la sesión.

Si necesitas un ejemplo completo, lee [references/ejemplo.md](references/ejemplo.md).
