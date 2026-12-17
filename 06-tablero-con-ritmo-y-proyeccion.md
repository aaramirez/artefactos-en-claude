---
titulo: "Ejemplo 1: un tablero de indicadores con ritmo y proyección"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ejemplo 1: un tablero de indicadores con ritmo y proyección

*Es 20 de noviembre y Valeria Saavedra le pregunta a Tomás Quintero si el mes va a cerrar en la meta de US$8,5 millones. Tomás no quiere responder de memoria: le pide a Claude un tablero de ventas con avance contra la meta, ritmo necesario y proyección al cierre, y lo mejora en seis iteraciones. Este capítulo muestra cada prompt, cada resultado y cada error, con las cuentas a la vista para poder verificarlas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html.

Es **20 de noviembre** y **Valeria Saavedra**, la directora financiera de **Alimentos Ejemplo**, le hace a **Tomás Quintero** la pregunta de siempre: «¿Vamos a llegar a la meta del mes?». La meta son US$8,5 millones. Tomás tiene el archivo con las ventas de los primeros 20 días y no quiere responder con una cifra a ojo; quiere una pantalla, un **artefacto** (*artifact*: la página interactiva que Claude construye y que se abre junto a la conversación), que Valeria pueda abrir cuando quiera y que le diga **cuánto llevamos, cuánto deberíamos llevar, a qué ritmo hay que vender y dónde cerraríamos**. Es el momento de poner en práctica lo que viste en los [capítulos 2](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html) (cómo pedir) y [3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) (cómo iterar) con los datos del [capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html). Todos los datos son sintéticos (inventados), y así se dice en el propio tablero.

## El pedido de Tomás: avance, ritmo y proyección al cierre del mes, en una sola pantalla

Para entender qué le está pidiendo Valeria, piensa en un viaje en carretera. Debes recorrer 8,5 millones de kilómetros (dólares) en 30 días. Hoy es el día 20 y llevas 5,5 millones. ¿Vas bien? Depende de tres preguntas distintas:

- **¿Dónde debería ir ya?** Si vas a velocidad constante, en el día 20 deberías llevar dos tercios del camino: 5,667 millones. Esa es la **meta prorrateada** (*prorated target*): la parte de la meta que corresponde a los días transcurridos.
- **¿A qué velocidad tengo que ir de ahora en adelante?** Te faltan 3,0 millones en 10 días: 300 mil por día. Es el **ritmo necesario** (*required run rate*).
- **¿Dónde llego si sigo igual?** Si mantienes tu promedio de 275 mil por día, llegarás a 8,25 millones. Es el **ritmo de ejecución** (*run rate*) y su resultado es la **proyección al cierre** (*end-of-period projection*).

> **Imagínalo así.** Un tablero de ventas contra una meta mensual es el tablero de un auto en carretera: el kilometraje es lo acumulado, el kilometraje que «deberías llevar» a esta hora es la meta prorrateada, la velocidad que necesitas para llegar a tiempo es el ritmo necesario y la hora estimada de llegada es la proyección. Nadie conduce con un solo indicador.

*Diagrama: **Anatomía del tablero de Tomás.** Una maqueta rotulada de «Ventas · noviembre 2026»: arriba, el encabezado con el título y el filtro Región (Todas, Norte, Centro, Sur) y la línea «Datos al 20 de noviembre». Debajo, una fila de **tarjetas de indicador** (*KPI cards*: recuadros que muestran una cifra importante con su contexto): Acumulado, Meta prorrateada, Avance con su estado en texto, Ritmo necesario y Proyección al cierre. Abajo, el gráfico de barras por día con la línea de la meta, y un pie con «Cómo se calcula» y «Datos de ejemplo». Cada parte lleva un número y su nombre.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-1))

Todo eso cabe en una pantalla si se piensa antes qué decisión apoya: la que Valeria debe tomar es «¿hay que mover algo (promociones, un pedido grande, una campaña de Andrea) para llegar a la meta?». Un buen tablero no responde «¡cuántos datos!», responde «sí, hay que mover algo» o «no, vamos bien».

## El pedido inicial (*prompt*) y la primera versión: qué salió bien y qué no

