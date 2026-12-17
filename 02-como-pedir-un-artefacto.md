---
titulo: "Cómo pedir un artefacto: propósito, datos, interacción y estilo"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cómo pedir un artefacto: propósito, datos, interacción y estilo

*Andrea Salas, de mercadeo, le escribe a Claude «hazme un tablero de ventas» y recibe una página llena de cifras que nadie le dio. Tomás Quintero le enseña a pedirlo con cuatro ingredientes: propósito, datos, interacción y estilo. Este capítulo muestra cómo se escribe un pedido que se puede construir, con los nombres exactos de las partes de una página, qué entra y qué sale, qué no debe hacer el artefacto, cómo darle datos y cómo dejar que Claude pregunte antes de construir. Termina con las plantillas de pedido de los ocho ejemplos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html.

**Andrea Salas** es coordinadora de mercadeo de **Alimentos Ejemplo** y no tiene formación técnica. Quiere ver las ventas de noviembre en su reunión del lunes, así que abre Claude, el asistente de inteligencia artificial (*artificial intelligence*, IA) de Anthropic, y escribe una línea. El *prompt* (el texto que le escribes a la IA; en este curso también «pedido») dice:

### Prompt para la IA: Pedido vago (el que no hay que hacer)

```
Hazme un tablero de ventas.
```

Claude construye un **artefacto** (*artifact*), pero no el que Andrea imaginaba: un tablero azul con un total de US$12,4 millones, una meta de US$10 millones y un indicador de «satisfacción» que nadie pidió. Las cifras son inventadas, porque Andrea no le dio ninguna. **Tomás Quintero**, el analista de inteligencia de negocios (*Business Intelligence*, BI), mira la pantalla y no se sorprende: «No es que Claude se equivoque. Tú no le dijiste nada, y todo lo que no dices lo decide él». Este capítulo es lo que Tomás le explica a Andrea. En el [capítulo 1](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html) viste qué es un artefacto; aquí aprendes a pedirlo.

## El pedido al arquitecto: quién lo usará, para qué decisión y con qué datos, antes de hablar de colores

Cuando alguien contrata a un arquitecto, no empieza por el color de las paredes. El arquitecto pregunta quién va a vivir ahí, para qué la quieren y cómo es el terreno. Solo después se habla de acabados. Con un artefacto pasa lo mismo: lo primero es para quién es, qué decisión se toma con él y con qué cifras.

> **Imagínalo así.** El arquitecto. Un cliente que dice «hágame una casa bonita» recibe la casa que el arquitecto imaginó. Uno que cuenta quién vivirá, para qué y con qué terreno recibe la suya. Claude es el arquitecto: lo que no le cuentas, lo decide él.

Las tres preguntas del arquitecto, para un tablero, son éstas. **¿Quién lo usará?** Tomás y Valeria Saavedra, la directora financiera (*Chief Financial Officer*, CFO), que mira el tablero cada lunes. **¿Qué decisión toma con él?** Si el mes llega a la meta de US$8,5 millones. **¿Con qué datos?** Las ventas acumuladas al 20 de noviembre, US$5,50 millones, en un mes de 30 días. Con esas tres respuestas, Claude ya sabe qué mostrar, cuánto y por qué; los colores son lo de menos.

*Diagrama: **Lo primero que pregunta un arquitecto.** Tres tarjetas, de izquierda a derecha: ¿quién lo usará?, ¿qué decisión toma? y ¿con qué datos?, cada una con su pregunta del arquitecto y su respuesta en el tablero de Tomás. Una flecha baja hacia una barra atenuada: «Solo después: colores, orden de las piezas y estilo».* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-1))

## Los cuatro ingredientes: propósito, datos, interacción y estilo

Todo buen pedido de artefacto se arma con cuatro ingredientes. No hace falta un orden mágico ni palabras especiales: hace falta que estén.

