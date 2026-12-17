---
titulo: "Ejemplo 4: laboratorios interactivos y diagramas"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ejemplo 4: laboratorios interactivos y diagramas

*Tomás Quintero quiere que su equipo entienda el margen de Alimentos Ejemplo moviendo una perilla, y Sebastián Prieto, que cada paso del proceso de compras tenga su dueño y su indicador a un clic. Este capítulo muestra cómo se pide un laboratorio como los de estos cursos y un diagrama que se puede explorar: la pregunta antes que el control, el diagrama como texto, el clic en un nodo y la accesibilidad, con cinco laboratorios en cinco prompts.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html.

**Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo**, tiene un problema de comunicación: su equipo de ventas no «siente» qué le pasa al margen cuando sube el costo del material. Le han mostrado la tabla, le han mostrado el gráfico, y nada. Entonces le pide a Claude, como **artefacto** (*artifact*), algo distinto: una página con un deslizador (*slider*) para mover el costo del material y un número que reacciona. Por su parte, **Sebastián Prieto**, gerente de compras, quiere el proceso de compras dibujado de modo que se pueda hacer clic en cada paso y ver quién es su dueño y qué indicador lo mide. Son dos pedidos (*prompts*, los textos que se le escriben a Claude) del mismo tipo: construir algo con lo que se aprende **haciendo**. Es el cuarto ejemplo de la galería, después del [simulador y las calculadoras](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html). Todas las cifras son de ejemplo.

## Un laboratorio es una pregunta que se contesta moviendo algo: elegir la pregunta antes que el control

En la clase de ciencias, el experimento no era «una cubeta con agua»: era «¿qué pasa con el agua si la caliento?». El termómetro y la estufa eran la manera de contestar. Un **laboratorio** (*lab*), en estos cursos, es eso: una pregunta que el lector contesta moviendo un control y mirando lo que cambia. Los laboratorios de este curso son ejemplos de lo que se pide; los pedidos también se arman así.

> **Imagínalo así.** Un laboratorio es un experimento de ciencias con una sola perilla. Primero va la pregunta («¿qué pasa si…?»), después la perilla que permite probarla y al final el instrumento que mide la respuesta. Quien empieza por la perilla («pon un deslizador») obtiene una pieza bonita que no contesta nada.

Un pedido vago como «hazme algo interactivo con los márgenes» le deja a Claude las decisiones difíciles: qué pregunta, qué se mueve, qué se muestra. Saldrá algo (tal vez cuatro deslizadores y tres gráficos) y Tomás no sabrá qué se supone que debe observar. Un pedido que empieza por la pregunta, en cambio, se puede probar: o el laboratorio la contesta o no.

Buenas preguntas para un laboratorio son las que tienen la forma «¿qué pasa con **X** si cambia **Y**?», con una sola Y y una sola X: «¿Cuánto margen bruto queda si sube el costo del material?», «¿Cuántas unidades cubren los costos fijos según el precio?», «¿Cuántos pedidos llegan a tiempo según los camiones?». Una pregunta que necesita ocho controles es una aplicación, no un laboratorio.

## Anatomía de un laboratorio: controles, resultado, explicación y el mensaje que dice qué observar

Todo laboratorio tiene cuatro partes, y conviene nombrarlas porque son las que se piden y las que se revisan:

1. **La pregunta**: el título, escrito como pregunta. Es lo primero que se lee.
2. **El control** (*control*): lo que mueve la persona (un deslizador, un selector, botones o casillas), con su rango, su paso y un valor inicial que cuente algo.
3. **El resultado** (*result*): lo que se recalcula al mover, con una forma que se lea de un vistazo: un número grande, barras o un semáforo con texto.
4. **La explicación y el mensaje de «qué observar»**: una o dos frases que dicen qué mirar y qué significa. Es la parte que más se omite y la que más enseña: sin ella, el lector mueve la perilla, ve cambiar un número y no sabe qué concluir.

