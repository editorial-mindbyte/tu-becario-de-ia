# Ficha del becario

**Encargo:** pasar las facturas de proveedores de 2026 a una hoja de cálculo para la gestoría.

**Con qué archivos:** la carpeta `facturas/` (PDF; dos están escaneados y no tienen texto).

**Cómo debe quedar:**
- `resultados/facturas_2026.xlsx`, una fila por archivo, con estas columnas: archivo, fecha, proveedor, NIF, número,
  base, IVA, total y nota.
- Fechas DD/MM/AAAA e importes con coma decimal.
- Al final, una fila con el total **sin** contar los duplicados.

**Qué no se toca:**
- Los PDF no se mueven, ni se renombran ni se borran.
- Si una factura está repetida, se marca en la nota («DUPLICADA de …»), pero no se quita de la hoja.

**Cómo sabré que está bien:**
- [ ] Hay una fila por cada PDF de la carpeta (61).
- [ ] En todas las filas, base + IVA = total.
- [ ] El duplicado está marcado y no suma en el total.
- [ ] Tres facturas elegidas al azar coinciden con su PDF (una de ellas, escaneada).

**¿Se va a repetir?** Sí, cada trimestre → al terminar, guardarlo como skill («cierre de mes», sección 7).
