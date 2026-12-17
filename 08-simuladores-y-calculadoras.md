---
titulo: "Ejemplo 3: simuladores y calculadoras financieras"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ejemplo 3: simuladores y calculadoras financieras

*Valeria Saavedra, la directora financiera de Alimentos Ejemplo, quiere responder una pregunta antes de que lo haga el comité: ¿qué pasa con el EBITDA si sube el precio y baja el volumen? Este capítulo muestra cómo se pide una calculadora de escenarios, un simulador de valor presente y una calculadora de retorno, cómo se hace que muestren sus fórmulas y por qué ninguna se usa para decidir sin contrastarla antes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html.

**Valeria Saavedra**, directora financiera de **Alimentos Ejemplo**, tiene una reunión de presupuesto en dos días. Marketing propone subir el precio de la caja de US$50 a US$52,50. Valeria necesita saber, con números y sin esperar una semana, qué pasa con el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización), que hoy es de US$20,0 M. Además, la gerencia estudia una línea de envasado nueva y quiere saber si la inversión vale la pena. **Tomás Quintero**, el analista de inteligencia de negocios, se lo pide a Claude, con un **pedido** (*prompt*, el texto que se le escribe), como un **artefacto** (*artifact*) que Valeria pueda mover con sus propias manos. Es el tercer ejemplo de la galería, después del [tablero](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) y del [árbol de valor](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html). Las cifras de la empresa son ficticias.

## El pedido de Valeria: ¿qué pasa con el EBITDA si sube el precio y baja el volumen?

Los pilotos entrenan en un simulador de vuelo antes de tocar un avión real. Mueven los controles, ven cómo reacciona la nave y se equivocan sin costo. Un **simulador** (*simulator*) financiero hace lo mismo con un negocio: se cambia una entrada, el modelo recalcula y se ve el efecto antes de decidir. Una **calculadora** (*calculator*) es el caso más simple, de una sola cuenta; un simulador junta varias.

> **Imagínalo así.** Un simulador financiero es un simulador de vuelo para las decisiones. No predice el futuro: enseña cómo se comporta el modelo cuando mueves los mandos. Si el modelo está mal hecho, el simulador te entrena para volar mal con mucha seguridad. Por eso este capítulo pide, a la vez, la herramienta y la forma de desconfiar de ella.

La cuenta de Valeria usa solo cuatro datos de la empresa: vende 2.000.000 de unidades a US$50; cada unidad cuesta US$25,50 de costos variables (material, producción y logística), de modo que la **contribución por unidad** (*unit contribution*), lo que deja cada unidad después de sus costos propios, es de US$24,50; y los costos fijos suman US$29,0 M. Con eso, el EBITDA es unidades × (precio − 25,50) − 29,0 M. Comprueba: 2.000.000 × 24,50 − 29,0 M = US$20,0 M.

Falta lo que más importa: qué pasa con las unidades cuando el precio cambia. La **elasticidad precio de la demanda** (*price elasticity of demand*) responde eso con un número: si vale −1,5, un precio 1 % más alto hace vender 1,5 % menos. Es un supuesto, no un dato; el curso [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) explica cómo se estima. En el ejemplo base vale **−1,5**.

Con eso, el caso de Valeria se resuelve a mano. El precio sube 5 % (US$52,50); el volumen baja 1,5 × 5 % = 7,5 %, a 1.850.000 unidades; cada unidad deja ahora 52,50 − 25,50 = US$27,00; el EBITDA es 1.850.000 × 27,00 − 29,0 M = **US$20,95 M**, o sea US$0,95 M más que hoy.

*Diagrama: **Anatomía del simulador de Valeria.** Tres columnas de izquierda a derecha. Entradas, que mueve la persona: el precio por unidad (US$52,50) y la elasticidad (−1,5), cada una con su deslizador (*slider*, la barra que se arrastra). Cálculo, con reglas fijas a la vista: la variación del volumen es la elasticidad por la variación del precio, y el EBITDA es unidades por contribución menos costos fijos. Resultados, que se recalculan solos: volumen de 1.850.000 unidades, contribución total de US$49,95 M y EBITDA de US$20,95 M. Debajo, tres pestañas: Resultado, Escenarios y Cómo se calcula.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-1))