*Diagrama: **Las cuatro partes de un laboratorio.** Un artefacto dibujado como una ventana, con cuatro partes numeradas. 1, la pregunta, en la parte de arriba: «¿Cuánto margen bruto queda si sube el costo del material?». 2, el control, a la izquierda: un deslizador de costo del material, de US$10 a US$20. 3, el resultado, a la derecha: el margen de 37,0 % y unas barras. 4, la explicación, abajo: «Qué observar: cada dólar más de material quita 2 puntos de margen». A la derecha de la ventana, una leyenda con los cuatro nombres.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-1))

Dos detalles distinguen un buen laboratorio de uno mediocre. Primero, el **valor inicial**: que empiece en un caso conocido (el costo del material en US$13,50, con margen de 40 %) para que el lector tenga un punto de comparación. Segundo, los **límites razonables** en el control: un deslizador que va de US$10 a US$20 invita a explorar; uno que va de US$0 a US$1.000 produce resultados absurdos. Ya lo vimos en el [capítulo 8](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html): los extremos se piden, no se improvisan.

## El prompt del laboratorio: qué se mueve, qué se recalcula y qué debe quedar claro cuando termina

El pedido de un laboratorio tiene la misma forma que su anatomía. Tomás lo escribe para el equipo de ventas:

### Prompt para la IA: Pedido: el laboratorio del punto de equilibrio

```
Quiero un laboratorio: una página de una sola pantalla que contesta una pregunta moviendo un control. Los datos son de ejemplo (Alimentos Ejemplo es una empresa ficticia) y la página debe decirlo en un aviso.

Pregunta: ¿cuántas unidades tiene que vender Alimentos Ejemplo para cubrir sus costos fijos, según el precio? Úsala como título.

Qué se mueve: un deslizador de precio por unidad, de US$30 a US$60, de 1 en 1, que empieza en US$50.

Qué se recalcula: las unidades de equilibrio = costos fijos (US$29.000.000) ÷ (precio − costo variable de US$25,50). Muéstralas en un número grande y en un gráfico de barras para todo el rango, con la barra del precio elegido resaltada.

Al terminar debe quedar claro: que el equilibrio sube muy rápido cuando el precio se acerca a US$25,50 y que a US$50 bastan 1.183.673 unidades, casi 60 % de las 2.000.000 que se venden hoy. Escríbelo en un recuadro «Qué observar» que cambie con el precio.

Estilo: fondo crema, verde oscuro para el resultado, legible a 390 píxeles y usable con el teclado.
```

Las cuatro frases del pedido (la pregunta, qué se mueve, qué se recalcula y lo que debe quedar claro) son las que hay que escribir siempre; el estilo es lo único prescindible. Si falta alguna, Claude la decide por ti: puede poner otro control, otro resultado o ningún mensaje.

*Diagrama: **De las cuatro partes al prompt.** Cuatro filas encadenadas, cada una con tres columnas: la parte del laboratorio, el ejemplo del punto de equilibrio y la frase del prompt que la pide. La pregunta («¿cuántas unidades cubren los costos fijos según el precio?», con «La pregunta que contesta es…»); el control (un deslizador de precio de US$30 a US$60, con «Lo que se mueve es…»); el resultado (las unidades de equilibrio, 1.183.673 a US$50, con «Lo que se recalcula es…»); y el mensaje (a US$50 bastan casi 60 % de lo que se vende hoy, con «Debe quedar claro que…»).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-2))

El laboratorio siguiente arma ese pedido con selectores: eliges la pregunta, el control y el resultado, y ves el prompt que lo produciría y el artefacto que saldría.

> **Laboratorio interactivo: Laboratorio de laboratorios**
>
> Elige una pregunta de Alimentos Ejemplo, el control que la mueve (deslizador, selector o botones) y la forma del resultado (número, barras o semáforo con texto). El laboratorio escribe el prompt completo y muestra el artefacto que resultaría. Prueba la pregunta de los camiones: cada vez que mueves el control o pulsas «Simular de nuevo» sale otro resultado, porque hay azar.
>
> El laboratorio no llama a ninguna IA: combina plantillas y muestra un artefacto ya construido de antemano. La simulación usa una semilla fija: cada pulsación de «Simular de nuevo» da el siguiente resultado de una serie siempre igual.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-lab-1