Tomás sigue la plantilla del capítulo 2: propósito, datos, interacción y estilo, con los nombres de las partes de la página. Sube el archivo **CSV** (*Comma-Separated Values*, valores separados por comas) con 60 filas (20 días por tres regiones), se asegura de que Claude lo entendió (capítulo 4) y pide:

### Prompt para la IA: Prompt inicial: el tablero de ventas

```
Crea un artefacto con un tablero de ventas para Alimentos Ejemplo, titulado «Ventas · noviembre 2026». Lo va a mirar Valeria Saavedra, la directora financiera, para decidir si hay que mover algo para llegar a la meta del mes. Usa el CSV que subí (son datos sintéticos de ejemplo, con las columnas fecha, region y ventas_usd). La meta del mes es US$8,5 millones y el mes tiene 30 días. Muestra una tarjeta de indicador con las ventas acumuladas, la meta y el porcentaje de avance, un gráfico de barras con las ventas por día y un filtro de región (Todas, Norte, Centro, Sur). Debajo del título escribe «Datos de ejemplo, no son cifras reales». Antes de construir, dime cuántas filas leíste y cuánto suman las ventas.
```

Claude responde: «Leí 60 filas, de la región Norte, Centro y Sur, del 1 al 20 de noviembre, y las ventas suman US$5.500.000». Coincide con la cifra de control de Tomás y construye la primera versión. Estas son las cosas que salieron **bien**: el título y la advertencia de datos de ejemplo, el filtro con las cuatro opciones, el gráfico de barras por día y la tarjeta con el acumulado, US$5,50 M.

Y esta es la que salió **mal**, sin que nadie se equivocara: la tarjeta de avance dice **64,7 %** en rojo. Es 5,5 dividido entre 8,5, una cuenta perfecta. El problema es la comparación: se está midiendo lo que llevamos a mitad de camino contra la meta de todo el camino. Si Valeria ve ese 64,7 % en rojo sin más, entra en pánico un 20 de noviembre en que las ventas van a un ritmo razonable. **La cifra es correcta y es engañosa**, que es peor que una cifra equivocada.

Es el aprendizaje más importante del capítulo: Claude hizo lo que se le pidió («el porcentaje de avance»), no lo que Tomás quería («el avance contra lo que correspondía a estas alturas»). Esa diferencia entre lo que se pide y lo que se quiere es la razón de las iteraciones.

## Las tarjetas de indicador (KPI cards): valor, meta, avance y semáforo con significado, no solo con color

Una **tarjeta de indicador**, que ya viste en la maqueta, es un recuadro que muestra un número importante con su contexto. Su nombre en inglés, *KPI card*, viene de *Key Performance Indicator* (indicador clave de desempeño). Una buena tarjeta responde cuatro preguntas sin que nadie tenga que preguntar:

1. **¿Qué es?** La etiqueta («Avance contra la meta prorrateada»).
2. **¿Cuánto vale?** El valor grande («97,1 %»).
3. **¿Contra qué se compara?** La referencia («meta prorrateada: US$5,667 M»).
4. **¿Es bueno o malo?** El estado, escrito («Atrasado») y no solo coloreado.

El **semáforo** debe tener **significado** y **texto**. Las reglas que Tomás fija para el curso son:

| Estado | Condición | Texto de la tarjeta |
|---|---|---|
| Verde | avance ≥ 100 % | **En ritmo** |
| Ámbar | avance entre 95 % y 100 % | **Atrasado** |
| Rojo | avance menor que 95 % | **En riesgo** |

Decir el texto importa por dos razones. La primera: hay personas que no distinguen bien ciertos colores, y cualquiera los ve peor en una pantalla con reflejos o impresa en blanco y negro. La segunda: un color suelto no dice **qué hacer**. «Atrasado» sí lo dice. El [capítulo 13 de «Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) trata el color como único portador de información.

*Diagrama: **El semáforo: así no y así sí.** A la izquierda, «así no»: una tarjeta de avance con un círculo rojo y el número 64,7 %, sin etiqueta ni referencia. A la derecha, «así sí»: la tarjeta con la etiqueta «Avance contra la meta prorrateada», el valor 97,1 %, la referencia «Meta prorrateada US$5,667 M» y un recuadro ámbar con el texto «Atrasado» y un ícono. Debajo, la tabla de reglas: En ritmo con 100 % o más, Atrasado de 95 % a menos de 100 % y En riesgo por debajo de 95 %.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-2))