1. **Propósito** (*purpose*): para quién es y qué decisión apoya. «Lo usará Tomás con Valeria Saavedra, la directora financiera, que mira el tablero cada lunes, para saber si noviembre llega a la meta.»
2. **Datos** (*data*): con qué cifras trabaja, y de dónde salen. «Usa datos de ejemplo (sintéticos) y dilo en la pantalla.»
3. **Interacción** (*interaction*): qué mueve la persona y qué se recalcula. «Un selector de Región que recalcule las tarjetas.»
4. **Estilo** (*style*): cómo se ve. «Verde de la marca, números grandes, sin adornos.»

*Diagrama: **Los cuatro ingredientes, con el tablero de Tomás.** Cuatro tarjetas arriba (propósito, datos, interacción y estilo), cada una con su pregunta y su ejemplo. Abajo, dos pedidos lado a lado: el vago («Hazme un tablero de ventas»), que deja las cuatro decisiones a Claude, y el preciso, que las toma todas.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-2))

Antes del pedido, cinco términos que aparecen en él y en los laboratorios. Una **tarjeta de indicador** (*KPI card*, de *Key Performance Indicator*, indicador clave de desempeño) es el recuadro que muestra un valor grande con su rótulo, como «Avance: 97,1 %». La **meta prorrateada** es la parte de la meta del mes que ya debería estar cumplida a la fecha de corte: 8,5 × 20 ÷ 30 = US$5,667 millones. El **ritmo de ejecución** (*run rate*) es la proyección de dónde cerraría el mes si las ventas siguen como van, y el **ritmo necesario** es lo que habría que vender por día en los días que quedan para llegar a la meta; el capítulo [6](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) los calcula, y aquí basta saber que son cifras que se calculan, no que se inventan. El **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*) es la utilidad antes de intereses, impuestos, depreciación y amortización, la cifra de utilidad del simulador de Valeria que verás más abajo.

Así se ve el pedido completo del tablero de ventas. Fíjate en que hay una línea por ingrediente y una quinta de **límites**, de la que se habla más adelante:

### Prompt para la IA: Tablero de ventas de noviembre: pedido completo

```
Constrúyeme un artefacto: un tablero de ventas de Alimentos Ejemplo, una empresa ficticia.

Propósito: lo usará Tomás Quintero, analista de inteligencia de negocios, y lo mira cada lunes Valeria Saavedra, la directora financiera, para saber si el mes llega a la meta de US$8,5 millones.

Datos: usa datos de ejemplo (sintéticos) y dilo en la pantalla con la frase «Datos de ejemplo». El mes tiene 30 días. Al 20 de noviembre, las ventas acumuladas son de US$5,50 millones.

Interacción: un selector de Región (Todas, Norte, Centro y Sur) que recalcule todas las tarjetas. Cuatro tarjetas de indicador: acumulado, avance contra la meta prorrateada, ritmo de ejecución y ritmo necesario por día. Un semáforo con texto, no solo con color: «En ritmo», «Atrasado» o «En riesgo».

Estilo: verde de la marca (#2E6B3A), mostaza (#E0A526) de acento, fondo crema (#FFF8EC), números grandes y sin adornos. Que se vea bien en el celular.

Límites: no guardes datos, no llames a ninguna otra dirección de internet y no agregues indicadores que no pedí. Si tienes que suponer algo, dilo en una nota al pie.
```

El laboratorio siguiente arma ese pedido con selectores y muestra, al lado, el artefacto que saldría. Prueba a **quitar** un ingrediente y mira qué decide Claude por ti.

> **Laboratorio interactivo: Armador de pedidos**
>
> Elige qué pides (tablero, simulador o encuesta) y combina los cuatro ingredientes: propósito, datos, interacción y estilo. El pedido se arma solo y, debajo, se dibuja el artefacto que saldría. Si dejas un ingrediente sin decir, Claude decide por ti: inventa cifras, agrega piezas que nadie pidió o elige colores al azar, y la lectura cuenta cuántas decisiones tomó él.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-lab-1

