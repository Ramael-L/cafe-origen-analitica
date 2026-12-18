# Café Origen · Semana 1: analítica de ventas

Proyecto en JavaScript con Node.js. Analiza ventas, mide el costo de los algoritmos y compara las soluciones iniciales con las optimizadas.

Ejecuta los comandos desde la raíz del repositorio con Node.js 18 o posterior. No necesitas instalar dependencias.

## Día 1 · v0.1: reporte de ventas

```bash
node -e 'console.log(require("./src/reporte-v01").generarReporte(require("./src/datos")))'
node src/verificar.js
```

El reporte calcula el total vendido, las unidades, el ticket promedio, la venta mayor, los totales por ciudad y el top 3 de productos por valor. La muestra contiene 12 registros: $985.000 vendidos y 21 unidades. Las decisiones sobre ciudades repetidas, cantidad cero y otros casos borde están en la [bitácora](bitacora.md).

## Día 2 · v0.2: análisis de rendimiento

```bash
node src/medir.js
node src/medir-informe.js
```

La tabla cuenta operaciones para 100, 1.000, 10.000 y 100.000 ventas. El [informe de rendimiento](RENDIMIENTO.md) explica Big O, memoria adicional y cómo se hicieron las mediciones.

## Día 3 · v1.0: optimización y comparación

```bash
node src/reporte.js
node src/pruebas-dia3.js
node src/medir-versiones.js
```

El reporte agrega análisis por fecha, clientes recurrentes, productos estrella, combos y mejor semana. Los MiniRetos 9–12 documentan el uso de `Set`, `Map`, ventana deslizante y dos punteros en la [bitácora](bitacora.md). El [informe](RENDIMIENTO.md) compara las versiones sobre los mismos datos: la búsqueda de recurrentes mejora, aunque el reporte v1.0 completo también hace más trabajo. La mejor semana usa la serie de 30 días del enunciado, no las ventas generadas.

## Procedencia y evidencias

Esta versión se preparó con apoyo de IA a partir del [proyecto original Café Origen](https://github.com/Ramael-L/Cafe-origen/tree/d5ca191). Los commits por MiniReto documentan esta organización posterior, no las fechas ni la autoría del trabajo original. La revisión de pares del MiniReto 8 queda pendiente de registrar.
