# Café Origen · Semana 1: analítica de ventas

Proyecto desarrollado en JavaScript con Node.js para analizar registros de ventas de Café Origen y estudiar el rendimiento de distintos algoritmos.

## Objetivo

Practicar arreglos, objetos, funciones, métodos de JavaScript, generación de datos, medición de operaciones y complejidades de tiempo y memoria (Big O).

## Requisitos

- Node.js instalado.
- Una terminal ubicada en la carpeta raíz del repositorio.

## Cómo ejecutar

Desde la carpeta principal de Café Origen:

    node src/explorar.js
    node src/verificar.js
    node src/reporte.js

### MiniRetos 5 a 8

Generar ventas de prueba:

    node src/generador.js

Contar las operaciones de las funciones:

    node src/medir.js

Medir el reporte de clientes recurrentes:

    node src/medir-recurrentes.js

Comparar las dos versiones del total por ciudad:

    node src/probar-ciudades.js

Medir las funciones del motor y obtener proyecciones:

    node src/medir-informe.js

**Nota:** la medición de clientes recurrentes puede ejecutar una prueba de 100.000 ventas y tardar más de un minuto. Sus tiempos dependen del equipo y de los datos aleatorios.

## Archivos principales

- **src/datos.js:** conjunto original de 12 ventas.
- **src/analitica.js:** funciones principales de analítica.
- **src/reporte.js:** reporte de ventas.
- **src/generador.js:** generación de ventas ficticias.
- **src/instrumentadas.js y src/medir.js:** conteo de operaciones.
- **src/recurrentes.js y src/medir-recurrentes.js:** búsqueda y medición de clientes recurrentes.
- **src/ciudades.js y src/probar-ciudades.js:** comparación de dos estrategias de cálculo por ciudad.
- **src/medir-informe.js:** mediciones para el informe técnico.
- **bitacora.md:** registro de las actividades y aprendizajes.
- **RENDIMIENTO.md:** análisis técnico de complejidad temporal, memoria, mediciones, proyecciones y riesgos.

## Documentación

**Guía para estudiar el código:** [GUIA_DEL_CODIGO.md](GUIA_DEL_CODIGO.md) explica qué hace cada archivo JavaScript, cómo funcionan sus funciones principales, qué reciben, qué devuelven y cómo probarlos.

Consulta **RENDIMIENTO.md** para el informe técnico de la versión v0.2. Las mediciones son experimentales y las proyecciones son estimaciones, no garantías de ejecución.


## Semana 1 — Día 3 (MiniRetos 9–12)

Completados los ejercicios de optimización con Set y Map, catálogo y frecuencias, ventana deslizante y dos punteros, reporte v1.0 y pruebas. Los Días 1 y 2 permanecen disponibles.

Desde la raíz del repositorio:

```bash
node src/pruebas-dia3.js
node src/medir-dia3.js
node src/medir-semana.js
node src/medir-versiones.js
node src/reporte.js 100000
```

Para estudiar el código, consulta [README_DIA3.md](README_DIA3.md) y [GUIA_DIA3.md](GUIA_DIA3.md). Las trazas y los resultados de pruebas están en [BITACORA_DIA3.md](BITACORA_DIA3.md) y [RENDIMIENTO_DIA3.md](RENDIMIENTO_DIA3.md).


## Guía completa de la Semana 1

[Estudia los 12 MiniRetos](GUIA_ESTUDIO.md) por objetivo, archivo, pasos, pruebas y preguntas de sustentación.

## Procedencia y evidencias

Esta versión se preparó con apoyo de IA a partir del [proyecto original Café Origen](https://github.com/Ramael-L/Cafe-origen/tree/d5ca191). Los commits por MiniReto documentan esta organización posterior, no las fechas ni la autoría del trabajo original. La revisión de pares del MiniReto 8 queda pendiente de registrar.

# Café Origen — Día 3 completo (MiniRetos 9 a 12)

Se añaden archivos de Día 3 **sin borrar los Días 1 y 2**. El repositorio original sigue siendo `Cafe-origen`.

## Uso

Desde la raíz del repositorio, con Node.js 18 o posterior:

```bash
node src/pruebas-dia3.js
node src/medir-dia3.js
node src/medir-semana.js
node src/medir-versiones.js
node src/reporte.js
node src/reporte.js 100000
```

## MiniRetos

- **9:** `optimizar-recurrentes.js` (Set y Map); versión original queda en `recurrentes.js`.
- **10:** `catalogo.js` y `comercial.js`; combos por pares y Map, estrellas por ciudad y cliente único.
- **11:** `semana.js`; fuerza bruta y ventana deslizante, dos punteros para el presupuesto.
- **12:** `reporte.js` v1.0 y `medir-versiones.js`, comparación de la versión anterior con la ampliada.

## Archivos importantes

El reporte conserva las cuatro secciones originales y añade resumen por día, clientes recurrentes, producto estrella, combo, cliente para cupón y mejor semana. Las cifras de **mejor semana** corresponden a la serie de 30 días dada por el profesor, no a los registros generados.

Para estudiar cada línea, consulta `GUIA_DIA3.md`. Las trazas y la tabla se recogen en `BITACORA_DIA3.md` y `RENDIMIENTO_DIA3.md`.

**Conservación:** el código original anterior de `src/reporte.js` se reemplaza únicamente para integrar el Día 3; sus cuatro análisis se reproducen en `src/reporte-v01.js` como referencia de medición. La implementación no finge un commit histórico por cada MiniReto. La revisión real por un compañero no se inventa.
