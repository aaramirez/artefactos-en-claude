---
titulo: "Lo que un artefacto puede y no puede hacer: red, almacenamiento, bibliotecas y límites"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Lo que un artefacto puede y no puede hacer: red, almacenamiento, bibliotecas y límites

*Valeria Saavedra, la directora financiera de Alimentos Ejemplo, le hace tres pedidos a Tomás Quintero: que el tablero lea el sistema de facturación en tiempo real, que mande un correo cada lunes y que solo lo abran los gerentes. Los tres suenan razonables y los tres chocan con la naturaleza de un artefacto. Este capítulo explica dónde corre un artefacto, qué recursos tiene, a cuáles no llega, cómo se parte uno grande y cómo cambian estas reglas con el tiempo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html.

**Valeria Saavedra**, directora financiera de **Alimentos Ejemplo**, vio el tablero de ventas de Tomás y le gustó tanto que le hizo tres pedidos de un tirón: «Quiero que lea el sistema de facturación en vivo, que me mande un correo cada lunes con el resumen y que solo lo abran los gerentes». **Tomás Quintero** dudó. Los tres suenan razonables, y de los tres, uno se puede, uno se puede con ayuda y uno no se puede como **artefacto** (*artifact*: la página interactiva que Claude construye y que se abre junto a la conversación). Para saber cuál es cuál hay que entender un solo concepto: **dónde vive un artefacto y qué lo rodea**. En el [capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) aprendiste a darle datos; aquí aprendes qué puede hacer con ellos y adónde no llega.

## El patio con reja: el artefacto corre aislado dentro de la página, no en tu computador ni en los servidores de la empresa

Imagina un patio de juegos con reja. Adentro hay columpios, arena y juguetes, y los niños hacen lo que quieran con ellos. Pero no pueden salir a la calle, entrar a la casa de al lado ni abrir el garaje del vecino. Los adultos, que sí pueden salir, les pasan lo que necesitan por una ventanilla. El patio no es una cárcel: es una forma de que nadie se haga daño ni dañe a otros.

> **Imagínalo así.** Un artefacto es un patio con reja. Adentro puede jugar con todo lo que se le entregó: calcular, dibujar, reaccionar a los botones y, si el plan lo permite, anotar en una libreta. Afuera quedan tu computador, los servidores de la empresa y el resto de Internet. Lo que necesite de afuera tiene que pasar por una ventanilla autorizada.

Técnicamente, el artefacto corre **aislado** (*sandboxed*) dentro de la página del navegador. No es un programa instalado en tu computador ni un servicio en los servidores de tu empresa: es una página que se ejecuta en un recinto cerrado, con las reglas que fija Claude. Eso explica casi todo lo que sigue.

*Diagrama: **El patio con reja.** En el centro, un recuadro grande con borde grueso: el artefacto, con tres cosas adentro (cálculos y pantalla, datos pegados o subidos, y la libreta de almacenamiento persistente). Afuera, a la izquierda, tu computador con sus carpetas; arriba, los servidores de la empresa (facturación, correo); a la derecha, Internet. Las flechas hacia afuera llevan una cruz. Una ventanilla pequeña en la reja deja pasar las bibliotecas de unos pocos sitios autorizados y otra, a Claude y a los **conectores** (*connectors*: puentes entre Claude y otras herramientas donde viven los datos) de quien abre el artefacto.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-diagrama-1))

Para Valeria, esto quiere decir que el tablero **no puede** conectarse por su cuenta al sistema de facturación. No es que Tomás no sepa pedirlo: es que la reja no tiene una puerta para eso. Hay un camino, el conector, que se explica más abajo (con el flujo paso a paso).

## Qué puede: calcular, dibujar, reaccionar a los controles, guardar datos, usar bibliotecas de unos pocos sitios autorizados y llamar a Claude y a los conectores de quien lo usa

Dentro del patio caben muchas cosas, y las que más le sirven a un equipo de negocio están todas:

| Puede | Ejemplo con Alimentos Ejemplo |
|---|---|
| **Calcular** con lo que tiene | El ritmo de ejecución (*run rate*), el VPN (valor presente neto, *NPV*: cuánto valen hoy los flujos futuros de una inversión) y la TIR (tasa interna de retorno, *IRR*: la tasa de descuento con la que ese valor sería cero) de una línea de envasado |
| **Dibujar** y reaccionar a los controles | Un gráfico que cambia al mover un deslizador (*slider*) |
| **Guardar datos** (con almacenamiento persistente, planes Pro en adelante) | La encuesta de Andrea con las respuestas de cada persona |
| **Usar bibliotecas** de unos pocos sitios autorizados | Un gráfico hecho con una biblioteca de gráficos |
| **Llamar a Claude** desde adentro (artefacto con inteligencia artificial, IA, *AI*) | Resumir las respuestas abiertas de una encuesta |
| **Leer datos por los conectores** de quien lo abre (planes Pro en adelante) | Ventas de una hoja de cálculo que cada persona tiene conectada |

Todo lo de la tabla sale de la [ayuda oficial de Anthropic sobre artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) y de su [documentación de artefactos](https://code.claude.com/docs/en/artifacts), leídas el 16 de diciembre de 2026. **El producto cambia rápido**: lo que sigue es la foto de esa fecha, no una promesa.

## Qué no puede: tocar los archivos del computador, llamar libremente a otros servicios, tener un servidor propio ni identificar por sí mismo a quien lo abre

Del otro lado de la reja quedan cuatro cosas que la gente suele dar por hechas:

- **Los archivos de tu computador.** El artefacto no recorre tus carpetas: ve lo que tú le das (pegado en el pedido o subido como archivo, capítulo 4). Si quieres que use un archivo nuevo, se lo das de nuevo.
- **Llamar libremente a otros servicios.** No puede consultar una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: la ventanilla por la que un programa le pide datos a otro), propia o ajena, cuando quiera. Esas llamadas se bloquean (más abajo).
- **Un servidor propio.** Un artefacto es una **página estática**: no tiene un programa que corra del lado del servidor (así lo describe la [documentación de artefactos](https://code.claude.com/docs/en/artifacts)). Y de no tener servidor se siguen dos consecuencias: no hay quien ejecute **tareas programadas** ni existen varias direcciones internas (como `/ventas` y `/compras`). Por eso **no manda un correo cada lunes**: ese envío necesita un programa que corra solo, y una página estática únicamente hace algo mientras alguien la tiene abierta.
- **Saber quién lo abre.** La documentación de Anthropic lo dice así: el artefacto no autentica por sí mismo a quien lo abre. Un «inicio de sesión» dentro del artefacto sería un dibujo. El control de **quién** lo abre se hace al compartirlo, con las opciones del [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) (invitar a personas concretas o limitar a la organización, según el plan).

Con eso, los tres pedidos de Valeria quedan resueltos: la lectura en vivo del sistema de facturación **depende de un conector** (si existe, si el plan lo incluye y si cada persona lo tiene), el correo semanal **no es un artefacto**, porque es una página estática sin servidor (necesita una herramienta que corra sola, como una automatización de la empresa) y «solo los gerentes» **se resuelve al compartir**, invitando a las personas, no dentro del tablero.

> **Laboratorio interactivo: ¿Se puede?**
>
> Veinte ideas de herramientas internas de Alimentos Ejemplo. Clasifica cada una en «Se puede», «Se puede con ayuda» (necesita un plan, un permiso, un conector o una persona que cargue datos) o «No como artefacto». El laboratorio corrige y explica cada respuesta con las reglas de este capítulo.
>
> «Con ayuda» significa que necesita un plan que lo incluya, un permiso del administrador, un conector o una persona que cargue los datos. Las reglas son las de la documentación de Anthropic leída el 16 de diciembre de 2026 y pueden cambiar.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-lab-1

## Red y APIs: la reja, los sitios autorizados y el camino por los conectores

Tu sistema de facturación probablemente tiene una API. Un artefacto **no puede llamarla** por su cuenta: las llamadas a una API propia, las imágenes alojadas en un servidor propio y las conexiones en tiempo real (*WebSockets*: canales que quedan abiertos para que el servidor envíe datos al instante) se bloquean.

Lo que sí carga el artefacto son **bibliotecas** (*libraries*): piezas de código ya hechas, como React (la biblioteca de interfaces más usada) o los paquetes de gráficos. Según la documentación de Anthropic, solo las trae de un puñado de sitios autorizados, más las fuentes de letra de Google. En la tabla aparecen cuatro nombres: **JavaScript** es el lenguaje con el que se programa todo lo que se mueve en una página; **jQuery** (*jQuery*) es una biblioteca clásica que simplifica ese movimiento; **Tailwind** (*Tailwind CSS*) es una biblioteca de estilos, es decir, de colores, tamaños y espacios; y **Plotly** es una biblioteca para dibujar gráficos.

| Sitio autorizado | Para qué se usa típicamente |
|---|---|
| cdnjs.cloudflare.com | Bibliotecas de JavaScript |
| cdn.jsdelivr.net | Bibliotecas de JavaScript |
| unpkg.com | Bibliotecas de JavaScript |
| cdn.tailwindcss.com | Estilos |
| code.jquery.com | La biblioteca jQuery |
| cdn.plot.ly | Gráficos de Plotly |
| fonts.googleapis.com y fonts.gstatic.com | Tipos de letra de Google Fonts |

Hay una consecuencia práctica que conviene conocer: la propia documentación de red de Anthropic avisa que, si una red bloquea esos sitios, **las partes del artefacto que dependen de una biblioteca no funcionan** (y, a diferencia de una fuente, no tienen reemplazo). Si el tablero de Tomás se ve sin gráficos en la red de la oficina y bien en la de su casa, ese es el primer sospechoso, y quien puede resolverlo es el área de redes. Las fuentes: [documentación de artefactos](https://code.claude.com/docs/en/artifacts) y [configuración de red](https://code.claude.com/docs/en/network-config.md).

*Diagrama: **¿Qué pasa cuando un artefacto pide algo de afuera?** Un árbol de decisión de arriba abajo. Primera pregunta: «¿Es una biblioteca de uno de los sitios autorizados?», con sí hacia «Se carga» y no hacia la segunda pregunta. Segunda: «¿Es una llamada a una API propia, una imagen de un servidor propio o una conexión en tiempo real?», con sí hacia «Se bloquea». Tercera: «¿Son datos de otra herramienta?», con sí hacia «Camino por un conector: depende del plan y de que cada persona lo tenga» y no hacia «Dáselos pegados o subidos».* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-diagrama-2))

El **camino por los conectores** es la ventanilla autorizada para datos de afuera. Según la ayuda, un artefacto puede leer datos por los conectores de **quien lo abre**, la llamada la hace claude.ai y cada persona usa sus propios conectores. En la práctica: dos gerentes abren el mismo tablero y cada uno ve lo que su cuenta tiene permiso de ver. Es una buena noticia para los permisos y una mala para quien espera «el mismo dato para todos» sin pedirle nada a nadie.

*Diagrama: **El camino por un conector, paso a paso.** Cuatro participantes de izquierda a derecha, cada uno con su línea de vida: el artefacto abierto por una persona, claude.ai, el conector de esa persona y la fuente de datos (por ejemplo, el sistema de facturación). Seis flechas numeradas: ① el artefacto pide las ventas del mes, ② claude.ai llama al conector de quien lo abrió, ③ el conector consulta la fuente, ④ la fuente responde solo lo que esa persona puede ver, ⑤ el conector entrega los datos y ⑥ claude.ai los devuelve al artefacto, que los muestra. Abajo, una nota: dos gerentes que abren el mismo tablero ven lo que su cuenta permite.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-diagrama-6))

### Práctica (en el navegador): Mira qué pide una página a la red y qué pasa sin conexión

Vas a abrir las herramientas del navegador sobre un laboratorio de este curso y a ver qué datos sale a buscar la página. No cambias nada, no escribes en ningún formulario y no necesitas registrarte.

1. Abre el laboratorio «¿Se puede?» de esta página. Abre las herramientas del navegador: F12 en Windows y Linux, Cmd + Opción + I en macOS. Entra en la pestaña «Red» (*Network*), según la [guía de Chrome](https://developer.chrome.com/docs/devtools/network).
2. Recarga la página con la pestaña abierta. Mira la lista: cada línea es algo que la página pidió. Ordena por «Dominio» (o mira la columna del nombre) y anota cuántos sitios distintos aparecen.
3. Ahora, en la misma pestaña, cambia «Sin limitación» (*No throttling*) por «Sin conexión» (*Offline*). Sin recargar, usa el laboratorio: clasifica una idea y pulsa los botones.
4. Cambia de nuevo a «Sin limitación».

**Qué observar:** el laboratorio sigue funcionando sin conexión porque calcula todo en tu navegador con lo que ya cargó, igual que un artefacto con sus datos adentro. Lo que habría fallado es todo lo que dependiera de pedir algo a otro sitio: por eso un artefacto bien hecho avisa con un mensaje claro cuando no puede cargar un dato, en lugar de quedarse en blanco. Si recargas con «Sin conexión» activado, es la página misma la que no llega: eso no es lo que le pasaría a un artefacto ya abierto.

## Almacenamiento: lo que se guarda, dónde y por cuánto tiempo, y lo que se pierde al cerrar

Hay cuatro lugares donde puede quedar un dato, y se distinguen por cuánto sobrevive:

1. **En la pantalla** (sin guardar): lo que alguien escribió en un campo vive mientras la página está abierta. Al recargar o cerrar, desaparece.
2. **Almacenamiento personal**: se conserva entre visitas y cada persona ve lo suyo.
3. **Almacenamiento compartido**: se conserva y todos ven lo mismo.
4. **Tu archivo**: la hoja de cálculo, el archivo CSV (capítulo 4) o el documento donde guardas lo que no puedes perder. Es el único que **no** depende del artefacto.

*Diagrama: **Cuánto sobrevive cada lugar.** Cuatro filas, de más efímero a más duradero: en la pantalla (se pierde al recargar), almacenamiento personal (se conserva, cada quien ve lo suyo), almacenamiento compartido (se conserva, todos ven lo mismo) y tu propio archivo (independiente del artefacto). Cada fila indica quién lo ve, qué plan lo permite y qué riesgo tiene. Una barra al final de cada fila muestra el tiempo de vida de menor a mayor.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-diagrama-3))

El almacenamiento persistente está en los planes Pro, Max, Ultra, Team y Enterprise, con un límite por defecto de 100 MB y 25.000 registros por artefacto, lo que llegue primero (capítulo 4). Dos advertencias de este capítulo: la primera es que el almacenamiento guarda lo que el artefacto escribe, **no lee solo de ningún sistema**; la segunda, que en los artefactos clásicos publicados desde el chat, dejar de publicar borra los datos guardados, según la ayuda de Anthropic. Por eso conviene tratarlo como una libreta práctica y no como un archivo.

## Tamaño y complejidad: un artefacto de 3.000 líneas se rompe más que uno de 300; dividir en piezas

Esta regla **no es un límite oficial** del producto: es una experiencia repetida. Cuanto más grande es lo que se le pide a Claude en un solo pedido, más piezas hay que cuadrar entre sí y más fácil es que una corrección rompa otra cosa. Tres síntomas de un artefacto demasiado grande: un arreglo pequeño daña algo lejano, cada versión tarda más en llegar y, cuando algo falla, ya no sabes en qué parte buscar. Si algo se rompe, Claude ofrece un botón «Try fixing with Claude» para arreglarlo, que ayuda con errores simples, pero no sustituye partir el trabajo.

*Diagrama: **Un artefacto enorme frente a piezas pequeñas.** A la izquierda, un solo bloque grande con todo adentro (tablero, simulador, encuesta y presentación): cuando algo falla, la flecha apunta a todo el bloque. A la derecha, cuatro piezas separadas, cada una con su pedido, su prueba y su versión: cuando algo falla, la flecha apunta solo a una pieza, y las demás quedan intactas. Debajo, una regla: si tienes que desplazarte mucho en el pedido, ya son dos artefactos.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-diagrama-4))

La estrategia es la misma que usarías con una obra: **primero el esqueleto, después cada habitación**. Una conversación sana pide primero la estructura (el encabezado, el menú y las pantallas vacías) y después llena una pantalla por pedido, probando cada una antes de pasar a la siguiente. Si dos herramientas distintas no comparten datos (un tablero y una encuesta), son dos artefactos, no uno con dos pestañas.

### Prompt para la IA: Partir un artefacto grande en piezas

```
Quiero construir, para Alimentos Ejemplo, un tablero de ventas, un simulador de precio y una encuesta, pero no los hagas en un solo artefacto. Primero propón cómo dividirlos en artefactos separados y qué datos comparte cada uno. Después, construye solo el tablero de ventas con el CSV que subí (datos sintéticos de ejemplo). Cuando lo apruebe, pasamos al siguiente.
```

> **Laboratorio interactivo: El tamaño sí importa**
>
> Agrega pantallas a un artefacto, de una a diez, y compara tres maneras de pedirlas: todo en un pedido, una pantalla por pedido y esqueleto primero. Es un modelo ilustrativo, no una medición: sus supuestos están a la vista. Mira cuántas líneas tienes que revisar de una vez y cómo crece la probabilidad de que algo falle sin que te des cuenta.
>
> Es un modelo ilustrativo, no una medición: supone 300 líneas por pantalla, 150 líneas de esqueleto y que cada 100 líneas tienen la misma probabilidad de un defecto, sin importar quién las escribe. Los números reales dependen del pedido y de la versión de Claude; lo que el modelo enseña es la forma de la curva.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-lab-2

## Artefactos con IA adentro: Claude como parte de la herramienta, sin claves y con el uso a cargo del plan de cada persona

Hay una excepción importante a «no llama a servicios de afuera»: un artefacto puede llamar a **Claude** como parte de su funcionamiento. Se llama **artefacto con IA** (*AI-powered artifact*). Un tablero que resume en una frase lo que cambió esta semana, una encuesta que agrupa las respuestas abiertas o un asistente de preguntas sobre las políticas de la empresa son ejemplos.

Tres reglas, todas de la ayuda de Anthropic:

- **Sin claves de API** (*API keys*): quien lo crea no tiene que conseguir ni esconder ninguna llave.
- **Sin costo para quien lo creó**: el uso cuenta en el plan de **cada persona que lo usa**. Si Valeria lo abre y le pide un resumen, cuenta en su plan, no en el de Tomás.
- **El administrador puede apagarlos** en los planes Team y Enterprise.

*Diagrama: **Quién paga cuando el artefacto llama a Claude.** Un artefacto en el centro, abierto por tres personas (Tomás, Valeria y Andrea). De cada persona sale una flecha hacia su propio plan, con una etiqueta «el uso cuenta aquí». El creador, Tomás, no paga las consultas de las otras dos. Arriba a la derecha, una nota: no hay claves de API que cuidar. Abajo, una nota: en Team y Enterprise, el administrador puede apagar esta función.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html#05-diagrama-5))

Dos consecuencias. La primera: **un artefacto con IA no es gratis para quien lo abre**, y si un equipo grande lo usa mucho, el consumo se nota en cada plan. La segunda: lo que Claude escribe dentro del artefacto puede equivocarse, así que un artefacto con IA que muestre cifras **no sustituye** el cálculo: las cuentas se hacen con fórmulas, y el texto lo redacta Claude.

## Cómo cambian las capacidades: leer las notas de versión y reprobar los supuestos de hace seis meses

Este capítulo tiene fecha: **16 de diciembre de 2026**. El producto cambia rápido, y dentro de seis meses habrá cosas que este capítulo diga mal. Por eso la costumbre útil es **revisar los supuestos**, no memorizar las reglas:

- Antes de descartar una idea porque «los artefactos no pueden», busca la **ayuda oficial** y las novedades que Anthropic publica en el [registro de cambios de Claude](https://claude.com/changelog).
- Antes de prometer algo a tu jefa, **pruébalo** con un artefacto pequeño. Si funciona hoy, anota la fecha de la prueba.
- Cuando algo que funcionaba deja de funcionar, la causa más probable es un cambio del producto o de la red: mira si hay una nota reciente.
- Si tu empresa usa Team o Enterprise, parte de lo que se puede o no se puede depende de **decisiones del administrador** (compartir fuera de la organización, artefactos con IA, conectores). Pregúntale antes de rendirte.

> **En la práctica.** Un ejemplo ilustrativo, no un caso medido: un equipo descarta una idea porque «los artefactos no pueden leer datos de otros sistemas». Meses después, el producto suma una capacidad nueva (por ejemplo, la lectura por conectores) y la misma idea se vuelve posible. Nadie estaba equivocado: lo que cambió fue el producto. Por eso las decisiones de «se puede o no se puede» se anotan con su fecha y se revisan cada seis meses.

### Pruébate

- **Valeria quiere que el tablero mande un correo cada lunes. ¿Por qué no se puede como artefacto?**
  Respuesta: Porque un artefacto es una página estática y no tiene servidor propio; sin servidor no hay quien ejecute una tarea programada, así que solo hace algo mientras una persona lo tiene abierto. El correo semanal necesita una herramienta que corra sola.
- **¿Por qué «solo los gerentes» no se resuelve dentro del tablero?**
  Respuesta: Porque el artefacto no autentica por sí mismo a quien lo abre. El control de quién entra se hace al compartirlo, invitando a personas concretas o limitando a la organización, según el plan.
- **El tablero de Tomás se ve sin gráficos en la red de la oficina y bien en su casa. ¿Cuál es el primer sospechoso?**
  Respuesta: Que la red de la oficina bloquee los sitios autorizados de donde el artefacto carga su biblioteca de gráficos; sin ella, esa parte no funciona.
- **¿Quién paga las consultas a Claude de un artefacto con IA que Tomás comparte con Valeria?**
  Respuesta: Cada persona que lo usa, con su propio plan. No hay claves de API que cuidar ni costo para quien lo creó.
- **¿Por qué se parte un artefacto grande en piezas?**
  Respuesta: Porque cuanto más grande es, más fácil es que una corrección rompa otra cosa y más difícil encontrar dónde falló. Partir permite probar y arreglar una pieza sin tocar las demás.

La idea clave: **Un artefacto es una herramienta aislada y portátil: calcula, dibuja y responde; lo que toca sistemas de la empresa necesita otra solución.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **política del mismo origen** (*same-origin policy*) y por qué impide que una página lea lo que muestra otra?
   Pista: busca «política del mismo origen navegador explicación».
2. ¿Qué es una **red de distribución de contenido** (*CDN*) y por qué las bibliotecas de JavaScript se cargan desde una?
   Pista: busca «qué es una CDN para bibliotecas JavaScript».
3. ¿Qué es un **WebSocket** y en qué se diferencia de pedir una página por HTTP?
   Pista: busca «WebSocket vs HTTP explicación».
4. ¿Qué es la **autenticación** y en qué se diferencia de la **autorización**?
   Pista: busca «autenticación vs autorización».
5. ¿Qué es **cron** y cómo se escribe en él «todos los lunes a las 8 de la mañana»?
   Pista: busca «cron expresión explicada para no programadores».

### Para saber más

- [Qué son los artefactos y cómo usarlos: ayuda oficial de Anthropic (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación del producto
- [Artefactos desde Claude Code: qué puede cargar y qué no (inglés)](https://code.claude.com/docs/en/artifacts) · documentación del producto
- [Configuración de red de Claude Code: sitios para fuentes y bibliotecas (inglés)](https://code.claude.com/docs/en/network-config.md) · documentación del producto
- [Registro de cambios de Claude (inglés)](https://claude.com/changelog) · novedades
- [Chrome DevTools: la pestaña Red (inglés)](https://developer.chrome.com/docs/devtools/network) · herramienta