### Práctica (en el navegador): Tres versiones del mismo pedido

No necesitas Claude para esta práctica: solo un editor de texto (puede ser el bloc de notas, o un documento en el navegador) o una hoja de papel. Elige el tablero de ventas de Alimentos Ejemplo y escribe el mismo pedido en tres versiones: **una frase** («Hazme un tablero de ventas»), **un párrafo** (con lo que se te ocurra, sin orden) y **un párrafo con los cuatro ingredientes**, uno por línea y con sus rótulos. Después, para cada versión, escribe la lista de decisiones que Claude tendría que tomar por ti: quién lo usa, qué cifras muestra, qué se mueve y cómo se ve.

**Qué observar:** cuántas decisiones tomaría Claude por ti en cada versión. La frase debería dejar las cuatro; el párrafo sin orden, alguna; el de los cuatro ingredientes, ninguna. Observa también cuánto tardaste en escribir cada una: la tercera lleva unos minutos más, pero ahorra las rondas de corrección del capítulo 3.

## La nomenclatura que ahorra rondas: encabezado, tarjetas, pestañas, acordeón, ventana modal, deslizador (slider) y estados vacíos

Pedir bien también es nombrar bien. «Pon un menú ahí» puede ser un **menú desplegable** (*dropdown menu*), una barra de navegación o un menú hamburguesa; «una ventana» puede ser una **ventana modal** (*modal*) o una pestaña nueva del navegador. Cada palabra ambigua cuesta una ronda de corrección. Los nombres precisos son los del curso hermano [«Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/), y este capítulo los usa tal cual. Los que más se usan en un artefacto son:

| Parte (español) | En inglés | Qué es | Para qué sirve en un artefacto |
|---|---|---|---|
| **encabezado** | *header* | La franja de arriba, con el título | Dice qué es el tablero y lleva los filtros |
| **tarjeta** | *card* | Un recuadro con un valor y su rótulo | Mostrar un indicador |
| **selector** | *select* | Una lista que se abre para elegir una opción | Elegir la región o el escenario |
| **deslizador** | *slider* | Una barra con un tirador que se arrastra | Mover un valor dentro de un rango |
| **pestañas** | *tabs* | Rótulos que cambian el contenido de la misma zona | Pasar de «Resumen» a «Cómo se calcula» |
| **acordeón** | *accordion* | Filas que se abren y se cierran | Mostrar detalle solo cuando se pide |
| **ventana modal** | *modal* | Un cuadro que tapa la página y obliga a decidir | Confirmar algo importante |
| **panel deslizante** | *drawer* | Un panel que entra por un lado | Ayuda o detalle sin perder la página |
| **aviso emergente** | *toast* | Un mensaje corto que aparece y se va solo | «Datos actualizados» |
| **estado vacío** | *empty state* | Lo que se muestra cuando no hay nada | «Sin ventas para esta región» |
| **etiqueta del campo** | *label* | El texto fijo sobre un campo de texto | Decir qué se escribe ahí |

Para ver cada parte en una maqueta, mira la figura siguiente: un tablero de Alimentos Ejemplo con ocho partes numeradas y su nombre en español y en inglés.

*Diagrama: **Las partes de un tablero, con sus nombres.** Una maqueta de tablero con ocho partes numeradas, y a la derecha la leyenda: 1 encabezado (*header*), 2 selector (*select*), 3 tarjeta de indicador (*KPI card*), 4 deslizador (*slider*), 5 pestañas (*tabs*), 6 acordeón (*accordion*), 7 estado vacío (*empty state*) y 8 aviso emergente (*toast*).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-3))

No hace falta memorizarlas: basta que reconozcas la parte cuando la ves y la nombres cuando pidas. El laboratorio siguiente es el entrenamiento. Tiene diez pedidos vagos, cada uno con tres reescrituras posibles: una vaga, una que casi acierta pero con el nombre equivocado y una exacta. Al elegir una, el laboratorio muestra el artefacto que saldría.