## Dibujar con código: el diagrama como texto (por ejemplo, Mermaid) y como SVG

Sebastián tiene el proceso de compras en la cabeza: solicitud de compra, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago. Hay dos maneras de pedirle a una inteligencia artificial (*artificial intelligence*, IA) que lo dibuje, y las dos son **texto que se vuelve imagen**.

- **Mermaid**, una herramienta de código abierto, permite describir un diagrama con unas pocas líneas de texto («A va a B, B va a C») y una página lo dibuja. Cambiar una flecha es cambiar una línea.
- **SVG** (*Scalable Vector Graphics*, gráficos vectoriales escalables) es una imagen descrita como texto: cada caja, línea y letra es una instrucción («un rectángulo aquí, de este tamaño»). Da el control completo del aspecto, a costa de más trabajo, y no pierde nitidez al agrandarse. Es el formato de las figuras de este curso.

> **Imagínalo así.** El diagrama como texto es como dictar un plano por teléfono: «un cuadro, una flecha hacia otro cuadro». El otro lado lo dibuja. Si quieres cambiar algo, cambias lo dictado, no el dibujo.

*Diagrama: **El mismo diagrama como texto y como dibujo.** A la izquierda, seis líneas de texto en Mermaid: la primera, «flowchart LR» (un diagrama de izquierda a derecha); las demás unen cada paso con el siguiente con una flecha: de «Solicitud de compra» a «Cotizaciones», a «Evaluación de proveedores», a «Orden de compra», a «Recepción» y a «Pago». A la derecha, los seis pasos dibujados como cajas en dos filas de tres. Debajo, tres ventajas del texto: cambiar una flecha es cambiar una línea, se puede guardar y comparar entre versiones, y se le puede pegar a Claude.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-3))

Es lo que verás escrito por dentro, y no tienes que aprenderlo: se le pide a Claude con palabras y se le puede pedir también que entregue **el texto**, para guardarlo o editarlo. La ayuda oficial de Anthropic lista los diagramas entre lo que Claude puede construir como artefacto; consúltala para saber qué formatos acepta hoy, porque el producto cambia rápido.

### Prompt para la IA: Pedido: el proceso de compras como diagrama

```
Dibuja el proceso de compras de Alimentos Ejemplo (empresa ficticia) como un diagrama de izquierda a derecha con seis pasos: solicitud de compra, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago. Numera los pasos. Además del diagrama, dame el texto en Mermaid que lo produce, en un bloque aparte, para poder guardarlo y editarlo.
```

### Práctica (en el navegador): Cambia una flecha en el editor público de Mermaid

Vas a pegar el texto de un diagrama en una página pública y a cambiar una línea. No necesitas registrarte ni escribir nada que no sea de ejemplo.

