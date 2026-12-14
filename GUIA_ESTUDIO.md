# Café Origen · Guía de estudio de los 12 MiniRetos

Este repositorio es una copia de estudio asistida por IA del proyecto original [Café Origen](https://github.com/Ramael-L/Cafe-origen), en su revisión `d5ca191`. La portada de Algoritmia 2 menciona PSeInt, pero los enunciados detallados de los MiniRetos especifican archivos JavaScript y comandos Node.js. Se siguieron los enunciados detallados. La revisión de pares del reto 8 y una sustentación personal deben realizarse y registrarse por separado: no se simularon.

Desde la raíz del proyecto, comprueba `node --version`, ejecuta `node src/explorar.js`, `node src/verificar.js` y `node src/pruebas-dia3.js`. No se necesita instalar dependencias. En cada reto predice primero el resultado; luego ejecútalo y explica la diferencia.

## Día 1 · Construir la analítica

### 1. Primer tueste: datos y exploración
**Abre:** [datos.js](src/datos.js), [explorar.js](src/explorar.js) y [bitácora](bitacora.md).
- Cada objeto es una venta, no un producto. `id` es su identificador; `fecha` se guarda en ISO; `cliente`, `producto` y `ciudad` son textos; `cantidad` y `precio` son números. El precio es unitario.
- `require('./datos')` importa el arreglo exportado. `length` cuenta registros, `ventas[0]` es el primero y `ventas[ventas.length - 1]` el último. `console.table` no altera los datos.
- Ejecuta `node src/explorar.js`. Debes encontrar 12 registros y detectar variantes de ciudad, una cantidad cero y clientes repetidos.
- **Sustenta:** ¿por qué dos compras del mismo cliente no son un registro duplicado?

### 2. Los números del día: ciclos manuales
**Abre:** [analitica.js](src/analitica.js), antes del bloque de métodos.
- `valorVenta` combina cantidad × precio; 2 bolsas a 42.000 dan 84.000. `totalVendido` suma pesos, `unidadesVendidas` suma unidades y `ventaMayor` compara cada valor con el máximo anterior.
- `ticketPromedio` divide por compras con cantidad positiva y devuelve cero si no hay compras válidas. `ventasPorCiudad` filtra después de normalizar textos. `ventaMayor([])` no devuelve una venta ficticia: devuelve `null`.
- Traza la suma de ventas de 84.000 y 26.000: acumulador 0 → 84.000 → 110.000. Ejecuta `node src/verificar.js`.
- **Sustenta:** ¿por qué inicializar el máximo con la primera venta y no con un precio arbitrario?

### 3. Del ciclo al método: agrupaciones y ranking
**Abre:** [analitica.js](src/analitica.js) desde `totalVendidoM` y [verificar.js](src/verificar.js).
- `map` transforma, `filter` selecciona, `reduce` resume. `totalPorCiudad` suma dinero por clave; `unidadesPorProducto` suma unidades. `topProductosPorValor` agrupa antes de ordenar y corta con `slice`.
- Si las ventas de A son 3 y 4 pesos y las de B son 6, A gana con 7: no se ordenan transacciones individuales. Verifica Medellín = 356.000 con la muestra; comprueba que los identificadores siguen en el mismo orden.
- **Sustenta:** ¿qué pasaría si se llamara `sort` directamente sobre el arreglo original?

### 4. Reporte v0.1 y depuración
**Abre:** [reporte-v01.js](src/reporte-v01.js), [reporte.js](src/reporte.js) y la bitácora.
- La referencia v0.1 reúne resumen, ciudades, unidades y top. El reporte final también usa `ventasDelDia`; sin registros para una fecha, lista vacía y promedio cero.
- Ejecuta `node src/reporte.js`. Sigue la estrategia: reproducir → aislar el menor caso → comparar entradas → arreglar → repetir pruebas. Bogotá y sus variantes deben agruparse; un día vacío no debe mostrar `NaN`.
- **Sustenta:** ¿qué caso concreto te permite comprobar que el filtro por fecha no dividió por cero?

## Día 2 · Medir, no adivinar

### 5. ¿Cuánto cuesta cada reporte?
**Abre:** [generador.js](src/generador.js), [instrumentadas.js](src/instrumentadas.js), [medir.js](src/medir.js).
- El generador construye entradas nuevas. Las versiones instrumentadas incrementan un contador dentro de un paso elegido. El contador no significa milisegundos.
- Ejecuta `node src/medir.js`. Lee resultados para 100, 1.000, 10.000 y 100.000. Una primera posición es O(1); un recorrido íntegro es O(n). Compara factores entre filas.
- **Sustenta:** ¿por qué medir operaciones y tiempo sirve para preguntas distintas?

### 6. El reporte que se volvió lento
**Abre:** [recurrentes.js](src/recurrentes.js), [medir-recurrentes.js](src/medir-recurrentes.js) y [RENDIMIENTO.md](RENDIMIENTO.md).
- La versión original compara compras entre sí; dos ciclos recorren pares. Inspecciona además el trabajo de buscar si un cliente ya fue agregado. No prometas un tiempo concreto sin medir la distribución real.
- En una tabla con C01, C02, C01, indica qué pares se comparan y por qué C01 se devuelve una sola vez. Usa la comparación acotada en `node src/medir-dia3.js`; la prueba original extensa puede tardar.
- **Sustenta:** si multiplicas n por 10, ¿cómo crece el número de pares?

### 7. Tiempo, memoria y cadenas de métodos
**Abre:** [ciudades.js](src/ciudades.js), [probar-ciudades.js](src/probar-ciudades.js).
- `totalCiudadCadena` filtra, transforma y suma; crea arreglos intermedios. `totalCiudadUnaPasada` mantiene solo el acumulador. Ambas inspeccionan las ventas en tiempo lineal bajo la misma normalización.
- Ejecuta `node src/probar-ciudades.js`. Predice el total para una ciudad inexistente y verifica igualdad. Si m ventas pasan el filtro, los intermedios usan O(m) frente a O(1) espacio auxiliar del ciclo, sin contar la entrada.
- **Sustenta:** ¿cuándo preferirías la cadena aunque ocupe más memoria?

### 8. Analítica v0.2: informe de rendimiento
**Abre:** [RENDIMIENTO.md](RENDIMIENTO.md), [medir-informe.js](src/medir-informe.js) y [RENDIMIENTO_DIA3.md](RENDIMIENTO_DIA3.md).
- Distingue n (ventas), p (productos) y c (ciudades). Leer el arreglo cuesta O(n); ordenar p productos añade O(p log p); los diccionarios dependen de la cantidad de claves.
- Lee la tabla de riesgos y la proyección al millón: extrapola solo bajo el modelo de crecimiento y declara la suposición; los tiempos reales dependen de máquina, entrada y versiones.
- **Sustenta:** ¿qué función priorizarías optimizar, con qué evidencia? Pide a un compañero que contraste tu tabla con el código; documenta solo comentarios recibidos realmente.

## Día 3 · Elegir un algoritmo y lanzar

### 9. Clientes recurrentes en tiempo lineal
**Abre:** [optimizar-recurrentes.js](src/optimizar-recurrentes.js), [medir-dia3.js](src/medir-dia3.js).
- Con Set, `vistos` recuerda una primera compra y un segundo Set conserva recurrentes sin repetir. Con Map, cada ID apunta a un contador y se seleccionan valores mayores que 1.
- Traza C01, C02, C01, C01: recurrentes queda [C01]. Ejecuta `node src/pruebas-dia3.js` y `node src/medir-dia3.js`; la versión original se omite donde el costo no es razonable.
- **Sustenta:** ¿qué información conserva Map que Set no guarda?

### 10. Combos y frecuencias
**Abre:** [catalogo.js](src/catalogo.js) y [comercial.js](src/comercial.js).
- `comboRegalo` prueba pares; `comboRegaloMap` calcula `presupuesto - precio` y pregunta si el complemento ya apareció. Consultar antes de guardar impide reutilizar el mismo ítem.
- `productoEstrellaPorCiudad` cuenta apariciones por ciudad y producto; no es lo mismo que unidades vendidas. `primerClienteUnico` cuenta y vuelve a recorrer en el orden de entrada.
- Con 87.000 y un producto de 45.000, busca un complemento de 42.000. Prueba también 61.000 y un valor imposible con `node src/pruebas-dia3.js`.
- **Sustenta:** ¿por qué tener dos ocurrencias de un precio es distinto de usar dos veces una sola ocurrencia?

### 11. La mejor racha y el presupuesto exacto
**Abre:** [semana.js](src/semana.js), [medir-semana.js](src/medir-semana.js).
- `mejorSemanaBruta` recalcula k días por posición; `mejorSemana` resta el día que sale y suma el que entra. Con [8, 2, 7, 5] y k=2, las sumas son 10 → 9 → 12.
- `parMasCercano` ordena una copia y usa extremos: si la suma supera el presupuesto, mueve el extremo caro; si cabe, guarda el mejor y avanza el barato. El recorrido es lineal, pero ordenar antes cuesta O(n log n).
- Ejecuta `node src/medir-semana.js`. Antes de probar, predice qué devuelve la función al no encontrar un par.
- **Sustenta:** ¿por qué es válido descartar un extremo y en qué orden deben estar los precios?

### 12. Analítica Café Origen v1.0
**Abre:** [reporte.js](src/reporte.js), [pruebas-dia3.js](src/pruebas-dia3.js) y [medir-versiones.js](src/medir-versiones.js).
- La CLI interpreta el argumento como número de ventas sintéticas; sin argumento usa el conjunto original. La versión final usa Set/Map en el camino principal. El resumen por fechas e indicadores se alimenta de las ventas; el ejemplo de mejor semana y el combo usan datos de referencia separados.
- Prueba `node src/reporte.js`, `node src/reporte.js 0` y `node src/reporte.js 100000`. Un argumento negativo se rechaza; los tres casos válidos deben evitar `NaN`, `undefined` y ciudades duplicadas.
- **Sustenta:** ¿por qué no es correcto concluir que v1.0 siempre debe ser más rápida que v0.1? La primera calcula más secciones; compara cantidades de trabajo comparables.

## Guías complementarias
- [Explicación por archivo de los días 1 y 2](GUIA_DEL_CODIGO.md)
- [Estrategias, trazas y casos del día 3](GUIA_DIA3.md)
- [Bitácora base](bitacora.md) y [bitácora de optimización](BITACORA_DIA3.md)

## Recorrido de tres sesiones
1. **35 min:** sigue la traza de dos ventas y vuelve a escribir `totalVendido` sin mirar.
2. **40 min:** corre medidas; explica a otra persona un caso lineal frente a uno cuadrático.
3. **45 min:** resuelve primero un combo a mano, luego una ventana de dos días. Termina mostrando cómo se verifica el reporte a 100.000 ventas.