> **Laboratorio interactivo: Vago contra preciso**
>
> Elige uno de los diez pedidos vagos y escoge una de las tres reescrituras. Debajo se dibuja el artefacto que saldría con esa versión, y la lectura te dice qué nombre confundió o qué precisión faltó. Pulsa «Mostrar las tres versiones juntas» para compararlas lado a lado.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-lab-2

Los capítulos del curso hermano explican cada una con detalle: las tarjetas, las pestañas y el acordeón están en el [capítulo 4](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html); la ventana modal, el panel deslizante y el aviso emergente, en el [5](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html); los campos, las etiquetas y el deslizador, en el [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html), y el estado vacío, en el [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html).

### Práctica (en el navegador): Aprende los nombres en un catálogo público

Abre el catálogo de componentes del [sistema de diseño del gobierno del Reino Unido](https://design-system.service.gov.uk/components/) (está en inglés). No escribes ni envías nada: solo miras.

1. Busca cuatro de las partes de la tabla anterior (por ejemplo, *accordion*, *tabs*, *select* y *button*) y anota cómo se llama cada una allí.
2. Elige una y mira sus ejemplos: ¿qué se ve cuando está cerrada y qué cuando está abierta?
3. Escribe, para esa pieza, una frase de pedido para Alimentos Ejemplo usando el nombre exacto: componente, dónde va, qué cambia y qué no se toca.

**Qué observar:** que los nombres del catálogo coinciden con los de este curso (en inglés) y que cada pieza se describe con un estado inicial, como «cerrado al inicio». Ese dato es el que suele faltar en un pedido vago.

## Qué entra y qué sale: cuáles son las entradas que mueve la persona y cuáles los resultados que se recalculan

Un artefacto interactivo es, en el fondo, una máquina de tres partes. Las **entradas** (*inputs*) son lo que mueve la persona: un deslizador, un selector, una casilla, un campo de texto. Las **reglas** son las cuentas que el artefacto aplica. Las **salidas** (*outputs*) son los resultados que se recalculan solos: tarjetas, gráficos, un semáforo.

Pensar en esas tres partes ayuda a pedir. Si no dices cuáles son las entradas, Claude elige cuáles mover; si no dices las reglas, las inventa; si no dices las salidas, muestra las que se le ocurren. Veamos el simulador de **Valeria Saavedra**, la directora financiera, que quiere saber qué pasa con el EBITDA si sube el precio. Los datos de Alimentos Ejemplo: 2.000.000 de unidades al año a US$50, un costo variable de US$25,50 por unidad y costos fijos de US$29 millones. La **elasticidad** (*elasticity*) es cuánto cambia el volumen cuando cambia el precio: con −1,5, un aumento de precio de 5 % baja el volumen 7,5 %.

- **Entradas:** un deslizador de precio y un selector de escenario.
- **Reglas:** volumen nuevo = 2,0 millones × (1 + elasticidad × cambio de precio); EBITDA = unidades × (precio − 25,50) − 29 millones.
- **Salidas:** el volumen, la contribución por unidad y el EBITDA.

Con el precio en +5 % (US$52,50) y el escenario base, el volumen es de 1.850.000 unidades y el EBITDA, de US$20,95 millones. Ese número sirve de **control**: si Claude entrega otro, algo está mal en las reglas.

*Diagrama: **Qué entra, qué se aplica y qué sale.** Tres columnas unidas por flechas. Entradas: un deslizador de precio (+5 %, US$52,50), un selector de escenario (base, elasticidad −1,5) y una casilla para mostrar las fórmulas. Reglas: la fórmula del volumen y la del EBITDA. Salidas: volumen de 1.850.000 (−7,5 %), EBITDA de US$20,95 M y contribución por unidad de US$27,00. Debajo, los límites de cada entrada.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-4))