## La calculadora de escenarios: entradas con deslizadores, resultados que se recalculan y límites razonables en cada control

Un simulador tiene tres partes, como una receta: **entradas** (lo que mueve la persona), **cálculo** (la regla que no cambia) y **resultados** (lo que se recalcula). Pedirlo bien es decir cuáles son las tres, con sus nombres y sus límites. El **deslizador** es el control ideal para un número dentro de un rango, y por eso conviene fijar el mínimo, el máximo y el paso de cada uno: un precio de US$5 o de US$5.000 no es una entrada «razonable», es un error esperando a pasar. Rara vez el primer pedido queda perfecto: cada vuelta de pedir, mirar y corregir es una **iteración** (*iteration*), y este capítulo hace cuatro.

### Prompt para la IA: Pedido inicial: el simulador de precio y volumen

```
Quiero un artefacto: un simulador de precio y volumen para Alimentos Ejemplo, una empresa ficticia. Los datos son de ejemplo y la página debe decirlo en un aviso. Lo usará Valeria Saavedra, directora financiera, para decidir si sube el precio.

Datos de partida: 2.000.000 de unidades al año a US$50; costo variable de US$25,50 por unidad; costos fijos de US$29.000.000. El EBITDA de partida es US$20.000.000.

Entradas (con deslizadores):
- Precio por unidad: de US$40 a US$65, de 0,50 en 0,50, empieza en US$50.
- Elasticidad de la demanda: de −3,0 a −0,5, de 0,1 en 0,1, empieza en −1,5.

Cálculo: variación del volumen = elasticidad × variación del precio (en porcentaje). Volumen = 2.000.000 × (1 + variación del volumen), y nunca menos de 0. Contribución por unidad = precio − 25,50. EBITDA = volumen × contribución por unidad − 29.000.000.

Resultados (tarjetas de indicador, *KPI cards*): precio, volumen, contribución total y EBITDA, cada una con su cambio frente al punto de partida.

Estilo: fondo crema, verde oscuro para el EBITDA, texto legible a 390 píxeles. Dólares con la forma US$20,95 M, porcentajes con un decimal y coma decimal.

Antes de construir, dime qué supuestos haces.
```

Claude devuelve una primera versión funcional, que Tomás revisa con la cuenta que ya sabe: con el precio en US$52,50 y la elasticidad en −1,5, el artefacto debe mostrar US$20,95 M. Si lo hace, esa es la primera prueba superada; si no, hay un error y se corrige antes de pedir nada más. Pruébalo en el laboratorio.

> **Laboratorio interactivo: Simulador de precio y volumen**
>
> Mueve el precio y la elasticidad y mira cómo cambian el volumen, la contribución y el EBITDA a la vez. La curva muestra el EBITDA a todos los precios con la elasticidad que elegiste; el punto es el precio actual. Prueba «El caso de Valeria: +5 %» (US$20,95 M), mira la pestaña «Escenarios» y cambia la elasticidad a −2,0 para ver cuándo subir el precio deja de convenir.
>
> Esquema simplificado de un artefacto con datos sintéticos de Alimentos Ejemplo. El modelo es lineal (variación del volumen = elasticidad × variación del precio) y solo sirve para cambios moderados de precio.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-lab-1

*Diagrama: **La cuenta del caso de Valeria, paso a paso.** Cinco cajas encadenadas de arriba hacia abajo. Precio: de US$50,00 a US$52,50 (+5 %). Volumen: de 2.000.000 a 1.850.000 unidades (−1,5 × 5 % = −7,5 %). Contribución por unidad: de US$24,50 a US$27,00. Contribución total: 1.850.000 × 27,00 = US$49,95 M. EBITDA: 49,95 M − 29,0 M de costos fijos = US$20,95 M.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-2))

## El prompt que declara las fórmulas: pedir que el artefacto las muestre en una pestaña «Cómo se calcula»

La mayor debilidad de una calculadora hecha con inteligencia artificial (*artificial intelligence*, IA) es que **se ve igual cuando está bien y cuando está mal**. Un número con dos decimales y buen formato no demuestra nada. La defensa es pedir que el artefacto **declare sus fórmulas**: que muestre, con los números de ese momento, cada paso de la cuenta. Así una segunda persona puede revisarlas sin leer código ni confiar en nadie.