1. Abre el [editor de Mermaid](https://mermaid.live/) en tu navegador.
2. Borra el texto que trae el editor y pega este, que es el proceso de compras de seis pasos del curso:

```
flowchart LR
  A[Solicitud de compra] --> B[Cotizaciones]
  B --> C[Evaluación de proveedores]
  C --> D[Orden de compra]
  D --> E[Recepción]
  E --> F[Pago]
```

3. Mira el diagrama que aparece a un lado. Cambia la cuarta línea por `C --> E[Recepción]` y borra la quinta; observa qué pasó.
4. Vuelve al texto original y agrega al final la línea `C -.-> B` (una flecha punteada de vuelta, para «pedir otra cotización»).

**Qué observar:** cada línea del texto produce una flecha o una caja, y cambiar una línea cambia solo esa parte del dibujo. Con el cambio del paso 3, la orden de compra desaparece del camino: así se ve cómo un diagrama puede mostrar un proceso distinto del que Sebastián quería. La flecha punteada del paso 4 muestra cómo un detalle (un retorno) se dice en una línea.

## Diagramas navegables: clic en un nodo para ver su detalle y resaltar el camino

Un diagrama que solo se mira es una imagen. Uno **navegable** (*interactive*) deja que cada paso sea un botón: al hacer clic, se resalta el camino recorrido hasta ahí y se abre un panel con el detalle. Para el proceso de compras, el detalle de cada paso es su **dueño** y su **indicador**, que es lo que Sebastián quiere. En la recepción, por ejemplo, el indicador es el **OTIF** (*On Time In Full*, pedidos entregados completos y a tiempo).

*Diagrama: **Qué pasa con un clic.** Cuatro pasos de arriba hacia abajo. Uno, clic (o Enter) en «Evaluación de proveedores», paso 3. Dos, el artefacto resalta el camino: los pasos 1, 2 y 3 y sus flechas, en verde. Tres, se abre un panel de detalle con el dueño (Sebastián Prieto, gerente de compras) y el indicador (puntaje del proveedor elegido: precio 50 %, plazo 30 %, calidad 20 %). Cuatro, un mensaje en texto repite lo mismo para quien usa un lector de pantalla. Al lado, un diagrama pequeño con los seis pasos y el camino 1-2-3 resaltado.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-4))

El pedido incluye lo que debe pasar en cada clic, no solo «hazlo clicable»:

### Prompt para la IA: Pedido: el diagrama con clic

```
Convierte el diagrama del proceso de compras en un diagrama navegable. Cada paso es un botón (que se pueda elegir con Tab y Enter). Al elegir un paso: (1) resalta ese paso y las flechas del camino desde el paso 1 hasta él; (2) abre debajo un panel de detalle con tres líneas: qué pasa en el paso, su dueño y su indicador; (3) escribe esas mismas tres líneas en un mensaje de texto que un lector de pantalla pueda leer. Si no hay paso elegido, el panel dice «Elige un paso del diagrama». Datos: 1 Solicitud de compra, dueño el área que pide, indicador solicitudes completas a la primera; 2 Cotizaciones, dueño analista de compras, indicador cotizaciones por solicitud (mínimo 3); 3 Evaluación de proveedores, dueño Sebastián Prieto (gerente de compras), indicador puntaje ponderado (precio 50 %, plazo 30 %, calidad 20 %); 4 Orden de compra, dueño analista de compras, indicador órdenes emitidas en menos de 2 días hábiles; 5 Recepción, dueño jefe de bodega, indicador entregas completas y a tiempo (OTIF); 6 Pago, dueño tesorería, indicador facturas pagadas en el plazo pactado.
```

> **Laboratorio interactivo: Diagrama con clic**
>
> Haz clic en cada paso del proceso de compras de Alimentos Ejemplo y mira el camino resaltado, el detalle con su dueño y su indicador, y la línea de texto (en Mermaid) que dibuja ese paso. También puedes llegar a los pasos con la tecla Tab y elegirlos con Enter.
>
> Esquema simplificado de un artefacto con datos de ejemplo. El texto de abajo es Mermaid, una forma de describir diagramas con texto: la línea resaltada es la que dibuja el paso elegido. Los dueños y los indicadores son ejemplos del curso.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-lab-2

## Accesibilidad de un diagrama: texto alternativo, no depender solo del color y orden de lectura

Un diagrama es una imagen, y una imagen es invisible para quien usa un **lector de pantalla** (*screen reader*), el programa que lee en voz alta lo que hay en pantalla. Tres cuidados hacen que un diagrama sirva a todos, y los tres se piden en el prompt:

- **Texto alternativo** (*alternative text*): una descripción escrita de lo que el diagrama muestra, no solo «diagrama». «Proceso de compras en seis pasos: solicitud, cotizaciones, evaluación, orden, recepción y pago» dice más que «imagen 1». Para diagramas complejos, además, una tabla o una lista al lado con la misma información. Es la pauta de [contenido no textual](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) de las **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), y hay una guía del **W3C** (*World Wide Web Consortium*, el consorcio que define los estándares de la web) para [imágenes complejas](https://www.w3.org/WAI/tutorials/images/complex/).
- **No depender solo del color:** si «atrasado» se distingue de «listo» solo porque uno es rojo y el otro verde, una persona daltónica no ve la diferencia. Se agrega un texto («Atrasado») o una forma distinta; es la pauta de [uso del color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).
- **Orden de lectura:** quien recorre el diagrama con Tab o con un lector debe encontrar los pasos en el orden del proceso, del 1 al 6, no en el orden en que se dibujaron.

*Diagrama: **Un diagrama accesible y uno que no.** Tres filas con dos columnas, «Así no» y «Así sí». Color: tres pasos que se distinguen solo por rojo y verde, frente a tres pasos con color, texto («Pendiente», «Listo», «Atrasado») y forma de borde distinta. Descripción: el lector de pantalla dice solo «imagen», frente a una descripción completa más una tabla con los pasos, dueños e indicadores. Orden: con Tab se salta entre pasos sin orden, frente a un recorrido del 1 al 6 donde cada paso es un botón con su nombre.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-5))

### Prompt para la IA: Requisitos de accesibilidad para el diagrama

```
Mantén todo igual y cumple estos requisitos: (1) el diagrama tiene una descripción completa para lectores de pantalla que dice cuántos pasos hay, cuáles son y en qué orden; (2) cada estado se distingue por color, texto y forma de borde, no solo por color; (3) el recorrido con Tab sigue el orden del proceso, del paso 1 al 6, y el paso elegido muestra un contorno de foco visible; (4) debajo del dibujo, una tabla con los seis pasos, sus dueños y sus indicadores; (5) el contraste del texto con su fondo es de al menos 4,5 a 1.
```

### Práctica (en el navegador): Mira cómo está escrita la descripción de una figura de este curso

Vas a mirar, sin cambiar nada, lo que un lector de pantalla encuentra en un diagrama.

1. Abre cualquier capítulo de este curso con figuras, por ejemplo [el capítulo 1](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html).
2. Abre las herramientas del navegador: F12 en Windows y Linux, Cmd + Opción + I en macOS. Pulsa el icono de la flecha en la esquina del panel y haz clic sobre un diagrama.
3. En el panel de elementos busca la fila que empieza con `svg`. Lee sus atributos `role` y `aria-label`.
4. Compara ese texto con lo que ves en el diagrama.

**Qué observar:** el `aria-label` es una descripción completa del diagrama, en una frase o dos, y `role="img"` le dice al lector de pantalla que lo trate como una imagen con ese texto. Es «lo que verás escrito» por dentro y es lo que habría que pedirle a Claude en un diagrama propio. Si el `aria-label` solo dijera «diagrama», la figura sería invisible para quien no la ve.

## Del laboratorio al curso: cómo estos cursos usan laboratorios de una sola página y qué cambia en un artefacto

Los laboratorios de esta biblioteca de cursos son, por dentro, exactamente lo que acabas de pedir: una página pequeña con un control, un resultado y un mensaje: una página web común, como cualquier otra, sin bibliotecas ni red. Por eso Claude puede construir uno igual como artefacto. Lo que cambia es todo lo que rodea al laboratorio:

|  | Un laboratorio de un curso | Un artefacto que pides tú |
|---|---|---|
| Dónde vive | En un repositorio, junto con el texto del capítulo | En tu biblioteca de artefactos |
| Quién lo prueba | Un verificador automático toca cada control y revisa que no desborde a 390 píxeles | Tú, a mano |
| Versiones | Un historial con autor y fecha | Las versiones del artefacto (capítulo 3) |
| Cuánto dura | Años, porque alguien lo mantiene | Lo que dure tu interés |
| Datos | Fijos, de ejemplo | Los que le des (capítulo 4) |
| Quién lo ve | Todo el mundo, en una página pública | Empieza privado: solo tú, quien invites o quien tenga el enlace, según tu plan (capítulo 3) |

Es la diferencia entre una maqueta y un producto, que el [capítulo 13](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html) desarrolla, y la lista de revisión del [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) sirve para cerrar esa brecha. Para un laboratorio que va a usar un equipo, vale la pena pedirle a Claude lo mismo que le pide el verificador de estos cursos: «que no desborde a 390 píxeles, que todos los controles se alcancen con el teclado y que no dependa de la red».

> **En la práctica.** Imagina un equipo de formación que empieza con un laboratorio como artefacto para una sola charla (por ejemplo, el de los camiones y los pedidos a tiempo para una reunión de logística) y, si funciona, lo pasa a una página mantenida por alguien. Pedirlo como laboratorio, con su pregunta y su mensaje de «qué observar», hace que esa segunda etapa sea fácil: el prompt ya describe lo que debe hacer la versión definitiva.

## Cinco laboratorios en cinco prompts: del deslizador simple a la simulación con aleatoriedad

Cada laboratorio siguiente agrega una sola idea al anterior. Los cinco son de Alimentos Ejemplo, y cada prompt tiene las mismas cuatro frases: pregunta, qué se mueve, qué se recalcula y qué debe quedar claro.

*Diagrama: **La escalera de cinco laboratorios.** Cinco peldaños, de más simple a más complejo, cada uno un poco más angosto que el anterior. 1, un deslizador: costo del material contra margen bruto. 2, dos controles: precio y costos fijos contra unidades de equilibrio. 3, casillas que suman: ahorros de material, logística y rotación contra el EBITDA. 4, clic en un diagrama: el proceso de compras con dueño e indicador. 5, simulación con azar: camiones contra pedidos a tiempo, con 100 pedidos simulados.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-6))

### Prompt para la IA: Laboratorio 1: un deslizador

```
Pregunta: ¿cuánto margen bruto queda si sube el costo del material? Se mueve: un deslizador del costo de material por unidad, de US$10 a US$20, de 0,50 en 0,50, que empieza en US$13,50. Se recalcula: el margen bruto = 40 % − 2 puntos por cada dólar sobre US$13,50, en un número grande. Debe quedar claro: que cada dólar más de material quita 2 puntos de margen.
```

### Prompt para la IA: Laboratorio 2: dos controles

```
Pregunta: ¿cuántas unidades cubren los costos fijos? Se mueve: un deslizador de precio (US$30 a US$60) y otro de costos fijos (US$20 M a US$40 M, de 1 M en 1 M, empieza en US$29 M). Se recalcula: unidades de equilibrio = costos fijos ÷ (precio − 25,50), en una curva de barras con el punto elegido resaltado. Debe quedar claro: qué pesa más, bajar los costos fijos o subir el precio.
```

### Prompt para la IA: Laboratorio 3: casillas que suman

```
Pregunta: ¿cuánto EBITDA suman tres ahorros posibles? Se mueve: tres casillas: bajar el material 5 % (suma US$1,35 M), bajar la logística variable 6 % (US$0,36 M) y bajar la rotación de 20 % a 15 % (US$0,50 M). Se recalcula: el EBITDA = US$20,0 M + la suma de lo marcado, en un número grande y una barra apilada. Debe quedar claro: que los ahorros se suman solo si son independientes, y que con las tres marcadas el EBITDA sube a US$22,21 M.
```

### Prompt para la IA: Laboratorio 4: clic en un diagrama

```
Pregunta: ¿quién es dueño de cada paso de las compras y cómo se mide? Se mueve: un clic (o Enter) en uno de los seis pasos del proceso de compras. Se recalcula: el camino resaltado, y un panel con el dueño y el indicador del paso. Debe quedar claro: que cada paso tiene un solo dueño y un solo indicador. Datos de los seis pasos: los del pedido del proceso de compras.
```

### Prompt para la IA: Laboratorio 5: simulación con aleatoriedad