Pedir los **límites razonables** de cada entrada evita resultados absurdos: «el precio entre US$45 y US$55, y la elasticidad entre −2,0 y −1,0». Sin límite, alguien puede escribir un precio negativo y el artefacto lo calcula sin quejarse. El capítulo [8](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html) desarrolla este simulador completo.

## Pedir lo que no se quiere: límites, lo que no debe hacer y los supuestos que Claude debe declarar

Un pedido completo dice también lo que **no** debe pasar. Así como un contrato tiene cláusulas de exclusión, un buen pedido tiene una línea de **límites**. Los que más se usan:

| Quieres evitar… | Escríbelo así |
|---|---|
| Cifras inventadas | «No inventes cifras: si falta un dato, pregúntame» |
| Piezas que no pediste | «No agregues indicadores, gráficos ni secciones que no pedí» |
| Datos guardados sin querer | «No guardes datos entre visitas» |
| Llamadas a otros sitios | «No cargues nada de otras direcciones de internet» |
| Datos sensibles en la pantalla | «No pidas nombre, correo ni documento de identidad» |
| Resultados sin respaldo | «Muestra las fórmulas en una pestaña «Cómo se calcula»» |

Y una cláusula especial: los **supuestos** (*assumptions*). Cuando a Claude le falta información, supone algo y sigue. Pedirle que **declare sus supuestos** convierte esas decisiones silenciosas en una nota que puedes revisar: «Si tienes que suponer algo, lista los supuestos en una nota al pie». Es la diferencia entre descubrir una semana después que el mes se calculó con 31 días, o leerlo en el primer minuto: «Supuesto: noviembre tiene 30 días».

El almacenamiento persistente y las llamadas a otras direcciones tienen reglas propias: se tratan en los capítulos [4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) y [5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html). Aquí lo que importa es que el pedido los **nombre**.

## Pegar datos, subir archivos y usar datos de ejemplo con la advertencia clara de que son de ejemplo

Un artefacto sin datos inventa los suyos. Hay tres maneras de dárselos:

- **Pegarlos en el pedido**: una tabla pequeña o unas pocas líneas de texto.
- **Subir un archivo**: según la ayuda de Anthropic, se pueden subir imágenes, PDF (*Portable Document Format*, formato de documento portátil) y hojas de cálculo guardadas como CSV (*Comma-Separated Values*, valores separados por comas) (fuente: [qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)).
- **Usar datos de ejemplo**: cifras inventadas pero realistas, para probar la herramienta sin exponer nada.

Con datos pegados, el pedido se ve así:

### Prompt para la IA: Datos de ejemplo pegados en el pedido

```
Estos son los datos del tablero. Son de ejemplo (sintéticos), no reales:

Meta del mes de noviembre: 8.500.000 dólares.
Fecha de corte: 20 de noviembre, de un mes de 30 días.
Ventas acumuladas a esa fecha: 5.500.000 dólares.
Reparto por región: Norte 40 %, Centro 35 %, Sur 25 %.

Usa solo estos datos. Muestra en la pantalla la frase «Datos de ejemplo». Si falta algo, pregúntame.
```

Dos reglas valen siempre. Primera: **los datos de ejemplo se llaman de ejemplo**, en el pedido y en la pantalla, para que nadie confunda una cifra inventada con una real. Segunda: **no pegues datos reales de tu empresa** sin saber qué permite su política de uso de IA; los ejemplos de este curso son sintéticos para que puedas practicar sin ese riesgo, y el capítulo [12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) tiene la lista de lo que no se pega. Cómo limpiar y verificar los datos, y cómo se conservan entre una visita y otra, es el tema del capítulo [4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html).

## Dejar que Claude pregunte: pedir primero las dudas, luego el artefacto