## El ritmo: avance contra meta prorrateada y ritmo necesario por día para cumplir (run rate, ritmo de ejecución)

Aquí están todas las cuentas del tablero. Los datos de entrada son **cuatro**: el acumulado, los días transcurridos, los días del mes y la meta. De ahí salen todas las cifras:

| Cifra | Cuenta | Resultado el día 20 |
|---|---|---|
| Meta prorrateada | 8,5 M × 20 ÷ 30 | **US$5,667 M** |
| Avance | 5,50 M ÷ 5,667 M | **97,1 %** (vas US$167 mil por debajo) |
| Promedio diario | 5,50 M ÷ 20 | **US$275 mil** |
| Ritmo necesario | (8,5 M − 5,50 M) ÷ 10 días que quedan | **US$300 mil por día** |
| Proyección al cierre | 5,50 M ÷ 20 × 30 | **US$8,25 M** (97,1 % de la meta) |

*Diagrama: **De cuatro datos a cinco cifras.** A la izquierda, cuatro cajas de entrada: acumulado US$5,50 M, días transcurridos 20, días del mes 30 y meta US$8,5 M. Flechas que se ramifican hacia cinco cajas de resultado, cada una con su cuenta: meta prorrateada (meta × transcurridos ÷ mes), avance (acumulado ÷ prorrateada), promedio diario (acumulado ÷ transcurridos), ritmo necesario ((meta − acumulado) ÷ días que quedan) y proyección (promedio diario × días del mes). A la derecha, el estado en texto que sale del avance.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-3))

Lee la tabla con calma: es la que Tomás pegará en su pedido para que Claude no tenga que adivinar ninguna fórmula. Fíjate en que el avance (97,1 %) y la proyección como porcentaje de la meta (97,1 %) son **el mismo número**: no es casualidad. Proyectar con el promedio diario es lo mismo que suponer que lo que falta se vende al ritmo de lo vendido, así que ambos cocientes coinciden.

Una nota sobre «ritmo»: la frase puede significar dos cosas distintas, y por eso el tablero muestra las dos. El **ritmo de ejecución** (*run rate*) es lo que llevas hecho por día; el **ritmo necesario** es lo que **tendrás** que hacer por día. Si el segundo es mayor que el primero (300 mil contra 275 mil), hay que acelerar. Eso es lo que Valeria necesita ver.

> **Laboratorio interactivo: Tablero en vivo**
>
> Mueve el día de corte y los datos de ventas de Alimentos Ejemplo (sintéticos) y mira cómo se actualizan el avance, el ritmo necesario, el semáforo y la proyección al cierre. Cambia el filtro de región y las ventas del último día. En el día 20 deberías ver las cifras de la tabla de arriba.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-lab-1

## La proyección lineal y el aviso sobre qué tan confiable es, qué supone y cuándo no vale

La proyección de la tabla se llama **lineal** porque supone una línea recta: cada día que falta se venderá, en promedio, lo mismo que el promedio de los días ya transcurridos. Es la más simple y la más usada, y sirve como primera respuesta. Pero **no es una predicción**: es una cuenta que depende de un supuesto. El tablero debe decirlo, y Tomás lo pide así: debajo de la tarjeta, en letra pequeña, «Supone que los días que faltan se venderá lo mismo que el promedio de los días transcurridos».

¿Qué tan confiable es? El propio mes de Tomás lo muestra. Mira cómo habría cambiado la proyección según el día en que se calculara:

| Día de corte | Acumulado | Proyección al cierre | Frente a la meta |
|---|---|---|---|
| 5 | US$1,38 M | US$8,28 M | 97,4 % |
| 10 | US$2,71 M | US$8,13 M | 95,6 % |
| 15 | US$4,02 M | US$8,04 M | 94,6 % |
| 20 | US$5,50 M | US$8,25 M | 97,1 % |
| 25 | US$6,91 M | US$8,29 M | 97,5 % |
| 30 (cierre) | US$8,30 M | US$8,30 M | 97,6 % |

