---
name: consolidar-reglas
description: Revisa docs/reglas.md y agrupa las reglas duplicadas, contradictorias o que se pueden unir, y propone cómo unirlas sin perder el rastro de los R-xxx originales. Úsala después de extraer-reglas y antes de especificar el servicio nuevo.
disable-model-invocation: true
---

# Consolidar reglas

## Cuándo usarla
- `docs/reglas.md` ya existe y la persona resolvió sus dudas (D-xxx).
- Hay muchas reglas y sospechas que algunas se repiten, se contradicen o son casi la misma.
- Vas a especificar el servicio nuevo y quieres partir de reglas sin repeticiones.

**No la uses** si todavía no hay `docs/reglas.md` (usa `/extraer-reglas`) o si solo hay unas pocas reglas.

## Pasos
1. Lee `docs/reglas.md` completo, con sus estados y dudas. No toques ese archivo: es la fuente.
2. Clasifica cada regla en un solo grupo:
   - **Duplicada:** mismo comportamiento en varios lugares (por ejemplo, frontend, servicio y SP).
   - **Unible:** comportamientos casi iguales que difieren solo en un parámetro o un valor.
   - **Contradictoria:** dos reglas que dan resultados distintos para la misma entrada.
   - **Dependiente:** una regla solo tiene sentido con otra (se implementan juntas).
   - **Independiente:** se queda como está.
   Para decidir, lee [references/criterios.md](references/criterios.md) solo cuando dudes entre «unible» y «independiente».
3. Para cada grupo propone: la regla consolidada (CR-001, CR-002…), los R-xxx que reemplaza y qué se pierde o
   cambia al unirlos. No borres nada: al final, cada R-xxx original estará en una sola CR o en «Eliminadas».
4. Las contradicciones **no se resuelven** ni se unen: preséntalas con la entrada de ejemplo y el resultado de
   cada regla. Una regla en contradicción no entra en ninguna CR, y tampoco las que se unirían con ella:
   quedan «en espera» hasta que la persona decida.
5. Escribe `docs/reglas-consolidadas.md` con: resumen (cuántas reglas había y cuántas quedan), tabla CR → R-xxx
   originales, las propuestas, las contradicciones y las dudas.

**DETENTE.** Presenta `docs/reglas-consolidadas.md`. La persona aprueba o rechaza cada unión y decide cuál regla
gana en cada contradicción. Si no tiene la respuesta, que la consulte con quien conoce el negocio.

6. Actualiza el documento con sus decisiones: marca cada CR como Aprobada, Rechazada o Por confirmar, crea
   las CR que quedaban en espera y pasa a «Eliminadas» las reglas que perdieron una contradicción (con su
   estado en `docs/reglas.md` cambiado a Eliminar). Comprueba que no quedó ningún R-xxx sin destino.
7. Cuando la persona lo apruebe, commitéalo en `main` antes de especificar el servicio nuevo o crear worktrees:
   ```bash
   git add docs/reglas-consolidadas.md
   git commit -m "Reglas consolidadas: <servicio legacy>"
   ```

## Qué produce
- `docs/reglas-consolidadas.md` con las reglas CR-xxx, su trazabilidad a los R-xxx originales, las contradicciones
  y las decisiones de la persona, commiteado en `main`.

## Siguiente
- `/desde-cero` para especificar el servicio nuevo con las reglas aprobadas.
- `/reparto` si la implementación es grande.
- `/verificar-equivalencia` al final, para comprobar cada regla contra el sistema viejo.

Si necesitas un ejemplo completo, lee [references/ejemplo.md](references/ejemplo.md).