Hay pedidos que cuesta completar. Andrea, por ejemplo, quiere una encuesta de satisfacción y no sabe todavía qué preguntarle a los clientes. En ese caso no hace falta adivinar: se le pide a Claude que **pregunte primero**. Es lo que haría un buen arquitecto en la primera reunión.

### Prompt para la IA: Pedir las dudas antes de construir

```
Quiero una encuesta de satisfacción para clientes que probaron las Arvejas en conserva de Alimentos Ejemplo. Antes de construir nada, hazme las preguntas que necesites (máximo cinco): quién la responde, qué decisión quiero tomar con los resultados, qué tipo de preguntas conviene y si usamos datos de ejemplo. Espera mis respuestas y después construye el artefacto. Al construirlo, lista los supuestos que hayas hecho.
```

*Diagrama: **Primero las dudas, luego el artefacto.** Dos participantes, Andrea y Claude, y cuatro mensajes numerados: 1, Andrea pide una encuesta de satisfacción; 2, Claude no construye todavía y hace cuatro preguntas (quién la responde, qué quiere decidir, qué tipo de preguntas, si habrá datos de ejemplo); 3, Andrea responde; 4, Claude declara sus supuestos y construye. Al final, el artefacto listo para probar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-5))

La técnica sirve cuando no sabes qué ingrediente falta. Las preguntas de Claude son, en efecto, la lista de ingredientes sin decir. Si tus respuestas son cortas («para clientes, para decidir si lanzamos más sabores, de ejemplo»), el artefacto sale mejor que si hubieras escrito un párrafo largo sin orden. Y es un buen momento para pedir lo que no quieres: «No pidas nombre ni correo».

## Las plantillas de prompt del curso: una por tipo de ejemplo

El tablero ya tiene su plantilla (el pedido completo de arriba). Las siguientes son las de los otros siete ejemplos del curso. Cópialas, cambia los datos de Alimentos Ejemplo por los de ejemplo que quieras y úsalas como punto de partida: cada una tiene las cuatro líneas (propósito, datos, interacción y estilo) y los límites. Se verán completas, con sus iteraciones y sus errores, en los capítulos de la galería.

### Prompt para la IA: Plantilla 2: árbol de valor navegable (capítulo 7)

```
Constrúyeme un artefacto: un árbol de valor de Alimentos Ejemplo, con datos de ejemplo en millones de dólares.

Propósito: lo usará Valeria Saavedra, directora financiera, para ver cómo un cambio en un costo llega al EBITDA.

Datos, como lista de nodos con su nombre, su padre, su fórmula y su valor: EBITDA 20 = Ingresos 100 − COGS (*Cost of Goods Sold*, costo de lo vendido) 60 − OPEX (*Operating Expenses*, gastos operativos) 20. Ingresos = 2,0 millones de unidades × US$50. El costo de lo vendido = variable 51 (material 27 + otros variables 24) + fijo 9. Los gastos operativos = 20.

Interacción: ramas que se expanden y se contraen; al elegir un nodo, un panel deslizante (*drawer*) con su fórmula; un campo con etiqueta para cambiar el costo del material por unidad (US$13,50) y ver el efecto en el EBITDA.

Estilo: verde de la marca, texto grande, el nodo elegido resaltado.

Límites: que las ramas sumen el valor del tronco; no inventes nodos; declara los supuestos.
```

### Prompt para la IA: Plantilla 3: simulador de precio y volumen (capítulo 8)

```
Constrúyeme un artefacto: un simulador de precio y volumen de Alimentos Ejemplo.

Propósito: lo usará Valeria Saavedra para decidir si conviene subir el precio.

Datos de ejemplo: 2.000.000 de unidades a US$50; costo variable de US$25,50 por unidad; costos fijos de US$29 millones; elasticidad −1,5.

Interacción: un deslizador de precio entre US$45 y US$55; un selector de escenario (pesimista −2,0, base −1,5, optimista −1,0); resultados de volumen, contribución por unidad y EBITDA; una pestaña «Cómo se calcula» con las fórmulas.

Control: con el precio en US$52,50 y el escenario base, el EBITDA debe dar US$20,95 millones. Si no da, avísame.

Estilo: verde de la marca, números grandes. Límites: no guardes datos.
```