La proyección se movió entre 8,04 y 8,30 millones: poco, porque las ventas de este mes son bastante parejas. Aun así, el día 15 el tablero habría mostrado «En riesgo» (94,6 %) y el cierre fue «Atrasado» (97,6 %): el semáforo dependió del día en que se mirara. En un mes con picos, promociones o un cierre fuerte, la diferencia sería mayor.

*Diagrama: **Acumulado, meta prorrateada y proyección.** Un gráfico de líneas del 1 al 30 de noviembre: la línea sólida del acumulado hasta el día 20 (US$5,50 M), la línea punteada de la meta prorrateada (recta hasta US$8,5 M al día 30), una línea de trazos que continúa el acumulado con el promedio diario hasta US$8,25 M (la proyección) y la línea real de los últimos 10 días hasta US$8,30 M. Una marca vertical en el día 20 y una flecha que muestra los US$167 mil de diferencia con la meta prorrateada.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-4))

Los casos en que la proyección lineal **no vale** son los que conviene advertir en el tablero:

- **Pocos días de datos.** Con tres días, cualquier pico se multiplica por diez.
- **Días que no se parecen.** Si los fines de semana se vende menos, un mes que empieza en lunes y otro que termina en sábado se proyectan distinto, aunque vendan igual.
- **Cambios que ya se saben.** Una promoción que empieza el día 25, un cierre de fábrica, un pedido grande que entra o no entra. La línea recta no sabe nada de eso.
- **Un dato malo.** Un día duplicado en el archivo infla el promedio y, con él, la proyección.

Por eso el tablero de Tomás escribe cómo se calcula, rotula la tarjeta como «Proyección lineal» y deja la decisión a Valeria. Es la diferencia entre mostrar un número y entregar una conclusión.

## Filtros, periodo y estado vacío, y seis iteraciones: de «hazlo más claro» a pedidos precisos, con el resultado de cada una

Con la primera versión en la mano, Tomás itera. Es el ciclo del capítulo 3: **un cambio por pedido, mirar, aprobar, seguir**. Estas son las seis iteraciones, con su pedido y su resultado, sin atajos.

*Diagrama: **Las seis iteraciones del tablero.** Una línea de tiempo con siete puntos: la versión 1 (prompt inicial) y las iteraciones 1 a 6. Debajo de cada punto, el cambio pedido y el resultado: 1 «Hazlo más claro» (cambió el estilo, no el problema), 2 meta prorrateada (avance 97,1 %), 3 ritmo necesario (US$300 mil por día), 4 proyección con su aviso (US$8,25 M), 5 semáforo con texto (Atrasado), 6 filtro de región y estado vacío. Una marca roja al principio, en el 64,7 %, y una verde al final.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-5))

**Iteración 1: el pedido vago.** Tomás ve el 64,7 % rojo y escribe lo primero que se le ocurre:

### Prompt para la IA: Iteración 1: «Hazlo más claro»

```
Hazlo más claro.
```

Resultado: Claude agranda las letras, aumenta el espacio entre las tarjetas y cambia un poco la paleta. El 64,7 % en rojo sigue ahí, ahora más legible. Claude interpretó «claro» como un cambio visual, porque eso es lo que la frase dice. Lección (capítulo 2): un pedido vago se cumple con el criterio de otro. Tomás revierte a la versión anterior (capítulo 3) y diagnostica antes de pedir.

**Iteración 2: la meta prorrateada.** Ahora sí, con la cuenta.

### Prompt para la IA: Iteración 2: comparar contra la meta prorrateada

```
La tarjeta de avance compara el acumulado con la meta de todo el mes y sale 64,7 %. Cambia el cálculo: compara el acumulado con la meta prorrateada al día de corte, que es la meta del mes multiplicada por los días transcurridos y dividida entre 30. Muestra la meta prorrateada en una tarjeta de indicador nueva, y deja la meta del mes como dato secundario en letra pequeña. No cambies nada más.
```