### Prompt para la IA: Iteración 2: la pestaña «Cómo se calcula»

```
Mantén todo igual. Agrega unas pestañas encima de los resultados: «Resultado», «Escenarios» y «Cómo se calcula». En «Cómo se calcula» muestra, con los valores actuales de los deslizadores, cada paso con su fórmula en palabras y su resultado: variación del precio, variación del volumen, volumen, contribución por unidad y EBITDA. Debajo, una lista de «Supuestos» con tres líneas: el costo variable por unidad no cambia con el precio, los costos fijos no cambian, y la relación entre precio y volumen es lineal y solo sirve para cambios moderados de precio.
```

La lista de **supuestos** (*assumptions*) es tan importante como las fórmulas. Un simulador no dice «esto va a pasar»; dice «si estos supuestos son ciertos, esto pasa». La lista deja a la vista dónde puede fallar el modelo: aquí, que los costos fijos no cambien aunque el volumen caiga, y que la elasticidad sea la misma en todo el rango.

## El valor del dinero en el tiempo: una calculadora de valor presente neto (VPN) y de tasa interna de retorno (TIR) con flujos editables

La gerencia estudia una línea de envasado nueva: cuesta US$2,0 M hoy y deja US$0,6 M, 0,7 M, 0,8 M, 0,8 M y 0,7 M en los años 1 a 5. La suma de lo que entra es US$3,6 M, así que parece un buen negocio. Pero un dólar de dentro de cinco años no vale lo mismo que uno de hoy: con ese dólar de hoy se podría hacer otra cosa, o dejar de pedir prestado.

Piensa en un cheque posfechado: un cheque por US$100 que solo se puede cobrar dentro de un año vale menos que US$100 en la mano. Cuánto menos lo dice la **tasa de descuento** (*discount rate*), el rendimiento que se le exige al dinero; aquí, 12 % al año. Descontar es dividir cada flujo por 1,12 elevado al año en que llega. Con eso:

- El **valor presente neto** (**VPN**, *net present value*, NPV) es la suma de todos los flujos ya descontados, con la inversión (año 0) restando. Si es positivo, el proyecto rinde más que la tasa exigida. Aquí: **US$0,569 M**.
- La **tasa interna de retorno** (**TIR**, *internal rate of return*, IRR) es la tasa de descuento que haría el VPN igual a cero: el rendimiento propio del proyecto. Aquí: **22,5 %**, mayor que el 12 % exigido, por eso el VPN es positivo.
- El **período de recuperación** (*payback period*) es el tiempo en que los flujos acumulados cubren la inversión. Aquí: **2,9 años** (2 años y unos 10,5 meses).

*Diagrama: **La línea de envasado en una línea de tiempo.** Seis barras, una por año. El año 0 tiene una barra hacia abajo de −2,0 M (la inversión) y los años 1 a 5 tienen barras hacia arriba de 0,6, 0,7, 0,8, 0,8 y 0,7 M. Debajo, el valor presente de cada flujo al 12 %: 0,536, 0,558, 0,569, 0,508 y 0,397 M, que suman 2,569 M. Al restar la inversión de 2,0, el VPN es US$0,569 M. A los lados, la TIR de 22,5 % y la recuperación de 2,9 años.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-3))

Un artefacto de este tipo se pide con los **flujos editables**: un campo por año y un deslizador para la tasa.

### Prompt para la IA: Calculadora de VPN y TIR

```
Quiero un artefacto: una calculadora de valor presente neto (VPN) y tasa interna de retorno (TIR) para una línea de envasado nueva de Alimentos Ejemplo (empresa ficticia, datos de ejemplo).

Entradas: seis campos de texto para los flujos de los años 0 a 5, en millones de dólares (el año 0 es la inversión y va en negativo). Valores de partida: −2,0; 0,6; 0,7; 0,8; 0,8; 0,7. Un deslizador para la tasa de descuento, de 0 % a 30 %, de 0,5 en 0,5, empieza en 12 %.

Resultados: VPN, TIR y período de recuperación. Una tabla año por año con el flujo, el factor de descuento, el valor presente y el acumulado, y un gráfico de barras de los flujos con el acumulado encima.

Reglas: el año 0 no se descuenta. Acepta coma o punto decimal. Si un campo está vacío o no es un número, tómalo como 0 y avísalo en un mensaje visible. Si los flujos no cambian de signo, di «sin TIR». Si la inversión no se recupera, di «no se recupera».

Resultado esperado con los valores de partida: VPN US$0,569 M, TIR 22,5 %, recuperación 2,9 años.
```