### Prompt para la IA: Plantilla 4: calculadora de retorno de una inversión (capítulo 8)

```
Constrúyeme un artefacto: una calculadora de valor presente neto (*net present value*, VPN) y tasa interna de retorno (*internal rate of return*, TIR) para una línea de envasado nueva de Alimentos Ejemplo.

Propósito: Valeria Saavedra decidirá si conviene la inversión.

Datos de ejemplo: inversión de US$2,0 millones en el año 0; flujos de 0,6; 0,7; 0,8; 0,8 y 0,7 millones en los años 1 a 5; tasa de descuento de 12 %.

Interacción: una tabla con los flujos editables (campos de texto con etiqueta del campo), la tasa en un deslizador, y resultados de VPN, TIR y años de recuperación.

Control: con esos datos el VPN debe dar US$0,569 millones, la TIR 22,5 % y la recuperación 2,9 años.

Límites: si los flujos no cambian de signo, muestra un aviso en lugar de una TIR; declara los supuestos.
```

### Prompt para la IA: Plantilla 5: diagrama del proceso de compras (capítulo 9)

```
Constrúyeme un artefacto: un diagrama del proceso de compras de Alimentos Ejemplo con seis pasos: solicitud de compra, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago.

Propósito: lo mostrará Sebastián Prieto, gerente de compras, en la reunión del lunes.

Datos: el dueño y el indicador de cada paso; invéntalos como datos de ejemplo y márcalos así.

Interacción: al hacer clic en un paso, un panel deslizante con su dueño y su indicador; el paso elegido resaltado y el camino que lleva hasta él.

Estilo: cajas y flechas, texto grande, sin depender solo del color, con texto alternativo para el lector de pantalla.
```

### Prompt para la IA: Plantilla 6: encuesta de satisfacción (capítulo 10)

```
Constrúyeme un artefacto: una encuesta de satisfacción para clientes que probaron las Arvejas en conserva de Alimentos Ejemplo.

Propósito: la usará Andrea Salas, de mercadeo, para decidir si se lanzan más sabores.

Datos: respuestas de ejemplo (sintéticas); márcalo en la pantalla.

Interacción: sabor del 1 al 5 con botones de opción; «¿Volvería a comprarlas?» con Sí y No; un comentario libre en un campo de texto con etiqueta del campo; un botón principal «Enviar respuestas». Estados: error si falta una respuesta obligatoria y aviso de éxito al enviar.

Límites: no pidas nombre, correo ni edad.
```

### Prompt para la IA: Plantilla 7: presentación navegable (capítulo 11)

```
Constrúyeme un artefacto: una presentación de seis diapositivas, que se recorra con las flechas del teclado, sobre el lanzamiento de las Arvejas en conserva de Alimentos Ejemplo.

Propósito: la presentará Andrea Salas en la reunión de mercadeo.

Datos: usa datos de ejemplo y márcalos así. Una idea por diapositiva y un título que diga la conclusión.

Interacción: flechas del teclado y botones «Anterior» y «Siguiente»; un contador «3 de 6»; notas del orador que se muestren u oculten.

Estilo: verde de la marca, texto grande, fondo crema.
```

### Prompt para la IA: Plantilla 8: comparador de proveedores (capítulo 11)