Resultado: el avance pasa a **97,1 %** y aparece una tarjeta «Meta prorrateada: US$5,667 M». El rojo se vuelve menos dramático, y el texto de la tarjeta aún no dice nada del estado: queda para la iteración 5.

**Iteración 3: el ritmo necesario.**

### Prompt para la IA: Iteración 3: ritmo necesario

```
Agrega una tarjeta de indicador «Ritmo necesario» que muestre cuánto hay que vender por día en los días que quedan para llegar a la meta del mes: (meta del mes − acumulado) dividido entre los días que quedan. Al lado, muestra el promedio diario hasta hoy para compararlos. Si no quedan días, escribe «Mes cerrado». No cambies nada más.
```

Resultado: «Ritmo necesario: US$300 mil por día» y, al lado, «Promedio diario: US$275 mil». La diferencia salta a la vista: hay que vender 25 mil más por día. La parte «Mes cerrado» es un **estado especial** que Tomás anticipó: el día 30 no quedan días y dividir entre cero daría un error.

**Iteración 4: la proyección y su aviso.**

### Prompt para la IA: Iteración 4: proyección al cierre

```
Agrega una tarjeta de indicador «Proyección al cierre (lineal)»: el promedio diario hasta hoy multiplicado por 30. Muestra también qué porcentaje de la meta del mes representa. Debajo, en letra pequeña, escribe: «Supone que los días que faltan se venderá lo mismo que el promedio de los días transcurridos». Agrega una sección plegable «Cómo se calcula» con las fórmulas de las cuatro tarjetas. No cambies nada más.
```

Resultado: «US$8,25 M · 97,1 % de la meta», con el aviso y un acordeón con las fórmulas. Esta iteración es la que más le sirve a Valeria: no solo ve la cifra, ve **de dónde sale**.

**Iteración 5: el semáforo con texto.**

### Prompt para la IA: Iteración 5: semáforo con texto

```
En la tarjeta de avance, agrega un estado con texto y color: «En ritmo» (verde) si el avance es 100 % o más, «Atrasado» (ámbar) si está entre 95 % y menos de 100 %, y «En riesgo» (rojo) si es menor que 95 %. El texto debe verse siempre, aunque la persona no distinga los colores. No cambies nada más.
```

Resultado: la tarjeta de avance muestra «97,1 % · **Atrasado**» en ámbar. Es la cifra que, con las demás tarjetas, le dice a Valeria lo que Tomás sabe: vamos un poco atrás y hay que acelerar.

**Iteración 6: el filtro de región y el estado vacío.**

### Prompt para la IA: Iteración 6: filtro de región y estado vacío

```
Haz que el filtro de región (Todas, Norte, Centro, Sur) recalcule todas las tarjetas y el gráfico. Supón que la meta de cada región es su parte de los US$8,5 millones: Norte 40 %, Centro 35 % y Sur 25 %, y escríbelo en «Cómo se calcula». Si no hay ventas para la selección, muestra un estado vacío con el mensaje «Aún no hay ventas en este periodo» y un botón «Ver todas las regiones». No cambies nada más.
```

Resultado: el filtro funciona, el tablero declara el supuesto de las metas por región y, si se cambia a un periodo sin ventas, aparece el **estado vacío** (el mensaje y el botón «Ver todas las regiones») en lugar de números en cero que parecerían un desastre. Es el estado que casi nadie pide y que más preguntas ahorra.

Tomás pidió seis cambios y ninguno rompió a los demás porque cada pedido cerraba con «no cambies nada más». Si el filtro hubiera estropeado el semáforo, habría sabido que fue la iteración 6.

> **Laboratorio interactivo: Las seis iteraciones**
>
> Avanza una iteración por vez y mira qué cambia en el tablero y qué frase del prompt lo causó. Retrocede para comparar con la versión anterior. La lectura te dice, en cada paso, qué cifra apareció o cambió y qué cuenta la produce.
>
> Los resultados de Claude son un ejemplo preparado de antemano: una IA real puede responder distinto al mismo pedido. Los tableros se dibujan con datos sintéticos de Alimentos Ejemplo al 20 de noviembre.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-lab-2

## Verificar los cálculos: reproducir tres cifras en una hoja de cálculo antes de compartir