Fíjate en la última línea: le dice a Claude la respuesta que debe dar. Es la forma más barata de comprobar su cuenta, y cuando no coincide, el error salta a la vista.

> **Laboratorio interactivo: VPN y TIR en vivo**
>
> Edita los flujos de la línea de envasado y la tasa de descuento, y mira el VPN, la TIR y la recuperación. Prueba el caso base (US$0,569 M, 22,5 %, 2,9 años), baja la tasa hasta 0 % para ver que el VPN es simplemente la suma, y usa «Solo tres años de flujos»: la inversión se recupera en 2,9 años, pero el VPN queda negativo. Recuperar la inversión no es lo mismo que crear valor.
>
> Esquema simplificado de un artefacto con datos sintéticos. Los flujos se escriben en millones de dólares; acepta coma o punto decimal y toma un campo vacío como 0 (y lo avisa). El año 0 se descuenta con factor 1.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-lab-2

### Práctica (en el navegador): Calcula el VPN de tres flujos y compáralo con el laboratorio

Usa la hoja de cálculo que ya tengas (Excel, Google Sheets, LibreOffice Calc) o una calculadora pública de VPN en el navegador, como la de [CalculatorSoup](https://www.calculatorsoup.com/calculators/financial/net-present-value-calculator.php). Los datos son de ejemplo: no uses cifras de tu empresa.

1. Escribe los flujos: año 0, −2,0; año 1, 0,6; año 2, 0,7; año 3, 0,8. Tasa de descuento: 12 %.
2. En la hoja de cálculo, usa la función de VPN (NPV en inglés; VNA o VAN en español, según el programa) sobre los flujos de los años 1 a 3, y luego resta la inversión de 2,0. Si usas la calculadora pública, lee sus instrucciones: algunas piden la inversión inicial aparte y otras la cuentan como el primer flujo.
3. En el laboratorio de arriba, usa «Solo tres años de flujos» y compara.
4. Calcula también la TIR (IRR) con la función de la hoja.

**Qué observar:** el resultado debe ser de unos −US$0,337 M, igual al del laboratorio. Fíjate en el supuesto escondido: la función de VPN de una hoja de cálculo descuenta el primer valor como si llegara al final del año 1, no hoy; por eso la inversión del año 0 se resta aparte. Si la metieras dentro de la función, el resultado saldría distinto, y ese es el tipo de diferencia de supuestos que hay que preguntarle a una calculadora, sea de una hoja, de una página pública o de un artefacto.

## Escenarios lado a lado: optimista, base y pesimista, y el riesgo de leer un solo número

El simulador da un número, y los números dan una sensación de certeza que no merecen. La elasticidad es la parte menos segura del modelo, y moverla un poco cambia la conclusión. Con el precio en US$52,50, hay tres escenarios habituales:

| Escenario | Elasticidad | Volumen | Unidades | EBITDA |
|---|---|---|---|---|
| Pesimista | −2,0 | −10 % | 1.800.000 | US$19,60 M |
| Base | −1,5 | −7,5 % | 1.850.000 | US$20,95 M |
| Optimista | −1,0 | −5 % | 1.900.000 | US$22,30 M |

El pesimista da US$19,60 M, **menos** de los US$20,0 M de partida. Es decir: según qué tan sensibles sean los clientes, subir el precio 5 % puede aumentar o disminuir el EBITDA, y el punto donde cambia la conclusión es una elasticidad de −1,85 aproximadamente. Quien solo lee el escenario base, o solo el optimista, no ve el riesgo.

*Diagrama: **Tres escenarios con el precio a US$52,50.** Tres barras horizontales con el EBITDA a partir de cero: pesimista (elasticidad −2,0, 1.800.000 unidades) US$19,60 M, base (−1,5, 1.850.000) US$20,95 M y optimista (−1,0, 1.900.000) US$22,30 M. Una línea vertical de puntos marca los US$20,0 M de partida: la barra pesimista queda a su izquierda, es decir, por debajo.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-4))