```
Constrúyeme un artefacto: un comparador de tres proveedores de avena de Alimentos Ejemplo: Granos del Valle, Cereales Andinos y AgroSur.

Propósito: lo usará Sebastián Prieto, gerente de compras, para elegir proveedor.

Datos: una tabla editable con puntajes de 1 a 10 en precio, plazo de entrega y calidad (te los doy yo; si faltan, usa datos de ejemplo y márcalos así).

Interacción: tres deslizadores de peso que siempre sumen 100 % (precio 50 %, plazo 30 %, calidad 20 % al inicio); un ranking que se recalcule al moverlos; una explicación de cómo se calcula el puntaje.

Límites: no inventes proveedores ni cifras; declara los supuestos.
```

Las ocho plantillas tienen la misma forma, y esa es la idea: aprender a pedir una vez y reutilizar el patrón. En el [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) verás qué hacer cuando el resultado no es del todo lo que querías: un cambio pequeño por vez, y guardar el prompt como la fuente real del artefacto.

La idea clave: **Un buen pedido dice para quién es, con qué datos, qué se mueve y cómo se ve, y usa los nombres exactos de las partes de la página.**

### Pruébate

- **Andrea escribe «hazme un tablero de ventas». ¿Qué ingredientes le faltan y qué hace Claude con ellos?**
  Respuesta: Le faltan los cuatro: propósito (quién y para qué decisión), datos (con qué cifras), interacción (qué se mueve) y estilo (cómo se ve). Lo que no se dice, Claude lo decide: por eso salieron cifras inventadas, un indicador que nadie pidió y colores al azar.
- **¿Por qué «una ventana» es una palabra ambigua en un pedido?**
  Respuesta: Puede ser una ventana modal (que tapa la página), un panel deslizante o una pestaña nueva del navegador. Cada una se comporta distinto; el nombre exacto elimina la ronda de corrección.
- **En el simulador de Valeria, ¿cuáles son las entradas, las reglas y las salidas?**
  Respuesta: Entradas: el deslizador de precio y el selector de escenario. Reglas: volumen = 2,0 M × (1 + elasticidad × cambio de precio) y EBITDA = unidades × (precio − 25,50) − 29 M. Salidas: volumen, contribución por unidad y EBITDA. Con +5 % de precio y escenario base, 1.850.000 unidades y EBITDA de US$20,95 M.
- **¿Para qué sirve pedir que Claude declare sus supuestos?**
  Respuesta: Para que las decisiones que toma en silencio queden escritas y se puedan revisar. Así se descubre en el primer minuto, y no una semana después, que el mes se calculó con 31 días o que se supuso un costo que nadie dio.
- **¿Cuándo conviene pedirle a Claude que pregunte antes de construir?**
  Respuesta: Cuando no sabes qué ingrediente falta o el pedido es nuevo, como la encuesta de Andrea. Sus preguntas son la lista de ingredientes sin decir.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿De qué depende que una elasticidad sea −1,5 y no −0,5, y cómo se estima con datos reales?
   Pista: busca «cómo se estima la elasticidad precio de la demanda».
2. ¿Qué es la **tasa de descuento** y por qué con 12 % un dólar de dentro de cinco años vale menos hoy?
   Pista: busca «tasa de descuento valor del dinero en el tiempo».
3. ¿Qué es la **ventana de contexto** (*context window*) de un modelo de lenguaje y por qué un pedido muy largo puede perder detalles?
   Pista: busca «context window de un modelo de lenguaje, explicación».
4. ¿Qué es un **semáforo de indicadores** y por qué se recomienda acompañar el color con una palabra?
   Pista: busca «no depender solo del color, accesibilidad».
5. ¿Qué es un **encargo de diseño** (*design brief*) y qué partes tiene?
   Pista: busca «design brief qué incluye».

### Para saber más

- [Ayuda de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · referencia
- [«Anatomía de una página web»: capítulo 16, pedirle cambios a la IA](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) · curso hermano
- [Sistema de diseño del gobierno del Reino Unido: componentes (inglés)](https://design-system.service.gov.uk/components/) · catálogo
- [«IA generativa»: cómo escribir buenos pedidos](https://aaramirez.github.io/ia-generativa/) · curso hermano