Un tablero hecho por una inteligencia artificial (IA, *artificial intelligence*) **no se comparte sin verificar**. El motivo no es desconfianza: es que un error de cálculo con aspecto profesional es muy convincente. La verificación es una tarea corta: reproducir en una hoja de cálculo tres cifras del tablero con los mismos datos. Tomás elige:

1. La **meta prorrateada** (US$5,667 M).
2. El **avance** (97,1 %).
3. La **proyección al cierre** (US$8,25 M).

Con ellas basta, porque las otras dos (ritmo necesario y promedio) usan los mismos ingredientes. Si una de las tres no coincide, **no se comparte** hasta saber por qué. La pregunta útil es qué ingrediente cambió: los días transcurridos, el total del mes o el acumulado.

### Práctica (en el navegador): Reproduce el avance y la proyección en una hoja de cálculo

Vas a verificar con una hoja de cálculo (la que ya tengas o LibreOffice Calc) las cifras del tablero de Tomás con los mismos datos de ejemplo, sin Claude de por medio. Son ventas sintéticas, no hay datos reales.

1. En una hoja nueva, pega estas 20 ventas diarias totales (días 1 al 20 de noviembre, en dólares) en la columna A, de A1 a A20:

```
189980
312260
301500
307400
268460
267920
231780
202260
324540
303020
302100
294960
288500
231320
193360
317140
284600
305620
282280
291000
```

2. En C1 escribe `=SUM(A1:A20)` (el acumulado). En C2, `=8500000*20/30` (la meta prorrateada). En C3, `=C1/C2` y dale formato de porcentaje (el avance).
3. En C4 escribe `=C1/20*30` (la proyección al cierre) y en C5, `=(8500000-C1)/10` (el ritmo necesario por día).
4. Compara con el laboratorio «Tablero en vivo» en el día 20 y con la tabla de esta sección.

**Qué observar:** que tus cifras coinciden con las del laboratorio (5.500.000; 5.666.667; 97,1 %; 8.250.000; 300.000) o dónde difieren. Si no coinciden, mira primero cuántas filas pegaste (deben ser 20) y si la hoja leyó los números como números y no como texto (capítulo 4).

> **Laboratorio interactivo: Caza al error**
>
> El tablero de esta pantalla trae tres cálculos mal hechos y tres bien hechos. Compáralos con la hoja de control de abajo, marca las tarjetas que sospechas y pulsa «Comprobar». El laboratorio te dice cuáles acertaste, cuáles son falsas alarmas y qué fórmula falló.
>
> Los errores son de los tipos que aparecen en tableros hechos con IA, preparados de antemano. Los datos son sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-lab-3

## Dónde está el límite: cuándo el tablero deja de ser artefacto y pasa a una herramienta de BI (el tema a fondo está en «Tableros de indicadores»)

Este tablero es un buen artefacto porque es **pequeño, de una sola persona y de datos que se suben**. Deja de serlo cuando aparecen otras necesidades:

| Pregunta del mapa | Si la respuesta es no, qué hace falta |
|---|---|
| ¿Lo usan pocas personas? («Lo van a usar 200 personas con permisos distintos») | Control de acceso por persona y por región |
| ¿Los datos caben en un archivo? («Los datos tienen millones de filas») | Un almacén de datos: se excede el límite de almacenamiento del artefacto |
| ¿Alguien puede subirlos cuando cambien? («Quiero que se actualice solo cada día») | Una carga automática de datos, que un artefacto no hace por sí solo (capítulo 5) |
| ¿Basta una versión para un equipo? («Debe ser una sola fuente de verdad en toda la empresa») | Una sola fuente de verdad y un equipo que la cuide |
| ¿Nadie pide saber quién vio qué? («Auditoría pide saber quién vio qué») | Registros de acceso |

*Diagrama: **¿Artefacto o herramienta de BI?** Un mapa de decisión con cinco preguntas en cascada: ¿lo usan pocas personas?, ¿los datos caben en un archivo?, ¿alguien puede subirlos cuando cambien?, ¿basta una versión para un equipo?, ¿nadie pide saber quién vio qué? Si todas son sí, el camino es «Artefacto». Si alguna es no, el camino es una herramienta de BI de la empresa, con la razón al lado: control de acceso, millones de filas, carga automática, una sola fuente de verdad o registros de acceso. Una flecha de retorno: el artefacto sirve de prototipo para pedirle el tablero al área de BI.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-6))

El camino más sano, a veces, es **las dos cosas**: el artefacto como prototipo. Tomás construye en una tarde el tablero que Valeria quiere, ella lo prueba, ajusta qué indicadores necesita de verdad, y esa versión, ya validada, es el pedido que se le entrega al equipo que mantiene las herramientas de **BI** (*Business Intelligence*, inteligencia de negocios) de la empresa. Las herramientas del mercado que cumplen ese papel, como Power BI, Tableau o Looker Studio, aparecen aquí solo como ejemplos públicos. El tema a fondo (ritmo, tendencia y proyección, y cómo se gobiernan los indicadores) está en el curso [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/temario.html), en preparación.

> **En la práctica.** Un tablero hecho con ayuda de una IA por alguien que no programa es posible, pero tiene un riesgo: nadie los audita. Una costumbre simple de equipos de datos lo reduce: cada tablero lleva su **dueño**, su **fecha de datos** y su **lista de fórmulas** a la vista. Es lo que hizo Tomás con «Cómo se calcula» y «Datos al…». Si el tablero sobrevive a su dueño, quien lo herede sabrá qué hace.

### Pruébate

- **Las ventas acumuladas al día 20 son US$5,50 M y la meta del mes US$8,5 M. ¿Por qué decir «avance 64,7 %» engaña?**
  Respuesta: Porque compara lo vendido en 20 días con la meta de 30. Hay que compararlo con la meta prorrateada (8,5 × 20/30 = 5,667 M): el avance es 97,1 %.
- **¿Cuál es el ritmo necesario el día 20 y qué significa?**
  Respuesta: (8,5 − 5,5) ÷ 10 = US$300 mil por día. Es lo que hay que vender cada día que queda; como el promedio es 275 mil, hay que acelerar.
- **¿Qué supone la proyección lineal y cuándo no vale?**
  Respuesta: Supone que lo que falta se vende al promedio de lo ya vendido. No vale con pocos días de datos, con días muy desiguales, con cambios conocidos (promociones) o con datos malos.
- **¿Por qué el semáforo lleva texto («Atrasado») y no solo color?**
  Respuesta: Porque el color solo no lo ve toda la gente y no dice qué hacer; el texto es la conclusión.
- **¿Qué tres cifras verifica Tomás antes de compartir y por qué bastan?**
  Respuesta: La meta prorrateada, el avance y la proyección, porque las demás usan los mismos ingredientes. Si alguna no coincide, no se comparte hasta saber por qué.

La idea clave: **Un tablero hecho con IA se pide con sus fórmulas a la vista y se verifica antes de enseñarlo: el ritmo y la proyección son cuentas que se pueden reproducir.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **estacionalidad** en una serie de ventas y por qué rompe la proyección lineal?
   Pista: busca «estacionalidad series de tiempo ventas».
2. ¿Qué es una **media móvil** y cómo suaviza los picos de un indicador diario?
   Pista: busca «media móvil explicación para no estadísticos».
3. ¿Qué es un **intervalo de confianza** y por qué una proyección responsable lo acompaña con un rango?
   Pista: busca «intervalo de confianza qué significa».
4. ¿Qué es un **almacén de datos** (*data warehouse*) y por qué las herramientas de BI lo usan como fuente?
   Pista: busca «qué es un data warehouse».
5. ¿En qué se diferencia un indicador **de resultado** (*lagging*) de uno **adelantado** (*leading*)?
   Pista: busca «leading vs lagging indicators».

### Para saber más

- [Anatomía de una página web: accesibilidad y el color como único portador de información](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) · curso hermano
- [Tableros de indicadores: ritmo, tendencia y proyección (en preparación)](https://aaramirez.github.io/tableros-de-indicadores/temario.html) · curso hermano
- [Qué son los artefactos y cómo usarlos: ayuda oficial de Anthropic (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación del producto
- [WebAIM: verificador de contraste (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta
