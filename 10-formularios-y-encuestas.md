---
titulo: "Ejemplo 5: formularios y encuestas"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ejemplo 5: formularios y encuestas

*Andrea Salas, de mercadeo, quiere saber qué opinan 120 clientes de las Arvejas en conserva. Le pide a Claude una encuesta, un formulario de muestras y un cuestionario con puntaje, y aprende a pedir sus controles, errores y resumen. Al final sabe cuándo hace falta una herramienta de formularios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html.

**Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, tiene un producto nuevo: las **Arvejas en conserva** (caja de 24 × 400 g, a US$52,80, en dólares estadounidenses), la que lleva la insignia «Nuevo» en la web de la empresa. Quiere preguntarles a los clientes que ya las probaron si les gustó el sabor, si el precio les parece justo y si las recomendarían. No sabe programar: le va a pedir la encuesta a Claude. Este capítulo sigue ese pedido, con el *prompt* (en español, «pedido»), el resultado y las correcciones, y termina en la pregunta que más importa: ¿hasta dónde llega un **artefacto** (*artifact*) cuando lo que se quiere es *recoger* respuestas de otras personas?

Las 120 respuestas son inventadas para el curso. Lo que se dice de Claude sale de la ayuda oficial de Anthropic ([qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) y [cómo se comparten](https://support.claude.com/en/articles/9547008-share-artifacts), leídas el 16 de diciembre de 2026). El producto cambia rápido: si algo no coincide con lo que ves en tu pantalla, manda la ayuda.

## El pedido de Andrea: una encuesta corta para clientes que probaron un producto nuevo

Piensa en la **hoja de comentarios** que dejan sobre la mesa de un restaurante: cinco preguntas, una casilla por respuesta y un buzón donde dejarla. Funciona porque es corta, no pide más de lo necesario y es obvio cómo se llena. Una encuesta en un artefacto es la misma hoja en una pantalla: la persona abre el enlace, responde y pulsa un botón, y cada detalle que en el papel se resolvía con tinta hay que pedírselo a Claude.

> **Imagínalo así.** Una encuesta es una conversación en la que la otra persona no puede aclarar nada: las preguntas tienen que bastarse solas. Pedírsela a Claude es dictarle la hoja a quien la va a imprimir: lo que no dictas, lo decide la imprenta.

Andrea aplica lo que aprendió en el [capítulo 2](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html): un pedido con **propósito**, **datos**, **interacción** y **estilo**. Escribe su primer pedido:

### Prompt para la IA: Encuesta de satisfacción de las Arvejas en conserva

```
Crea un artefacto con una encuesta corta para clientes que probaron las Arvejas en conserva (caja de 24 × 400 g, US$52,80), un producto nuevo de Alimentos Ejemplo. La usará Andrea Salas, de mercadeo, para saber si el producto gusta y si el precio se siente justo.

Preguntas, en este orden:
1. ¿Dónde las compraste? Opción única: supermercado, tienda de barrio o en línea.
2. ¿Qué tan satisfecho estás con el sabor? Escala de 1 (nada) a 5 (muy satisfecho).
3. ¿Y con el precio? Misma escala de 1 a 5.
4. ¿Qué tan probable es que las recomiendes a un amigo? Escala de 0 a 10.
5. ¿Algo que quieras contarnos? Texto libre, opcional.

Interacción: una pregunta por pantalla, con el botón principal «Siguiente», un indicador «Pregunta 2 de 5» y, al final, el botón principal «Enviar respuestas». Al enviar, muestra un mensaje de agradecimiento.

Estilo: verde #2E6B3A, mostaza #E0A526 como acento, fondo crema #FFF8EC y texto #1F2421. Letra grande y botones fáciles de tocar en el celular.

Datos: no pidas nombre ni correo. Todo lo que muestres como ejemplo debe decir «Datos de ejemplo».
```

La primera versión sale rápida y se ve bien, con los defectos de casi toda primera versión: se puede pulsar «Siguiente» sin contestar, no hay aviso si algo falta y no queda claro dónde fue a parar la respuesta. Ninguno es un fallo de Claude: lo que no se pide se resuelve a criterio de quien construye. Las siguientes secciones los corrigen con pedidos cortos. El patrón del [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) sigue valiendo: **un cambio por vez**.

## Las partes de un formulario: etiquetas, campos, ayuda, validación y botón de envío, con sus nombres exactos

Para pedir cambios sin ambigüedad, Andrea usa los nombres de «[Anatomía de una página web](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html)». Un formulario tiene siempre las mismas piezas:

- La **etiqueta del campo** (*label*): el texto fijo que dice qué se pide, visible encima del campo.
- El **campo de texto** (*text field*): donde se escribe.
- El **marcador de posición** (*placeholder*): el ejemplo en gris dentro del campo, que se borra al escribir; no reemplaza a la etiqueta.
- El **texto de ayuda** (*helper text*): una línea debajo del campo con una pista («Puedes escribirlo con o sin espacios»).
- El **mensaje de error** (*error message*): lo que aparece cuando el dato no sirve.
- El **botón principal** (*primary button*), con un verbo: «Enviar solicitud», no «Aceptar».

*Diagrama: **Las partes del formulario de solicitud de muestras.** A la izquierda, el formulario con sus piezas señaladas: etiqueta del campo, campo de texto, marcador de posición, texto de ayuda, mensaje de error, casilla de aceptación y botón principal «Enviar solicitud». A la derecha, cada pieza con su nombre en español y en inglés y la frase con que se le pide a Claude.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html#10-diagrama-1))

Cada nombre ahorra una ronda de ida y vuelta: «Pon la etiqueta del campo encima de cada campo de texto y deja el botón principal «Enviar solicitud» al final, a todo el ancho en el celular» le dice a Claude lo que «Que el formulario se vea más claro» deja a su criterio.

El segundo ejemplo de Andrea es el **formulario de solicitud** que le pide a Claude para que las tiendas de barrio pidan muestras. Lo describe con el mismo molde:

### Prompt para la IA: Formulario de solicitud de muestras

```
Crea un artefacto con un formulario para que una tienda pida cajas de muestra de las Arvejas en conserva (hasta 5 por negocio).

Campos, cada uno con su etiqueta del campo encima:
- Nombre del negocio (campo de texto, obligatorio).
- Correo electrónico (campo de texto, obligatorio, con marcador de posición «nombre@correo.com»).
- Teléfono (campo de texto, obligatorio, con texto de ayuda «Puedes escribirlo con o sin espacios»).
- Cajas de muestra (número de 1 a 5, obligatorio).
- Ciudad (selector con Asunción, Bogotá, Lima, Montevideo, Panamá, Quito, San José y Santiago, obligatorio).
- Casilla «Acepto que me contacten por esta solicitud» (obligatoria).

Botón principal «Enviar solicitud». Marca los campos obligatorios con un asterisco y escribe «* Campo obligatorio» al pie.

Estilo: verde #2E6B3A, mostaza #E0A526 de acento, fondo crema #FFF8EC y texto #1F2421. Una sola columna, que se vea bien en el celular.

Todavía no definas los mensajes de error: los pediré aparte.
```

Pedir lo que **todavía no** se quiere también es una técnica: Andrea revisa primero las piezas y deja los errores para la siguiente sección.

## Qué tipo de control para qué pregunta: opción única, opción múltiple, escala, texto libre y lista desplegable

Elegir el control es elegir **cuánto trabajo le das a quien responde** y **qué tan limpias salen las respuestas**:

| Si la pregunta es… | El control es… | Ejemplo de Andrea |
|---|---|---|
| Una sola respuesta entre pocas opciones (hasta unas seis) | botones de opción (*radio buttons*) | «¿Dónde las compraste?» |
| Varias respuestas entre pocas opciones | casillas (*checkboxes*) | «¿Para qué las usaste?» (sopa, ensalada, guarnición…) |
| Una respuesta entre siete o más opciones | selector (*select*, la lista que se abre) | «Ciudad» |
| Un grado entre dos extremos | **escala** de botones de opción en fila, con sus extremos rotulados | «¿Qué tan satisfecho estás con el sabor?», de 1 a 5 |
| Un valor en un rango continuo | deslizador (*slider*) | «Precio máximo que pagarías» |
| Algo que no se puede prever | **área de texto** (*text area*, un campo de texto de varias líneas) | «¿Algo que quieras contarnos?» |

*Diagrama: **Mapa de decisión: qué control para cada pregunta.** Empieza en «¿Qué vas a preguntar?». Un texto imprevisible va a «área de texto, opcional». Una elección pregunta «¿una o varias?»: si es una, «¿cuántas opciones?» (pocas, botones de opción; muchas, selector); si son varias, casillas. Un grado entre dos extremos va a una escala con los extremos rotulados. Cada hoja muestra un ejemplo de la encuesta de las Arvejas.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html#10-diagrama-2))

Tres decisiones pequeñas cambian la calidad de las respuestas:

- **Escala con extremos rotulados.** Un «3» solo no significa nada: «1 = nada satisfecho» y «5 = muy satisfecho» sí. Las escalas de este tipo se llaman **escalas de tipo Likert** (*Likert scale*); en «Para investigar» está la pista.
- **La escala de 0 a 10** de la pregunta de recomendación tiene un uso particular: con ella se calcula el *Net Promoter Score* (**NPS**, puntaje neto de recomendación). Quienes responden 9 o 10 son **promotores**; 7 u 8, **pasivos**; de 0 a 6, **detractores**. El NPS es el porcentaje de promotores menos el de detractores, entre −100 y +100. Es una convención del mercado ([la presentó Reichheld en 2003](https://hbr.org/2003/12/the-one-number-you-need-to-grow)), no una ley: sirve para comparar una encuesta con la siguiente.
- **Obligatorias, las justas.** Cada pregunta obligatoria sube la probabilidad de que alguien abandone: Andrea deja obligatorias las cuatro primeras y opcional el comentario.

Al pedirlo, nombra el control: «Escala de 1 a 5 con **botones de opción en fila**, y debajo «1 = nada satisfecho» y «5 = muy satisfecho»». Si no, Claude puede escoger un deslizador, que no deja claro si «no contesté» y «contesté 3» son lo mismo.

## Los estados que se olvidan: error, campo obligatorio, éxito y vacío

Un formulario pasa por varios **estados** (*states*), y la primera versión de casi cualquier formulario hecho con inteligencia artificial (*artificial intelligence*, IA) trae solo el feliz. Los cuatro que se olvidan:

- **Campo obligatorio** (*required field*): marcado desde antes de escribir, no solo después del error.
- **Error** (*error*): el dato no sirve. El mensaje dice qué pasó y cómo se arregla, sin culpar: «Al correo le falta el final, por ejemplo .com», no «Correo inválido».
- **Éxito** (*success*): el envío salió bien, con una confirmación que dice qué pasa después.
- **Vacío** (*empty state*): todavía no hay nada que mostrar (por ejemplo, el resumen de una encuesta sin respuestas).

*Diagrama: **Los cuatro estados de un campo y de un formulario.** Cuatro tarjetas en fila con el mismo campo «Correo electrónico»: reposo (etiqueta, campo y texto de ayuda), con error (borde rojo, icono y mensaje), con éxito (borde verde y «Solicitud enviada») y estado vacío (la pestaña «Resumen» sin respuestas). Debajo de cada tarjeta, la frase del prompt que la produce.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html#10-diagrama-3))

Andrea nombra los cuatro estados y **dice cuándo** validar (mientras se escribe, al salir del campo o al enviar; [capítulo 7 de Anatomía](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html)):

### Prompt para la IA: Estados del formulario de solicitud

```
En el formulario de solicitud de muestras, agrega estos estados y no cambies nada más del diseño:

1. Campo obligatorio: los seis campos llevan asterisco, y al pie dice «* Campo obligatorio».
2. Error: valida al pulsar «Enviar solicitud». Si hay errores, muestra arriba una lista «Hay N campos por corregir» con enlaces a cada campo, marca el borde de cada campo con problema y escribe debajo un mensaje que diga qué pasó y cómo se arregla. Ejemplo para el correo: «Al correo le falta el final (por ejemplo, .com). Ejemplo: tienda@correo.com». Nunca uses «inválido» ni culpes a quien escribe. Lleva el foco (el cursor) al primer campo con error.
3. Reglas: el teléfono lleva entre 7 y 10 números; las cajas de muestra son un número entero de 1 a 5; la ciudad y la casilla son obligatorias.
4. Éxito: si todo está bien, muestra un aviso emergente «Solicitud enviada. Te responderemos en 2 días hábiles» y vacía el formulario.
5. Los datos que ya escribió la persona no se borran si hay un error.
```

El laboratorio muestra las dos versiones: la del primer pedido y la de este.

> **Laboratorio interactivo: Formulario con errores**
>
> Rellena el formulario con datos malos (o usa «Cargar datos malos», «Solo un correo mal escrito» y «Todo vacío») y pulsa «Enviar solicitud». Cambia entre «Prompt corto» y «Prompt con estados» y compara los mensajes y los defectos que cada versión deja pasar. Con «Cargar datos buenos» ves el éxito.
>
> El laboratorio no usa inteligencia artificial: las dos versiones son formularios ya construidos que muestran lo que suele salir de cada tipo de prompt. Datos de ejemplo; nada se envía a ningún sitio. Esquema simplificado, no es la interfaz real de Claude.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html#10-lab-1

El correo mal escrito es el caso más instructivo: la versión sin estados lo acepta y Andrea se queda con una solicitud a la que no puede responder.

### Práctica (en el navegador): Recorre un formulario público solo con el teclado

Vas a probar, sin ratón, un formulario público de ejemplo. No envías datos reales.

1. Abre en el navegador la página de ejemplo de [campo de texto](https://design-system.service.gov.uk/components/text-input/), o la de [botones de opción](https://design-system.service.gov.uk/components/radios/), del sistema de diseño del gobierno del Reino Unido (*GOV.UK Design System*), una referencia pública que trae formularios de demostración.
2. Aparta el ratón. Pulsa la tecla **Tab** para avanzar de un control al siguiente y **Mayúscula + Tab** para retroceder. En los botones de opción, usa las flechas para elegir.
3. Cuenta cuántas veces pulsas Tab hasta llegar a cada control y anota si el orden sigue el orden en que lo lees.
4. Fíjate en cómo se ve el **foco** (el contorno que marca dónde estás).
5. Escribe el pedido que le harías a Claude para que **tu** formulario se comporte igual.

**Qué observar:** si el orden de Tab es el mismo que el de lectura, si el foco se ve con claridad en cada control y si se llega a todo sin ratón. Un formulario que no se recorre con teclado le cierra la puerta a quien usa un lector de pantalla. Lo que falte se pide así: «Haz que el foco de los campos de texto tenga un contorno de 3 px bien visible y que el orden de Tab siga el orden de lectura». Las pautas de accesibilidad **WCAG** (*Web Content Accessibility Guidelines*) están en el [capítulo 13 de Anatomía](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html).

## Cuestionarios con puntaje: sumar, ponderar y mostrar un resultado que se explica

El tercer pedido de Andrea es un **cuestionario con puntaje**, que convierte las respuestas en un número: un **índice de satisfacción** de las Arvejas con cinco preguntas de 1 a 5 (sabor, precio, presentación, tamaño de la caja y probabilidad de recomendar).

Hay dos decisiones de criterio, no de programación:

1. **Convertir cada respuesta a la misma regla.** Una respuesta de 1 a 5 pasa a una escala de 0 a 100: un 1 vale 0, un 3 vale 50 y un 5 vale 100.
2. **Decidir cuánto pesa cada pregunta.** El **puntaje ponderado** (*weighted score*) es un promedio donde algunas preguntas cuentan más. Como en la boleta del colegio, una materia con más horas pesa más. El puntaje es la suma de cada pregunta por su peso, dividida por la suma de los pesos.

**El peso es una decisión, no un dato**: si Andrea cree que el sabor manda, el mismo cliente sacará otro puntaje. Por eso el artefacto debe mostrar los pesos y explicar el resultado:

### Prompt para la IA: Índice de satisfacción de las Arvejas

```
Crea un artefacto con un cuestionario de 5 preguntas sobre las Arvejas en conserva, cada una con botones de opción de 1 (nada satisfecho) a 5 (muy satisfecho): sabor, precio, presentación, tamaño de la caja y probabilidad de recomendar.

Cálculo: convierte cada respuesta a una escala de 0 a 100 (1 = 0, 3 = 50, 5 = 100). El puntaje final es el promedio ponderado de las cinco preguntas. Cada pregunta tiene un peso de 0 a 10 que se puede cambiar con un deslizador; los pesos iniciales son sabor 3, precio 3, presentación 2, tamaño 1 y recomendar 3.

Resultado: muestra el puntaje (de 0 a 100) en una tarjeta grande, una interpretación en palabras («Muy satisfecho» desde 75; «Satisfecho, con reservas» de 50 a 74,9; «Poco satisfecho» bajo 50) y una barra por pregunta que muestre cuántos puntos aportó.

Importante: agrega una pestaña «Cómo se calcula» con la fórmula escrita y un ejemplo, y escribe «Los pesos son un criterio del equipo de mercadeo» junto a los deslizadores. Si todos los pesos están en 0, muestra el mensaje «Elige al menos un peso mayor que cero» en lugar de un número.
```

La última línea cubre un caso extremo que casi nunca se pide: con todos los pesos en cero, la cuenta divide entre cero. El [capítulo 8](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html) trata las pruebas de casos extremos.

> **Laboratorio interactivo: Cuestionario con puntaje**
>
> Un cliente de ejemplo contestó: sabor 5, precio 2, presentación 4, tamaño 4 y recomendar 3. Cambia el peso de cada pregunta con los deslizadores, o prueba los cuatro criterios («Los pesos que pidió Andrea», «Todos iguales», «El precio manda» y «El sabor manda»), y mira cómo cambian el puntaje, la interpretación y lo que aporta cada pregunta. También puedes cambiar las respuestas.
>
> El laboratorio no usa inteligencia artificial: aplica la misma cuenta que se le pidió a Claude. Cada respuesta de 1 a 5 se pasa a 0-100 (1 = 0, 3 = 50, 5 = 100) y el puntaje es el promedio ponderado. Esquema simplificado.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html#10-lab-2

Con los pesos de Andrea, el mismo cliente saca 62,5 puntos («Satisfecho, con reservas»); con el precio como criterio dominante, 48,7 («Poco satisfecho»); con el sabor, 76,3 («Muy satisfecho»). Nada cambió en el cliente: cambió quién decidió qué importa.

### Práctica (en el navegador): Reproduce el puntaje en una hoja de cálculo

Usa la hoja de cálculo del navegador que ya tengas, sin datos de tu empresa.

1. Escribe las cinco respuestas (5, 2, 4, 4 y 3) en una columna y los pesos (3, 3, 2, 1 y 3) en otra.
2. Convierte cada respuesta a 0-100 con (respuesta − 1) ÷ 4 × 100.
3. Calcula el puntaje con SUMAPRODUCTO (SUMPRODUCT en inglés) dividido entre la suma de los pesos.
4. Cambia el peso del precio a 10 y recalcula.

**Qué observar:** que obtienes 62,5 con los pesos iniciales y 48,7 con el precio en 10, como en el laboratorio. Si coinciden, tienes una segunda fuente; si no, descubriste un error antes de enseñarlo.

## El resumen para quien responde y para quien analiza: gráficos de las respuestas de ejemplo

Una encuesta tiene dos lectores distintos.

- **Quien responde** quiere saber que su respuesta llegó: basta un mensaje de éxito.
- **Quien analiza** (Andrea) quiere el panorama: cuántas respuestas hay, qué proporción está satisfecha y cómo se reparten los canales.

Para el segundo, Andrea pide una pestaña «Resumen» con datos de ejemplo y **le dice cuáles**, en vez de dejar que Claude invente ([capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html)):

### Prompt para la IA: Pestaña «Resumen» con respuestas de ejemplo

```
Agrega a la encuesta una pestaña «Resumen» con estos 120 resultados de ejemplo (rotúlalos «Datos de ejemplo»):

- ¿Dónde las compraste? Supermercado 54, tienda de barrio 36, en línea 30.
- Satisfacción con el sabor (1 a 5): 1 = 4, 2 = 8, 3 = 20, 4 = 44, 5 = 44.
- Satisfacción con el precio (1 a 5): 1 = 12, 2 = 22, 3 = 38, 4 = 30, 5 = 18.
- Recomendación (0 a 10): 48 promotores (9 o 10), 42 pasivos (7 u 8) y 30 detractores (0 a 6).
- Comentarios: 31 personas escribieron algo.

Muestra: una tarjeta de indicador (*KPI card*) con el total de respuestas; el porcentaje satisfecho con el sabor y con el precio (respuestas 4 y 5); el NPS, con su fórmula escrita al lado; un gráfico de barras horizontales por canal; y las barras de 1 a 5 de sabor y de precio, con el número de personas sobre cada barra. Si no hay respuestas, muestra el estado vacío: «Todavía no hay respuestas. Comparte el enlace de la encuesta para empezar».
```

Las cuentas son sencillas y Andrea las puede comprobar a mano: 88 de 120 respondieron 4 o 5 en el sabor, o **73,3 %** satisfechos; en el precio, 48 de 120, o **40,0 %**. El NPS es (48 − 30) ÷ 120 = **+15**. El canal principal es el supermercado, con 54 respuestas (45,0 %).

*Diagrama: **El resumen de la encuesta de las Arvejas (120 respuestas de ejemplo).** Cuatro bloques: la tarjeta «120 respuestas»; las barras de canal (54, 36 y 30); las barras de 1 a 5 del sabor y del precio, con el 73,3 % y el 40,0 % de satisfechos destacados; y la barra apilada del NPS (30 detractores, 42 pasivos y 48 promotores, «NPS +15»). Cada gráfico lleva el número sobre la barra, no solo el color.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html#10-diagrama-4))

Dos cuidados al leerlo. Primero, **no hay causa**: la encuesta dice que el precio gusta menos que el sabor, no por qué. Segundo, **la muestra es pequeña y no es aleatoria**: contestan los clientes que quieren contestar, y 30 de «en línea» son pocos para concluir por canal. El curso de [tableros de indicadores](https://aaramirez.github.io/tableros-de-indicadores/temario.html) lo trata a fondo. Y el gráfico debe leerse sin color: por eso se piden **números sobre las barras** (más en el [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html)).

## Recoger respuestas de otras personas: el almacenamiento compartido, quién puede ver qué y por qué no es lo mismo que una herramienta de encuestas

Hasta aquí la encuesta funciona con datos de ejemplo. El salto grande es recoger respuestas **reales** de personas distintas, y ahí el artefacto necesitaría guardarlas en algún sitio. Según la ayuda de Anthropic, hay dos modos de **almacenamiento persistente** (*persistent storage*), disponibles en los planes Pro, Max, Ultra, Team y Enterprise:

- **Personal**: las entradas de cada persona se guardan aparte. Sirve para un diario o una lista de verificación, no para una encuesta, porque Andrea nunca vería lo que escribieron los demás.
- **Compartido**: todos ven y trabajan con los mismos datos. Es el que haría falta aquí.

El límite por defecto es de 100 MB y 25.000 registros por artefacto, lo que llegue primero. Para 120 respuestas sobra (más en los capítulos [4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) y [5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html)).

**Lo que haría falta, según la ayuda**, para que otra persona guarde su respuesta: que el artefacto use almacenamiento compartido, que Andrea lo comparta con esa persona y que el nivel de acceso sea «contribuir». Ese nivel existe solo en los planes Team y Enterprise y con datos compartidos ([ayuda: compartir artefactos](https://support.claude.com/en/articles/9547008-share-artifacts)). La ayuda no describe este camino para los demás planes ni para cualquiera con el enlace: no lo des por hecho y pruébalo con una persona real, sin tu cuenta, antes de mandar la encuesta.

*Diagrama: **El camino de una respuesta con almacenamiento compartido, según lo que describe la ayuda.** De arriba abajo: la persona abre el enlace del artefacto; contesta y pulsa «Enviar respuestas»; la respuesta se guarda en el almacenamiento compartido; Andrea abre la pestaña «Resumen» y la ve. Los pasos 2 y 3 llevan el rótulo «si el plan y el nivel de acceso lo permiten». A la derecha, tres avisos: quien edita ve todas las respuestas, el artefacto no identifica por sí mismo a quien responde y hay un límite de 100 MB y 25.000 registros. Abajo, la salida hacia «una herramienta de formularios del mercado» con las señales de cuándo cruzar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html#10-diagrama-5))

Tres cuidados:

1. **Quién puede ver qué.** Con almacenamiento compartido «todos ven y trabajan con los mismos datos». La advertencia de la ayuda es esta: antes de escribir algo sensible, revisa si el artefacto usa almacenamiento compartido y quién puede editarlo. Lo que sigue es una consecuencia razonable, no un dato de la ayuda: una encuesta compartida con todo el equipo puede dejar a todo el equipo leyendo las respuestas de todos.
2. **Quién abre el enlace.** El artefacto es una página estática y, según la [documentación de Claude Code](https://code.claude.com/docs/en/artifacts), **no autentica por sí misma** a quien la abre. De ahí se deduce, como inferencia, que no sabe quién es cada persona y no puede evitar que una misma persona responda dos veces. Si la encuesta es para clientes de fuera, eso importa; si es para diez compañeros, quizá no.
3. **Quién puede abrirlo.** Un artefacto empieza privado; Andrea decide quién lo ve, según el plan y el administrador ([capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html)).

Y un cuarto cuidado: si Andrea le pide a Claude que resuma los comentarios libres con IA *dentro* de la encuesta, el uso de esa IA cuenta en el plan de **cada persona que abre el artefacto**, no en el de ella. Mejor dejar la IA en el análisis que hace Andrea después.

> **En la práctica.** Una forma sensata de usar los artefactos es como **prueba piloto** de una encuesta: se arma con Claude, se prueba entre colegas, se ajustan las preguntas y, cuando está lista, se pasa a una herramienta de formularios, que está hecha para recoger respuestas.

## Privacidad y el paso a una herramienta de formularios del mercado: qué preguntas no se hacen, dónde van los datos y cuándo la encuesta deja de ser un artefacto

Conviene decidir **qué no se pregunta**: en la hoja del restaurante no se pide el documento de identidad. En protección de datos se llama **minimización de datos** (*data minimization*): recoger solo lo que se necesita para el fin declarado, como dice el [artículo 5 del Reglamento General de Protección de Datos](https://gdpr-info.eu/art-5-gdpr/) de la Unión Europea (referencia pública; las leyes de tu país pueden pedir más o distinto, y **la persona de tu empresa que lleva los datos personales decide**, no Claude). En la práctica:

- **Si no lo vas a usar, no lo preguntes.** Nombre, correo y teléfono solo si vas a contactar a la persona, y dilo en la pregunta.
- **Evita los datos sensibles** (salud, religión, orientación, finanzas personales, ubicación exacta): una encuesta de sabor no los necesita.
- **Dilo antes de preguntar**: para qué se usan las respuestas, quién las ve y por cuánto tiempo.
- **Pide consentimiento con una casilla** cuando guardes datos que identifiquen a alguien, como «Acepto que me contacten por esta solicitud».
- **No pegues respuestas reales de clientes en una conversación** con Claude sin saber qué permite la política de tu empresa (el [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) tiene la lista de revisión).

Y llega la pregunta de este capítulo: ¿cuándo deja de bastar el artefacto? Las herramientas de formularios del mercado (por ejemplo, [Google Forms](https://workspace.google.com/products/forms/), [Tally](https://tally.so/) o [Typeform](https://www.typeform.com/), solo como ejemplos públicos) están hechas para recoger respuestas: muchas las mandan a una hoja de cálculo, avisan por correo, controlan duplicados cuando se inicia sesión y exportan. Las señales de que conviene el paso:

| Señal | Qué significa |
|---|---|
| Responden **clientes reales** de fuera de la empresa | No sabes quién entra ni evitas duplicados |
| Hay **datos personales** o sensibles | Necesitas saber dónde se guardan, quién accede y cómo se borran |
| Quieres **exportar** o cruzar con otra base | Una herramienta de formularios ya lo trae |
| El volumen **se acerca al límite** (25.000 registros) | El artefacto se queda corto |
| La encuesta **se repite** cada mes o cada trimestre | Alguien debe mantenerla; vuelve a tocar el [capítulo 13](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html) |

La regla de Andrea: **el artefacto sirve para diseñar y probar la encuesta; la herramienta de formularios, para recoger respuestas de verdad**. Las preguntas y los textos se llevan de un lado a otro: el prompt guardado vale tanto como el artefacto.

### Pruébate

- **¿Por qué la etiqueta del campo no puede ser solo el marcador de posición?**
  Respuesta: Porque el marcador desaparece al escribir; la etiqueta queda siempre visible, encima del campo.
- **¿Qué control pide Andrea para la satisfacción con el sabor y por qué no un deslizador?**
  Respuesta: Una escala de 1 a 5 con botones de opción en fila y extremos rotulados; con deslizador no queda claro si la persona contestó.
- **¿Qué cuatro estados se olvidan casi siempre al pedir un formulario?**
  Respuesta: Campo obligatorio, error, éxito y vacío. La primera versión suele traer solo el estado feliz.
- **En el índice de satisfacción, el mismo cliente saca 62,5 con los pesos de Andrea y 48,7 con el precio en 10. ¿Qué cambió en el cliente?**
  Respuesta: Nada: cambió quién decidió cuánto pesa cada pregunta. Los pesos son un criterio, por eso el artefacto debe mostrarlos y explicar el resultado.
- **¿Por qué el almacenamiento compartido exige cuidado con los datos sensibles?**
  Respuesta: Porque todos ven y trabajan con los mismos datos, y la ayuda pide revisar quién puede editarlo antes de escribir algo sensible; además, el artefacto no identifica por sí mismo a quien responde.
- **¿Cuándo conviene pasar a una herramienta de formularios?**
  Respuesta: Con clientes reales, datos personales, exportación, volumen cerca del límite o encuesta repetida.

La idea clave: **Un formulario se pide con sus controles, sus errores y su privacidad pensados: recoger respuestas reales exige una herramienta pensada para guardarlas.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **escala de tipo Likert** y por qué muchas encuestas usan 5 o 7 puntos en lugar de 10?
   Pista: busca «escala Likert qué es».
2. ¿Qué es el **margen de error** de una encuesta y de qué depende el tamaño de la muestra?
   Pista: busca «margen de error tamaño de muestra encuesta».
3. ¿Cómo se corrige o se pondera una encuesta cuando contestan sobre todo los clientes más contentos o más molestos (el **sesgo de no respuesta**, *non-response bias*)?
   Pista: busca «ponderación encuesta sesgo de no respuesta».
4. ¿Cómo define la ley de protección de datos de tu país un **dato personal sensible** y qué exige a quien lo recoge?
   Pista: busca el nombre de esa ley y «datos sensibles».
5. ¿Qué es un **CAPTCHA** y cómo distinguen las herramientas de formularios a una persona de un programa automático (*bot*)?
   Pista: busca «CAPTCHA qué es» y «limitar una respuesta por persona formulario».

### Para saber más

- [Ayuda de Anthropic: qué son los artefactos y cómo se usan (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · ayuda oficial
- [Ayuda de Anthropic: compartir artefactos (inglés)](https://support.claude.com/en/articles/9547008-share-artifacts) · ayuda oficial
- [Documentación de Claude Code: artefactos (inglés)](https://code.claude.com/docs/en/artifacts) · documentación oficial
- [GOV.UK Design System: patrón de páginas de preguntas (inglés)](https://design-system.service.gov.uk/patterns/question-pages/) · referencia
- [GOV.UK Design System: mensaje de error (inglés)](https://design-system.service.gov.uk/components/error-message/) · referencia
- [W3C: identificación de errores, WCAG 2.2 (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html) · norma
- [W3C: tutorial de formularios accesibles (inglés)](https://www.w3.org/WAI/tutorials/forms/) · tutorial
- [Nielsen Norman Group: diseño de formularios web (inglés)](https://www.nngroup.com/articles/web-form-design/) · lectura