### Prompt para la IA: Iteración 3: los escenarios

```
Mantén todo igual. En la pestaña «Escenarios» muestra una tabla con tres filas (Pesimista, Base y Optimista) para el precio que esté elegido. Las elasticidades son −2,0, −1,5 y −1,0. Cada fila muestra elasticidad, volumen, unidades y EBITDA. Si el EBITDA de algún escenario es menor que el de partida (US$20,0 M), marca esa fila con la palabra «Por debajo de la partida» además del color.
```

La regla de oro es mostrar siempre un rango y decir qué supuesto lo mueve. Las dos cifras que Valeria llevaría a la reunión son el aumento de precio que deja el EBITDA igual que hoy y la elasticidad a partir de la cual subir el precio deja de convenir.

## Redondeo, decimales y formatos: dólares, porcentajes y puntos porcentuales sin confundirse

Una calculadora puede tener las cuentas perfectas y confundir al lector con el formato. Tres cuidados:

- **Redondea al mostrar, no en el medio.** Si el artefacto redondea el volumen a «1,85 M» y luego multiplica, el EBITDA se desvía. Las cuentas se hacen con todos los decimales y solo la pantalla redondea.
- **Una forma para cada unidad.** US$20,95 M (millones) o US$20.950.000, con coma decimal y punto de miles, la misma en todo el artefacto. Mezclar «20,95» con «20.95» en dos tarjetas hace dudar de ambas.
- **Porcentaje contra punto porcentual.** Si el margen bruto pasa de 40 % a 42 %, subió **2 puntos porcentuales** (*percentage points*, pp), y subió 5 % en relación con el valor de antes. Si la rotación de personal baja de 20 % a 15 %, bajó 5 pp, que es un descenso relativo de 25 %. Decir «bajó 5 %» sin aclarar es una trampa.

*Diagrama: **Punto porcentual contra porcentaje.** Dos ejemplos de Alimentos Ejemplo con barras de antes y después. Margen bruto de 40 % a 42 %: +2 puntos porcentuales y +5 % en relación con el valor de antes. Rotación de 20 % a 15 %: −5 puntos porcentuales y −25 % en relación con el valor de antes. Debajo, cuatro reglas de formato que se piden en el prompt: dólares con coma decimal, un decimal en los porcentajes, puntos porcentuales para diferencias de porcentajes y redondear solo al mostrar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-5))

Estas reglas se piden una vez, al principio, y valen para todo el artefacto:

### Prompt para la IA: Regla de formato para todo el artefacto

```
Usa coma como separador decimal y punto como separador de miles. Muestra los dólares como US$20,95 M (millones) cuando sean más de un millón y como US$24,50 cuando sean valores por unidad. Los porcentajes llevan un decimal y un espacio antes del signo (97,1 %). Cuando compares dos porcentajes entre sí, escribe la diferencia en puntos porcentuales (pp), no en por ciento. Haz todos los cálculos con todos los decimales y redondea solo al mostrar.
```

## Probar los casos extremos: cero, negativos, números enormes y celdas vacías

Una calculadora se prueba con lo que no debería recibir, porque ahí es donde las personas la usan: escriben una coma donde iba un punto, dejan un campo en blanco, escriben cero. La primera versión que entrega Claude suele manejar bien los valores normales, y los extremos los maneja «por accidente». Algunos ejemplos con el simulador de precio:

- **Campo vacío o texto:** la cuenta da «NaN» (*not a number*, no es un número), o peor, un número a medias.
- **Coma decimal:** «52,5» puede leerse como 52, y el EBITDA sale de otro precio sin que nadie lo note.
- **Precio 0 o negativo:** da un EBITDA de −US$156,5 M con cara de resultado serio.
- **Elasticidad positiva:** vende más al subir el precio, contra la experiencia.
- **Un cambio enorme:** con el precio en US$70 y elasticidad −3, el volumen sale negativo.

*Diagrama: **Seis valores raros y lo que hace cada versión.** Una tabla de tres columnas. Campo vacío: la versión 1 muestra NaN; la versión 2 pide escribir un precio. 52,5 con coma: la 1 lo lee como 52; la 2, como 52,5. Precio 0: la 1 muestra −156,5 M sin avisar; la 2 pide un precio mayor que 0. Precio −50: la 1 calcula como si nada; la 2 lo rechaza. Precio 70 con elasticidad −3: la 1 muestra volumen negativo; la 2 usa 0 unidades y avisa. Elasticidad +1,5: la 1 calcula sin avisar; la 2 la rechaza.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-6))

La solución es pedirlo. Una vez que la calculadora funciona con valores normales, se le pide a Claude que la pruebe contra lo raro:

### Prompt para la IA: Iteración 4: los casos extremos

```
Prueba el artefacto con estos valores y corrige lo que falle, sin cambiar nada más: campo vacío, texto en vez de número, coma decimal («52,5»), precio 0, precio negativo, precio muy alto, elasticidad positiva y elasticidad 0. Para cada caso inválido, no muestres ningún resultado y escribe un mensaje que diga qué corregir. Si el volumen calculado sale negativo, toma 0 y avisa. Si el precio queda por debajo del costo variable, calcula pero muestra un aviso. Al final, dime qué casos probaste y cómo quedó cada uno.
```

En el laboratorio verás las dos versiones. Antes de mirar el resultado de cada caso, decide: ¿la primera lo maneja bien, o se rompe? Parte del aprendizaje es descubrir que muchas veces se rompe **sin hacer ruido**.

> **Laboratorio interactivo: Pruebas de casos extremos**
>
> Elige un caso, decide si la versión 1 lo maneja bien o se rompe, y compara con la versión 2. También puedes escribir tus propios valores en los dos campos y ver las dos columnas. El marcador cuenta tus aciertos.
>
> La versión 1 es la primera que entregó Claude, sin pedir nada sobre valores raros; la versión 2 es la que sale después de pedir «prueba los casos extremos y avisa». Esquema simplificado con datos sintéticos de Alimentos Ejemplo (2.000.000 de unidades a US$50, costo variable de US$25,50 por unidad y costos fijos de US$29 M).
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-lab-3

## Una revisión de las fórmulas por una segunda persona o una segunda herramienta, antes de decidir con ella

Aun con las fórmulas a la vista y los extremos probados, la calculadora puede tener un error que nadie vio. El último paso, antes de que Valeria lleve un número al comité, es una **revisión independiente** (*independent review*): otra persona o otra herramienta que repite la cuenta por su cuenta. Cuatro comprobaciones, de menos a más trabajo:

1. **Un caso que ya conoces.** Con el precio y la elasticidad de partida, el EBITDA debe ser exactamente US$20,0 M.
2. **Una cuenta a mano.** La del caso de Valeria: US$20,95 M. Si el artefacto da otra cifra, hay un error.
3. **El sentido de los cambios.** Subir el precio con elasticidad −1,5 debe dar menos volumen y más contribución por unidad; ninguna de las dos puede moverse al revés.
4. **Una segunda herramienta.** La misma cuenta en una hoja de cálculo, con las fórmulas escritas por quien revisa.

Una segunda lectura de la IA (pedirle a Claude, en una conversación nueva, que revise las fórmulas del artefacto) puede encontrar errores, y vale la pena hacerla, pero no sustituye a una persona ni a la hoja de cálculo: comparte los puntos ciegos del modelo que escribió la primera versión. El [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) reúne estas comprobaciones en la lista de revisión que se pasa antes de compartir cualquier artefacto, y deja constancia de quién revisó qué y cuándo.

### Práctica (en el navegador): Reproduce el EBITDA de US$20,95 M en una hoja de cálculo

Usa la hoja que ya tengas, con los datos de ejemplo del curso.

1. En celdas separadas escribe: unidades de partida 2000000; precio de partida 50; costo variable por unidad 25,5; costos fijos 29000000; elasticidad −1,5; y el precio nuevo 52,5.
2. Calcula la variación del precio (precio nuevo ÷ precio de partida − 1), la del volumen (elasticidad × variación del precio) y el volumen nuevo.
3. Calcula el EBITDA nuevo: volumen × (precio nuevo − costo variable) − costos fijos.
4. Cambia la elasticidad a −2 y luego a −1, y anota los resultados.

