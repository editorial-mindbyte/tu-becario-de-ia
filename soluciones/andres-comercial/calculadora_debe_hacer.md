# Clase 20 · Calculadora de gastos de viaje de Andrés: lo que debe hacer

Sale de `gastos_de_viaje.txt` y `rutas/rutas_habituales.xlsx`. Un archivo HTML que se abre con doble clic en el
navegador, sin instalar nada ni conexión.

- Elegir una ruta habitual (rellena los km) o escribir los km a mano.
- Gasóleo: km × 5,6 / 100 × precio (el precio se escribe en cada viaje; la casilla empieza vacía, porque cambia cada día).
- Comida 15 € por día fuera (salvo Valencia ciudad), hotel por noche (55-75 €), aparcamiento 6 €/día en Alicante y
  Murcia, cajas de muestras a 8 €.
- Peajes: 0 por defecto, con casilla para añadirlos.
- Total del viaje desglosado.

**Comprobación a mano:** Alicante, un día, sin hotel, con 1 caja de muestras y gasóleo a 1,645 €/l:
340 × 5,6 / 100 × 1,645 = 31,32 € + comida 15 € + aparcamiento 6 € + muestras 8 € = **60,32 €**.
