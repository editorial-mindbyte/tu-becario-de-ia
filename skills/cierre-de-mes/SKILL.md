---
name: cierre-de-mes
description: Prepara el cierre mensual para la gestoría, con las facturas de proveedores y las ventas de un mes en un Excel. Úsala cuando se pida el cierre de mes, el cierre de un mes concreto o los papeles del mes para la gestoría.
---

# Cierre de mes

Si no se ha dicho el mes, pregúntalo antes de empezar. Si el año no está claro, pregúntalo también.

## Reglas

- No toques los originales: nada de mover, renombrar, cambiar ni borrar en `facturas/` y `ventas/`.
- Si algo no cuadra o no se lee, dilo y no lo arregles. No inventes ni deduzcas importes.
- Si el Excel de ese mes ya existe, pregunta antes de reemplazarlo.

## Pasos

1. **Busca las facturas del mes.** Abre todos los PDF de `facturas/` y elige por la fecha de emisión que llevan dentro. No te fíes del nombre del archivo ni uses la fecha de vencimiento. Los escaneados no tienen texto: míralos como imagen.
2. **Saca los datos:** fecha, proveedor, número, base, IVA y total.
   - Al extraer el texto, los importes pueden salir descolocados respecto a sus etiquetas. Si hay duda, mira la página.
   - Repetida es la que tiene el mismo proveedor y número que otra, aunque el archivo se llame distinto. Anota «DUPLICADA de [archivo]» y no la sumes.
   - Las devoluciones van en negativo y sí se suman.
3. **Suma las ventas del mes** del archivo de `ventas/` que le toque (Excel o CSV).
   - Las columnas cambian de un mes a otro: localiza la del importe de cada línea, no la del precio por unidad.
   - Mira todas las hojas del archivo. No sumes la fila TOTAL como si fuera una venta.
   - Si hay líneas con fecha de otro mes, avisa.
   - Suma aparte lo vendido en la tienda y lo vendido por la web, según la columna que lo diga en cada línea (se llama «Canal», «Dónde» u otro nombre parecido). Si el archivo no trae ese dato, pon «sin dato» en los dos: no lo calcules ni lo deduzcas del producto, del total ni de otros meses.
   - Lo que no sea ni tienda ni web (por ejemplo, «Feria») o venga en blanco no lo metas en ninguna de las dos: sigue contando en el total, y avisa de cuánto suma.
4. **Guarda** `resultados/cierre-AAAA-MM.xlsx` (crea la carpeta si no existe) con tres hojas:
   - **resumen:** base, IVA y total de las facturas, total de ventas, ventas en tienda, ventas por la web (importe o «sin dato») y lista de avisos.
   - **facturas:** una fila por archivo, con archivo, fecha, proveedor, número, base, IVA, total y nota. Al final, la suma.
   - **ventas:** las líneas del mes y, al final, la suma.

   Fechas DD/MM/AAAA. Importes como números, con dos decimales y en euros.

## Comprobaciones

Hazlas con el Excel ya guardado, volviendo a abrirlo:

- En cada factura, base + IVA = total, al céntimo.
- La suma de la hoja ventas es igual a la del archivo original, calculada aparte. Si el archivo trae su propio TOTAL, compáralo también.
- Si hay dato de tienda y web, tienda + web + lo avisado aparte (feria, en blanco) = total de ventas.

Una factura que no cuadra o no se lee entera va en su hoja con la nota «REVISAR: [motivo]» y no se suma. Deja en blanco lo que no se lea. Si lo que no se lee es la fecha, no la metas en el mes: avisa.

## Al terminar

Di en pocas líneas dónde está el Excel, cuántas facturas hay, los totales y si las comprobaciones salen bien. Después, todo lo que haya que revisar, con el nombre del archivo y el motivo. Si se ha dejado algo sin sumar, dilo claramente. No envíes nada a la gestoría.