```
Pregunta: ¿cuántos de 100 pedidos llegan a tiempo según los camiones? Se mueve: un deslizador de camiones (2 a 8) y un botón «Simular de nuevo». Se recalcula: cada pedido llega a tiempo con una probabilidad que sube con los camiones (50 % + 9 puntos por camión, máximo 98 %); se simulan 100 pedidos con números al azar de semilla fija, y se muestra cuántos llegan a tiempo, con un semáforo con texto (90 o más, «En ritmo»; 80 a 89, «Atrasado»; menos de 80, «En riesgo»). Debe quedar claro: que repetir la simulación con los mismos camiones da números distintos alrededor de un promedio. Los datos son sintéticos y la página debe decirlo.
```

La palabra clave del último es **semilla fija** (*fixed seed*). Una simulación con azar da números distintos cada vez, lo que está bien para explorar y mal para revisar: si dos personas ejecutan el artefacto, ven resultados diferentes y no pueden comprobarse entre sí. Con una semilla fija, el azar es repetible: la serie de resultados es siempre la misma, y cualquiera puede verificarla. Es el primer detalle que se pide cuando se simula algo.

### Pruébate

- **¿Qué cuatro frases debe tener el pedido de un laboratorio?**
  Respuesta: La pregunta, qué se mueve (el control, con su rango y valor inicial), qué se recalcula (el resultado y cómo se calcula) y qué debe quedar claro al terminar (el mensaje de «qué observar»).
- **¿Por qué se elige primero la pregunta y después el control?**
  Respuesta: Porque el control es solo la forma de probar la pregunta. Si se empieza por el control, el laboratorio puede ser bonito y no contestar nada concreto.
- **¿Qué ventaja tiene pedir un diagrama como texto, por ejemplo en Mermaid?**
  Respuesta: Que cambiar una flecha es cambiar una línea de texto, el diagrama se puede guardar, comparar entre versiones y volver a pegar a Claude.
- **Un diagrama marca «Atrasado» en rojo y «Listo» en verde, sin ninguna palabra. ¿Qué falla y cómo se corrige?**
  Respuesta: Depende solo del color: una persona daltónica no distingue los estados. Se corrige agregando texto («Atrasado», «Listo») o una forma distinta de borde, además del color.
- **¿Para qué sirve la semilla fija en una simulación con azar?**
  Respuesta: Para que la serie de resultados sea siempre la misma: así varias personas pueden comprobar lo mismo y quien revisa puede repetir el resultado.

La idea clave: **Un buen laboratorio responde una pregunta concreta: se pide por lo que se mueve y por lo que debe verse cuando se mueve.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo genera un computador números «al azar» y qué es un **generador de números pseudoaleatorios**?
   Pista: busca «generador de números pseudoaleatorios cómo funciona».
2. ¿Cuáles son los niveles A, AA y AAA de las **WCAG** y qué nivel suelen pedir las normas de accesibilidad?
   Pista: busca «WCAG niveles de conformidad A AA AAA».
3. ¿En qué se diferencian el atributo `alt`, el `aria-label` y el `aria-describedby` para describir una imagen?
   Pista: busca «alt vs aria-label vs aria-describedby».
4. Además de los diagramas de flujo, ¿qué otros tipos de diagrama se pueden escribir con texto en Mermaid (secuencia, Gantt, entidad-relación)?
   Pista: busca «Mermaid tipos de diagramas».

### Para saber más

- [Mermaid: documentación oficial (inglés)](https://mermaid.js.org/) · documentación
- [Mermaid: sintaxis de los diagramas de flujo (inglés)](https://mermaid.js.org/syntax/flowchart.html) · referencia
- [Editor público de Mermaid](https://mermaid.live/) · herramienta
- [W3C: imágenes complejas (inglés)](https://www.w3.org/WAI/tutorials/images/complex/) · guía
- [WCAG 2.2: uso del color (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) · referencia
- [WCAG 2.2: contenido no textual (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) · referencia
- [Ayuda oficial de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación
