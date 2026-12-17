---
titulo: "Qué es un artefacto: de la conversación a la herramienta que se toca"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es un artefacto: de la conversación a la herramienta que se toca

*Tomás Quintero, analista de inteligencia de negocios de Alimentos Ejemplo, quiere ver el avance de las ventas contra la meta. Claude le puede explicar el tablero con un párrafo o construírselo como una página que él mueve y comparte. Este capítulo explica qué es esa segunda cosa, un artefacto: qué se puede construir, con qué está hecho por dentro, dónde se ve y dónde queda, cuándo conviene y qué plan se necesita. Harás dos laboratorios y conocerás los ocho ejemplos que recorre el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html.

**Tomás Quintero** es analista de inteligencia de negocios (*Business Intelligence*, BI) en **Alimentos Ejemplo**, un fabricante ficticio de alimentos envasados. Cada semana alguien le pregunta lo mismo: «¿cómo vamos contra la meta del mes?». Hoy, al 20 de noviembre, las ventas acumuladas son de US$5,50 millones y la meta del mes es de US$8,5 millones. Tomás le pega esos datos a Claude, el asistente de inteligencia artificial (*artificial intelligence*, IA) de Anthropic, y le pide: «Explícame cómo vamos». Recibe un párrafo muy claro. La semana siguiente tiene que pedirlo otra vez, con otros números. Entonces cambia el pedido: «Constrúyeme una página donde yo cambie las ventas acumuladas y vea el avance contra la meta». Esta vez Claude no responde con un párrafo: arma algo que Tomás puede **tocar**. Eso es un artefacto, y este curso trata de aprender a pedirlos, mejorarlos, compartirlos y revisarlos.

Una advertencia antes de empezar. Lo que aquí se dice del producto sale de la ayuda oficial de Anthropic, leída el 16 de diciembre de 2026, y el producto cambia rápido: los nombres de los botones, los planes y las funciones nuevas llegan cada pocos meses. Lo que se dice del producto sale de la ayuda de Anthropic enlazada, leída en diciembre de 2026, y la ayuda vigente manda sobre este texto. Lo que no lleva enlace es explicación de este curso.

## La cocina y la mesa: la conversación es donde se habla, el artefacto es lo que queda servido para usar

En un restaurante, la cocina es donde se conversa, se prueba y se corrige: «menos sal», «¿le ponemos limón?», «hágalo otra vez». La mesa es otra cosa: es donde llega el plato ya servido, listo para comerse. Nadie come en la cocina, y nadie discute la receta en la mesa.

> **Imagínalo así.** La cocina y la mesa. La conversación con Claude es la cocina: ahí se habla, se aclara y se corrige. El **artefacto** (*artifact*) es el plato servido: lo que Claude construye para que lo uses, no solo para que lo leas. Un tablero que se mueve, una calculadora, un diagrama o una presentación quedan en la mesa, al lado de la conversación.

La ayuda oficial de Anthropic lo define casi así: un artefacto es «cualquier cosa que Claude hace para ti y que pondrías frente a alguien» (fuente: [qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)). Esa frase sirve de brújula: si lo que pides lo vas a poner frente a un colega, a una jefa o a ti mismo la semana próxima, probablemente quieres un artefacto.

*Diagrama: **La cocina y la mesa.** A la izquierda, la conversación: Tomás pide, Claude pregunta, Tomás aclara. Una flecha («Claude lo construye») lleva a la derecha, al artefacto: el tablero «Ventas · noviembre 2026», ya servido, con tarjetas de valores, un estado escrito («Atrasado») y un filtro de región. Lo de la izquierda se lee; lo de la derecha se toca, se copia y se comparte.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html#01-diagrama-1))

La diferencia no es de belleza sino de uso. El párrafo que recibió Tomás era correcto, pero era una foto: para cambiar un número tenía que volver a pedirlo todo. El tablero es una herramienta: cambia un valor y todo se recalcula. Es la idea central del curso, y el título de su portada la resume: no le pidas a la IA que te explique el tablero, pídele que te lo construya.

## Qué es un artefacto y qué no: una respuesta en texto, un fragmento de código y un artefacto no son lo mismo

La ayuda de Anthropic enumera lo que puede ser un artefacto: documentos, fragmentos de código, sitios de una sola página, imágenes, diagramas y flujos, tableros y pequeñas herramientas interactivas. Lo que tienen en común es que son **contenido autocontenido**: se entienden sin la conversación, se pueden abrir aparte y alguien más podría usarlos.

En el chat, Claude los muestra como artefacto cuando el contenido es largo (más o menos, más de 15 líneas) y se sostiene solo. Una explicación breve o una cifra suelta, en cambio, se queda en la conversación como texto. Tres cosas se parecen pero no son lo mismo:

- Una **respuesta en texto** se lee en la conversación y se queda en el historial del chat. Explicar qué es el ritmo de ejecución es una respuesta en texto.
- Un **fragmento de código** corto aparece en un recuadro dentro de la conversación. Se copia, pero no se «usa» ahí: hay que llevarlo a otro lugar (esto es una explicación de este curso, no una regla del producto).
- Un **artefacto** aparece en un panel aparte, junto a la conversación, y se queda guardado. Se prueba ahí mismo.

*Diagrama: **Tres cosas que se parecen.** Una tabla con tres columnas (respuesta en texto, fragmento de código y artefacto) y cuatro filas: dónde aparece, qué haces con él, dónde queda y un ejemplo de Tomás. Solo la columna del artefacto, resaltada, sale de la conversación: aparece en un panel, se toca, se comparte y queda en la biblioteca.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html#01-diagrama-2))

Un artefacto tampoco es un programa instalado ni una aplicación de la empresa. Es una pieza pequeña y aislada, pensada para probar una idea o resolver una necesidad concreta. El capítulo 5 explica sus límites con detalle; por ahora basta recordar que sirve para **calcular, mostrar y recoger**, no para conectarse libremente a los sistemas de la empresa.

## Qué se puede construir y con qué está hecho por dentro: página HTML, componente de React, imagen vectorial SVG, diagrama, documento y presentación

Por fuera, un artefacto es lo que ves: un tablero, una calculadora, un dibujo. Por dentro, cada uno está hecho con un formato distinto, y conviene conocer los nombres porque Claude los usa y tú puedes pedirlos. **No tienes que escribir nada de esto:** Claude lo escribe. Pero saber qué es cada uno te ayuda a pedir y a entender lo que recibes.

- Una **página HTML** (*HyperText Markup Language*, lenguaje de marcado de hipertexto) es una sola página que se abre en el navegador, igual que cualquier sitio. Es el formato más común del curso: casi todos los tableros y calculadoras son una página.
- Un **componente de React** es una página armada con piezas reutilizables. React es la biblioteca de interfaces más usada. Para quien pide, se ve igual que una página HTML; por dentro permite construir herramientas con más partes que se actualizan juntas, como un simulador.
- Una **imagen vectorial SVG** (*Scalable Vector Graphics*, gráficos vectoriales escalables) es un dibujo hecho con formas y texto, no con puntos de color. Se ve nítido a cualquier tamaño y se puede insertar en una presentación.
- Un **diagrama** es un dibujo de cajas y flechas. Puede describirse con texto (por ejemplo, con una herramienta pública llamada Mermaid, que usarás en el capítulo 9) o dibujarse en SVG.
- Un **documento** es texto largo con títulos, listas y tablas, que se edita directamente. Una **presentación** son diapositivas que se recorren con el teclado.

La ayuda de Anthropic llama **plantillas** (*templates*) a los puntos de partida para documentos, presentaciones y otros: Docs, Slides y Design están en todos los planes; Data, en Pro en adelante; Sheets y Whiteboards, en beta y desde Pro; y Motion, en beta para Team y Enterprise. Este curso se concentra en las **páginas interactivas**, y los documentos y las presentaciones se tratan donde hacen falta. Las plantillas y todas las funciones del producto están en el curso hermano [«Claude de punta a punta»](https://aaramirez.github.io/funcionalidades-de-claude/); las plantillas, en su [capítulo 10](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html).

*Diagrama: **Seis formatos y lo que verás por dentro.** Seis tarjetas, cada una con un formato (página HTML, componente de React, imagen SVG, diagrama, documento y presentación), una frase de qué es y un ejemplo del curso. Abajo, un recuadro con tres líneas de lo que verías escrito si abres una página HTML por dentro: nombres entre signos «menor que» y «mayor que», con el mismo texto que ves en pantalla.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html#01-diagrama-3))

Para sentir la diferencia entre formas, sirve el pedido más sencillo de Tomás: el avance de las ventas al 20 de noviembre. Puede entregarse como tabla de texto, como documento, como gráfico SVG o como página interactiva. Las cuatro dicen lo mismo con US$5,50 millones. Mueve las ventas acumuladas y mira cuál de las cuatro responde.

> **Laboratorio interactivo: Un mismo pedido, cuatro formas**
>
> Elige una de las cuatro formas del resultado (tabla de texto, documento, gráfico SVG o página interactiva) y mira, debajo, qué puedes hacer con cada una. Mueve el control de las ventas acumuladas: solo la página interactiva se recalcula; las otras tres son una foto que sigue mostrando US$5,50 M. La lectura te dice el avance, el **ritmo de ejecución** (*run rate*, la proyección de dónde cerraría el mes si las ventas siguen como van) y el **ritmo necesario** (lo que habría que vender por día en los días que quedan para llegar a la meta) cuando mueves el control.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html#01-lab-2

Fíjate en que la página interactiva es la única que recalcula el ritmo de ejecución. Con US$5,50 millones en 20 días, la proyección al cierre es de US$8,25 millones, el 97,1 % de la meta. Cómo se calcula y cómo se explica está en el capítulo 6.

## Dónde se ve y dónde queda: junto a la conversación, en la biblioteca de artefactos, en el escritorio y en el celular

Cuando Claude construye un artefacto, lo muestra en un **panel junto a la conversación**. A la izquierda sigues hablando; a la derecha ves la herramienta funcionando. Si le pides un cambio, el panel se actualiza. Ese es el vaivén de todo el curso: pedir, mirar, corregir.

Todo artefacto queda guardado en la **biblioteca de artefactos** (*artifacts library*), la página `claude.ai/artifacts`, donde los encuentras otra vez sin buscar en las conversaciones antiguas. Según la ayuda de Anthropic:

- Se crea, se edita y se comparte en la **web** y en la **app de escritorio**.
- En **iOS y Android** se ve y se edita, pero la forma de compartir se cambia en la web o en el escritorio.
- **Claude Code**, el agente que trabaja sobre archivos desde la terminal, también publica artefactos; el capítulo 14 lo ubica en la caja de herramientas (fuente: [artefactos desde Claude Code](https://code.claude.com/docs/en/artifacts); sobre la herramienta en sí, [la visión general de Claude Code](https://code.claude.com/docs/en/overview)).

Hay más cosas alrededor, que se nombran en una línea y se explican en «Claude de punta a punta»: instalar un artefacto como app de escritorio, los widgets en el celular y los perfiles públicos. También existe una colección pública, **Explore** (en beta), que cualquiera puede recorrer.

*Diagrama: **El recorrido de un artefacto.** De izquierda a derecha: la conversación, donde pides y corriges; el panel junto a la conversación, donde lo ves funcionando; y la biblioteca de artefactos, donde queda guardado. Desde la biblioteca salen tres caminos: la web y el escritorio (crear, editar y compartir), iOS y Android (ver y editar; compartir se cambia en la web o el escritorio) y Claude Code (que también publica artefactos).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html#01-diagrama-4))

## Cuándo conviene un artefacto y cuándo basta una respuesta: la prueba de «¿lo voy a tocar, copiar o reutilizar?»

Un artefacto no siempre es mejor. Pedir un resumen de un correo como artefacto es como mandar a hacer un traje a medida para usarlo una vez. La prueba es de tres preguntas, y basta un «sí» para que valga la pena:

1. **¿Lo voy a tocar?** Mover un deslizador, filtrar por región, elegir una opción, marcar una casilla. Si el valor está en tus manos, es un artefacto.
2. **¿Lo voy a copiar a otro lugar?** Una tabla lista para llevar a una hoja de cálculo, un documento para enviar, un diagrama para una reunión.
3. **¿Lo voy a repetir o reutilizar?** Lo que se usa cada semana (el tablero de ventas) o lo usarán otras personas (la encuesta) se guarda en la biblioteca y se abre de nuevo.

Si respondes «no» tres veces, no construyas nada: una respuesta en el chat es más rápida, más barata y más fácil de corregir.

*Diagrama: **La prueba de las tres preguntas.** Un árbol de decisión que baja por tres preguntas: ¿lo voy a tocar?, ¿lo voy a copiar a otro lugar?, ¿lo voy a repetir o reutilizar? Cada «sí» sale a la derecha hacia «Pídelo como artefacto», con un ejemplo. Tres «no» seguidos terminan en «Basta una respuesta en el chat».* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html#01-diagrama-5))

Hay una pregunta más que se hace de forma implícita: **¿qué pasa si el resultado es incorrecto?** Un artefacto con cifras se ve convincente aunque tenga un error. Por eso el curso insiste en verificar, y en el capítulo 12 verás la lista de revisión antes de compartir. Un párrafo equivocado en un chat se nota y se corrige en el acto; una cifra equivocada en un tablero bonito puede circular durante semanas.

Los pedidos del laboratorio hablan a veces del **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, utilidad antes de intereses, impuestos, depreciación y amortización), la cifra de utilidad que usa la empresa del ejemplo. El primer laboratorio es la prueba aplicada: diez pedidos de Alimentos Ejemplo, de los cuales cinco ganan con un artefacto.

> **Laboratorio interactivo: ¿Artefacto o respuesta?**
>
> Lee cada pedido de Alimentos Ejemplo y decide si basta una respuesta en el chat o si conviene un artefacto. Después de elegir, el laboratorio muestra las tres preguntas de la prueba (¿lo voy a tocar?, ¿copiar?, ¿repetir?) con su sí o no, y el porqué. Puedes saltar entre los diez pedidos con los números y empezar de nuevo.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html#01-lab-1

### Práctica (en el navegador): Lee la ayuda de Anthropic y compárala con este curso

No necesitas registrarte para leer. Abre en el navegador la página pública de ayuda [Qué son los artefactos y cómo usarlos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) y, en otra pestaña, el laboratorio «¿Artefacto o respuesta?» que acabas de hacer.

1. En la página de ayuda, anota los tipos de contenido que dice que puede ser un artefacto y los lugares donde se crean, se editan y se comparten (web, escritorio, celular).
2. Anota también los nombres de las plantillas que menciona y en qué planes está cada una.
3. En el laboratorio, mira los diez pedidos de Alimentos Ejemplo y marca con cuáles tipos de contenido de tu lista se relaciona cada uno.
4. Escribe una frase con la fecha de hoy y el plan que tienes, y qué de esta lista podrías probar sin pagar.

**Qué observar:** qué tipos de artefacto menciona la ayuda hoy y cuáles aparecen en la galería de este curso. Observa también si la ayuda dice algo que este capítulo no dice, o al revés: el producto cambia rápido, y la fecha de la página manda sobre cualquier libro.

## Qué plan se necesita para cada cosa, según la documentación de Anthropic de diciembre de 2026

No todos los planes hacen todo. Esto es lo que dicen la [ayuda de artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) y la de [compartir artefactos](https://support.claude.com/en/articles/9547008-share-artifacts) a mediados de diciembre de 2026. Los planes son Free, Pro, Max, Ultra, Team y Enterprise; en la tabla, Pro, Max y Ultra van juntos porque en lo que importa aquí se comportan igual, y Team y Enterprise también.

| Qué quieres hacer | Free | Pro, Max y Ultra | Team y Enterprise |
|---|---|---|---|
| Crear y ver artefactos | Sí | Sí | Sí |
| Plantillas Docs, Slides y Design | Sí | Sí | Sí |
| Plantilla Data, Sheets y Whiteboards (las dos últimas, beta) | No | Sí | Sí |
| Plantilla Motion (beta) | No | No | Sí |
| **Almacenamiento persistente** (*persistent storage*): guardar datos entre visitas | No | Sí | Sí |
| **Conectores** (*connectors*): leer datos de otras aplicaciones | No | Sí | Sí |
| Compartir con «solo tú» o «cualquiera con el enlace» | Sí, para documentos, presentaciones y hojas (la cuenta debe tener al menos 30 días) | Sí | Sí, y el enlace abierto solo si el administrador permite compartir fuera |
| Invitar personas por correo | No | Sí (beta) | Sí: «solo personas invitadas» |
| «Cualquiera en la organización» | No | No | Sí |

Dos cosas más, que no caben en una tabla:

- Un **artefacto con IA** (*AI-powered artifact*) llama a Claude desde dentro de la herramienta, sin claves y sin costo para quien lo creó: el uso cuenta en el plan de **cada persona que lo usa**. En Team y Enterprise, el administrador puede apagarlos. El capítulo 5 los explica.
- Desde **Claude Code** también se publican artefactos: está disponible desde Pro en adelante, y no con Bedrock, Vertex ni Foundry (fuente: [artefactos desde Claude Code](https://code.claude.com/docs/en/artifacts)).

El almacenamiento persistente, los conectores y las reglas de compartir tienen su propio capítulo: datos y almacenamiento en el 4, límites y conectores en el 5, y compartir en el 3.

> **En la práctica.** Antes de pedir un permiso o de cambiar de plan, prueba con el que ya tienes. Casi todos los ejemplos de este curso que no guardan datos ni leen otras aplicaciones se pueden armar en cualquier plan. Cuando uno necesite almacenamiento o conectores, el capítulo lo dirá. Y si tu organización es de Team o Enterprise, pregúntale a quien la administre qué tiene encendido: la ayuda de Anthropic dice que el administrador puede apagar el compartir fuera de la organización o los artefactos completos.

## Los ocho ejemplos que recorre el curso, del tablero a la presentación

El curso construye ocho herramientas para Alimentos Ejemplo, con los mismos datos de principio a fin: cien millones de dólares de ventas al año, 200.000 clientes activos y un EBITDA de 20 millones. Todos son datos de ejemplo, sintéticos. Cada ejemplo muestra el *prompt* (el «pedido» que le escribes a Claude), el resultado y las **iteraciones** (*iterations*, las rondas de pedir un cambio y revisar), con los errores que aparecen en el camino.

| N.º | Ejemplo | Quién lo pide | Qué se aprende | Capítulo |
|---|---|---|---|---|
| 1 | Un tablero de ventas con ritmo y proyección | Tomás Quintero | Tarjetas de indicador (*KPI cards*, recuadros con una cifra clave), semáforo con texto y proyección que se verifica | [6](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) |
| 2 | Un árbol de valor navegable (un esquema que descompone una cifra, como el EBITDA, en las partes que la forman) | Tomás, con el modelo de Valeria Saavedra | Datos como estructura y propagar un cambio hasta el EBITDA | [7](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html) |
| 3 | Un simulador de precio y volumen | Valeria Saavedra, directora financiera | Entradas, fórmulas a la vista y escenarios | [8](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html) |
| 4 | Una calculadora de valor presente neto (*net present value*, VPN) y tasa interna de retorno (*internal rate of return*, TIR) | Valeria | Flujos editables y contraste con otra fuente | [8](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html) |
| 5 | Un diagrama del proceso de compras | Sebastián Prieto, gerente de compras | Laboratorios y diagramas con clic | [9](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html) |
| 6 | Una encuesta de las arvejas en conserva | Andrea Salas, de mercadeo | Controles, errores y privacidad | [10](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html) |
| 7 | Una presentación navegable | Andrea | Una idea por diapositiva y estilo de marca | [11](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html) |
| 8 | Un comparador de proveedores de avena | Sebastián | Pesos que se mueven y el punto en que cambia el ganador | [11](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html) |

Los cuatro personajes son de la empresa ficticia que comparten varios cursos de esta biblioteca. **Andrea Salas** es coordinadora de mercadeo y no tiene formación técnica: es la que aprende a pedir con frases cortas. **Tomás Quintero** es el dueño del tablero de ventas. **Valeria Saavedra** es la directora financiera (*Chief Financial Officer*, CFO) y dueña del modelo del árbol de valor. **Sebastián Prieto** es el gerente de compras. Si quieres los nombres exactos de las partes de una página (tarjeta, ventana modal, panel deslizante, aviso emergente, estado vacío…), están en el curso hermano [«Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/), que este curso usa como vocabulario. El [capítulo 1 de ese curso](https://aaramirez.github.io/anatomia-de-una-pagina-web/01-por-que-los-nombres.html) explica por qué una IA responde mejor a un nombre que a una descripción vaga.

El orden del curso va en tres pasos. Primero, los capítulos 1 a 3: qué es un artefacto, [cómo pedirlo](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html) y [cómo iterar, versionar y compartir](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html). Después, los datos y los límites (capítulos 4 y 5). Por último, la galería de ejemplos completos (6 a 11) y las buenas prácticas, el paso al producto y la combinación con otras herramientas (12 a 14).

La idea clave: **Un artefacto es lo que construye Claude para que lo uses, no solo lo leas: si lo vas a tocar, copiar o repetir, pídelo como artefacto.**

### Pruébate

- **Tomás pide «explícame cómo vamos con la meta» y recibe un párrafo. ¿Por qué eso no es un artefacto?**
  Respuesta: Porque es una respuesta en texto: se lee en la conversación y se queda en el historial. Un artefacto aparece en un panel aparte, se toca y se guarda en la biblioteca. Para que el pedido de Tomás sea un artefacto, tiene que pedir una herramienta («constrúyeme una página donde yo cambie las ventas acumuladas»).
- **¿Cuáles son las tres preguntas de la prueba para elegir entre artefacto y respuesta?**
  Respuesta: ¿Lo voy a tocar (mover, filtrar, elegir)?, ¿lo voy a copiar a otro lugar? y ¿lo voy a repetir o reutilizar? Basta un sí para que valga la pena un artefacto; con tres no, basta una respuesta.
- **¿Qué diferencia hay entre una página HTML y un componente de React para quien pide?**
  Respuesta: Casi ninguna al verlas: las dos son páginas que se abren en el navegador. Por dentro, React arma la página con piezas reutilizables y sirve para herramientas con más partes que se actualizan juntas, como un simulador.
- **¿Dónde queda guardado un artefacto y desde qué lugares se puede compartir?**
  Respuesta: En la biblioteca de artefactos (`claude.ai/artifacts`). Se crea, edita y comparte en la web y en el escritorio; en iOS y Android se ve y se edita, pero la forma de compartir se cambia en la web o el escritorio.
- **¿Qué plan permite el almacenamiento persistente y qué plan no?**
  Respuesta: Pro, Max, Ultra, Team y Enterprise lo tienen; Free no. Es lo que permite que un artefacto guarde datos entre una visita y otra.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **aislamiento** (*sandbox*) de un navegador y por qué un artefacto no puede tocar los archivos de tu computador?
   Pista: busca «browser sandbox explicación para no técnicos».
2. ¿Qué formatos de imagen usa la web (JPG, PNG, WebP, SVG) y cuándo conviene cada uno?
   Pista: busca «formatos de imagen para la web cuándo usar cada uno».
3. ¿Quién creó **React**, cuándo y qué problema quería resolver?
   Pista: busca «historia de React Facebook 2013» en la documentación oficial.
4. ¿Por qué un modelo de lenguaje puede dar una respuesta distinta cada vez que recibe el mismo pedido?
   Pista: busca «respuestas no deterministas de un modelo de lenguaje» y mira el curso «IA generativa» de esta biblioteca.

### Para saber más

- [Ayuda de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · referencia
- [Ayuda de Anthropic: compartir artefactos (inglés)](https://support.claude.com/en/articles/9547008-share-artifacts) · referencia
- [Documentación de Claude Code: artefactos (inglés)](https://code.claude.com/docs/en/artifacts) · referencia
- [«Anatomía de una página web»: los nombres para pedirle cambios a la IA](https://aaramirez.github.io/anatomia-de-una-pagina-web/) · curso hermano
- [«Claude de punta a punta»: todas las funciones del producto](https://aaramirez.github.io/funcionalidades-de-claude/) · curso hermano
