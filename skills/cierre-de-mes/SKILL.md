---
name: cierre-de-mes
description: Cierre de mes de Cerámica Albaida (Carmen). Úsala cuando pida «el cierre de» un mes: facturas de proveedores del mes a una hoja, ventas del mes, resumen con gastos, IVA soportado y ventas, y comprobaciones.
---

# Cierre de mes

Si no me dice el mes, pregúntalo antes de empezar. Sigue las normas de CLAUDE.md (fechas, euros, carpetas).

## Pasos

1. **Facturas del mes** (`facturas/`): una fila por PDF cuya fecha de factura sea de ese mes, con archivo, fecha,
   proveedor, NIF, número, base, IVA, total y nota. Las escaneadas se leen mirando la imagen. Los duplicados se
   marcan («DUPLICADA de …») y no suman. Las rectificativas se marcan e indican a qué factura corrigen.
2. **Ventas del mes** (`ventas/`): la hoja de ese mes, sea cual sea su formato (pestañas extra como «Feria», CSV,
   títulos encima, filas de TOTAL que no hay que volver a sumar). Total de líneas, unidades e importe.
3. **Resumen** en `resultados/cierre_AAAA-MM.xlsx`: hoja «Facturas», hoja «Ventas» y hoja «Resumen» con gastos
   (base), IVA soportado, total pagado y ventas del mes.

## Comprobaciones (obligatorias: dime el resultado de cada una)

- [ ] Hay una fila por cada PDF del mes, y ninguna de otro mes.
- [ ] En todas las filas, base + IVA = total (al céntimo).
- [ ] Los duplicados están marcados y no suman.
- [ ] Las ventas del mes coinciden con la fila TOTAL del archivo original, si la tiene.
- [ ] Dos facturas al azar coinciden con su PDF (dime cuáles).

Si alguna comprobación falla, **no lo arregles por tu cuenta**: dime qué ha fallado y espera.
