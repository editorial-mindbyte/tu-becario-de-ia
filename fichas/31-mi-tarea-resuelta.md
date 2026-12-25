# Ficha del becario · ejemplo resuelto (clase 31)

> Una tarea de verdad de un alumno tipo: **Marisa, que lleva la contabilidad de una academia de idiomas.** Cada
> lunes pasa a mano las bajas y altas de alumnos de los correos a una hoja, y le lleva una hora.

**Encargo:** pasar a la hoja de alumnos las altas y bajas que llegan por correo durante la semana.

**Con qué archivos:**
- `correos/` (los correos de la semana, guardados desde el programa de correo como .eml).
- `alumnos_2027.xlsx` (la hoja de siempre: nombre, grupo, fecha de alta, fecha de baja, cuota).

**Cómo debe quedar:**
- Las altas, como filas nuevas al final, con la fecha del correo como fecha de alta y la cuota que paga su grupo.
- Las bajas, con la fecha del correo como fecha de baja, en su fila (sin borrar la fila).
- Una hoja nueva «Cambios de la semana» con lo que se ha tocado.
- El resultado en `resultados/alumnos_2027.xlsx`; el original no se toca.

**Qué no se toca:**
- No se borra ningún alumno.
- Si un correo no deja claro quién es (dos alumnos con el mismo nombre, un grupo que no existe), se apunta en
  «Revisar» y no se cambia nada.
- Los cambios de grupo y las consultas también van a «Revisar»: los decide Marisa.

**Antes de empezar:** son datos personales de los alumnos, y aquí los nombres hacen falta. Marisa pide permiso a la
academia antes de usarlos con Claude. Si le dicen que no, elige otra tarea.

**Cómo sabré que está bien:**
- [ ] Filas antes + altas = filas después.
- [ ] Cada correo de la carpeta aparece en «Cambios de la semana» o en «Revisar».
- [ ] Ningún alumno ha perdido datos (comparar 3 al azar con el original).
- [ ] Las bajas tienen fecha y siguen en la hoja.

**¿Se va a repetir?** Sí, cada lunes → al terminar, convertirlo en **skill** («altas y bajas de la semana»):
cada semana los correos son distintos y hay que leerlos, así que no sirve un botón. Si además quiero que se haga
sola, una **tarea programada de Claude** los lunes a las 8:00 (clase 26).
Cada lunes se parte de la última hoja revisada, no de la antigua; si no, se pierden los cambios de la semana anterior.

---
Cómo se usa: modo Plan → «Lee esta ficha, pregúntame lo que no esté claro y propón un plan» → aprobar → hacer →
«Revisa el resultado con las comprobaciones de la ficha».