**Qué observar:** con −1,5 debes obtener 20.950.000; con −2, 19.600.000, y con −1, 22.300.000, los tres escenarios del laboratorio. Si tus cifras difieren, revisa si usaste la variación como 5 o como 0,05: es el error de formato más común al reproducir esta cuenta.

> **En la práctica.** Imagina un equipo comercial en el que alguien arma una calculadora de márgenes con IA, la comparte con ventas y funciona hasta que un vendedor escribe el descuento con coma decimal y la calculadora lo lee como un número entero. El margen sale negativo, la cotización se retira y nadie sabe por qué, porque nadie había probado la coma. La costumbre que lo evita cabe en una línea al final de todo pedido de calculadora: «prueba coma decimal, vacío, cero y negativos y dime qué pasó».

### Pruébate

- **Un simulador dice que con precio de US$52,50 y elasticidad −1,5 el EBITDA es US$20,95 M. ¿Cómo lo compruebas a mano?**
  Respuesta: Volumen: 2.000.000 × (1 − 1,5 × 5 %) = 1.850.000. Contribución: 52,50 − 25,50 = 27,00. EBITDA: 1.850.000 × 27,00 − 29,0 M = US$20,95 M.
- **¿Por qué se pide que el artefacto muestre una pestaña «Cómo se calcula»?**
  Respuesta: Porque un número bien formateado se ve igual si está bien o mal. Con las fórmulas y los supuestos a la vista, una segunda persona puede revisarlos sin leer código.
- **La línea de envasado recupera su inversión en 2,9 años, pero con «solo tres años de flujos» su VPN es negativo. ¿Cómo se explica?**
  Respuesta: El período de recuperación ignora la tasa de descuento y lo que llega después: cubre la inversión, pero no rinde lo que se exige (12 %). El VPN sí los considera.
- **El margen bruto pasa de 40 % a 42 %. ¿Cuánto subió?**
  Respuesta: 2 puntos porcentuales, y 5 % en relación con el valor de antes. Hay que decir cuál de los dos se quiere decir.
- **¿Por qué un escenario pesimista con elasticidad −2,0 hace que subir el precio 5 % baje el EBITDA?**
  Respuesta: Porque con esa sensibilidad el volumen que se pierde (−10 %) vale más que lo que se gana por unidad: 1.800.000 × 27,00 − 29,0 M = US$19,60 M, menos que los US$20,0 M de partida.

La idea clave: **Una calculadora hecha con IA se confía solo después de contrastarla: las fórmulas se muestran, los extremos se prueban y el resultado se compara con otra fuente.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los bienes de primera necesidad son menos elásticos que los de lujo?
   Pista: busca «elasticidad precio de la demanda ejemplos».
2. ¿Qué es una **simulación de Monte Carlo** y en qué se diferencia de tres escenarios fijos como pesimista, base y optimista?
   Pista: busca «simulación Monte Carlo qué es».
3. ¿Qué es el **costo promedio ponderado de capital** (*WACC*, *Weighted Average Cost of Capital*) y cómo se estima?
   Pista: busca «costo promedio ponderado de capital WACC explicación».
4. ¿Qué es el **flujo de caja libre** y en qué se diferencia de la utilidad que muestra el estado de resultados?
   Pista: busca «flujo de caja libre qué es».
5. ¿Qué pasa con la TIR cuando los flujos cambian de signo más de una vez?
   Pista: busca «TIR múltiple flujos no convencionales».

### Para saber más

- [Ayuda oficial de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación
- [Valor actual neto (Wikipedia)](https://es.wikipedia.org/wiki/Valor_actual_neto) · referencia
- [Tasa interna de retorno (Wikipedia)](https://es.wikipedia.org/wiki/Tasa_interna_de_retorno) · referencia
- [Elasticidad precio de la demanda (Wikipedia)](https://es.wikipedia.org/wiki/Elasticidad_precio_de_la_demanda) · referencia
- [Función NPV de Google Sheets (inglés)](https://support.google.com/docs/answer/3093184) · documentación
- [Árboles de valor, capítulo 10: sensibilidad y elasticidad](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) · curso
