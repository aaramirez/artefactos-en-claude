---
titulo: "Iterar, versionar, compartir y publicar un artefacto"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Iterar, versionar, compartir y publicar un artefacto

*El primer tablero de Tomás Quintero sale funcionando, pero feo. Mejorarlo no es pedir «hazlo mejor»: es una vuelta de pedir un cambio pequeño, mirar, probar y decidir. Este capítulo explica cómo se itera con cambios precisos, cómo funcionan las versiones y el deshacer, qué hacer cuando el artefacto se rompe, por qué el prompt es la fuente real, quién puede ver, comentar o editar lo que compartes, qué decide la organización y cómo llevar un registro de cambios. Harás dos laboratorios: cinco iteraciones y una máquina del tiempo de versiones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html.

**Tomás Quintero**, analista de inteligencia de negocios (*Business Intelligence*, BI) de **Alimentos Ejemplo**, ya tiene su primer tablero de ventas, hecho con Claude, el asistente de inteligencia artificial (*artificial intelligence*, IA) de Anthropic. Ese tablero es un **artefacto** (*artifact*). Funciona, pero se ve mal: los números aparecen sin formato («5500000»), las tarjetas no tienen rótulo, no hay un semáforo y todo está apretado en una sola columna. Su primera idea es escribir «mejora el diseño». Su segunda idea, la buena, es ir de a un cambio. Después de cinco cambios el tablero quedará bien, **Valeria Saavedra**, la directora financiera, querrá verlo y habrá que decidir con quién se comparte, con qué permisos y qué pasa si algo se rompe. En el [capítulo 2](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html) aprendiste a escribir el primer pedido; aquí aprendes a mejorarlo, a cuidarlo y a mostrarlo.

Una advertencia: lo que se dice del producto (nombres de botones, reglas de compartir) sale de la ayuda de Anthropic enlazada, leída el 16 de diciembre de 2026, y el producto cambia rápido. Si algo difiere, manda la ayuda vigente. Lo que no lleva enlace es hábito de trabajo que propone este curso.

## El escultor y el cincel: un cambio por vez, probar y seguir

Un escultor no golpea el bloque de piedra con cinco cinceles a la vez. Da un golpe, se aparta, mira, decide si sigue o si corrige, y da el siguiente. Si algo sale mal, sabe exactamente cuál golpe fue. Un artefacto se mejora igual, y a cada vuelta se le llama **iteración** (*iteration*): pedir un cambio, mirar qué cambió, probarlo y decidir si se acepta o se deshace.

> **Imagínalo así.** El escultor. Cada cambio es un golpe de cincel. Un golpe, mirar, decidir. Cinco golpes de cinco cinceles al mismo tiempo dejan una piedra rota y nadie sabe cuál golpe fue el culpable.

La regla práctica es **un cambio por pedido**, con tres variantes razonables: dos o tres cambios pequeños, independientes y fáciles de comprobar pueden ir juntos; un cambio que toca muchas piezas va solo; y un cambio que no puedas comprobar a simple vista se parte en otros que sí.

*Diagrama: **El ciclo de una iteración.** Cuatro tarjetas en círculo: pedir un cambio pequeño y preciso, mirar qué cambió, probar (mover los controles, mirar las cifras) y decidir (aceptar, o deshacer y reformular). Una flecha cierra el círculo para el siguiente cambio. Debajo, cinco cambios aplicados todos juntos (si falla uno no se sabe cuál) frente a cinco cambios de a uno (si falla el tercero, se deshace solo ese).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-diagrama-1))

Cada pedido que le escribes a Claude es un *prompt* (en este curso, también «pedido»). El ritmo de cada vuelta es corto: unos segundos para pedir, unos segundos para mirar, un minuto para probar. Por eso conviene no acumular cambios: cada uno que sigues sin probar es un cambio que más tarde no sabrás de dónde salió.

## Cambios pequeños y precisos: «el botón de la tarjeta 3», no «mejora el diseño»

Un cambio pequeño no es solo corto: es **preciso**. Dice qué parte, cuánto y qué no se toca. «Mejora el diseño» deja a Claude decidir todo; «agranda el valor de la tarjeta Avance de 20 a 28 px (píxeles, la unidad con que se mide el tamaño en pantalla) y deja los rótulos igual» no deja nada. Los nombres de las partes son los de «Anatomía de una página web» (tarjeta, selector, pestañas, acordeón, ventana modal…), que ya vimos en el capítulo anterior.

| Cambio vago | Cambio preciso |
|---|---|
| «Mejora el diseño» | «Agranda el valor de cada tarjeta de indicador de 20 a 28 px y deja los rótulos igual» |
| «Que se vea el estado» | «Agrega a la tarjeta Avance un semáforo con texto: «Atrasado» en ámbar. No toques las otras tarjetas» |
| «Ordénalo» | «Ordena las tarjetas en una cuadrícula de dos columnas, con una separación de 12 px» |
| «Ponle los colores de la marca» | «Cambia el fondo del encabezado al verde de la marca (#2E6B3A), con letras crema» |

Para cambios de **texto** en un documento o una presentación, la ayuda de Anthropic dice que, en las plantillas (Docs, Slides y las demás), se puede editar directamente, o marcar un texto y elegir «Edit with Claude» para pedir el cambio justo sobre esa frase (fuente: [qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)). Es la forma más precisa de señalar «esta parte»: no hace falta describir dónde está.

El laboratorio aplica los cinco cambios al tablero feo de Tomás. Primero de a uno, mirando el resultado de cada uno. Después, todos juntos en un solo pedido.

> **Laboratorio interactivo: Cinco iteraciones**
>
> Parte de un tablero feo y aplica cinco cambios pequeños, de a uno: formato de los valores, rótulos, semáforo con texto, cuadrícula y color del encabezado. Después del último, pasa a «Los cinco juntos» y mira qué sale con un solo pedido: un cambio se mezcla con otra pieza, otro se omite y otro se extiende, y no hay aviso. La lectura te dice, en cada paso, qué cambió y qué fragmento del prompt lo causó.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-lab-1

El patrón que muestra el laboratorio es el más común en la práctica: un pedido largo **no falla del todo, falla a medias y sin avisar**. Es lo que hace tan útil la regla del escultor.

## Las versiones: deshacer un cambio, volver atrás y pedir un artefacto nuevo cuando se quiere otra dirección

Una **versión** (*version*) es una copia del artefacto en un momento dado. Lo que la ayuda de Anthropic respalda hoy es poco, y conviene decirlo tal cual: la función «Ask Claude» dentro del artefacto (en beta) guarda una versión nueva por cada cambio, y esa versión se revierte con «Undo»; si quieres otra dirección, se pide un artefacto nuevo; en los artefactos clásicos del chat se puede ver, copiar o descargar el código; y desde Claude Code (el agente que trabaja sobre archivos desde la terminal), cada publicación nueva va a la misma dirección del artefacto (fuente: [qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) y [artefactos desde Claude Code](https://code.claude.com/docs/en/artifacts)). La interfaz cambia: dónde está cada botón y cómo se llama se mira en la [ayuda vigente](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them). El resto de esta sección es **hábito de trabajo** propuesto por el curso: **guarda tú las versiones que te importan y el prompt que las produjo**, y no cuentes con que el producto lo haga por ti.

Hay tres movimientos distintos:

- **Deshacer** (*undo*): volver a la versión anterior, la última que estaba bien. En «Ask Claude» (beta) es el botón «Undo»; en otros casos, es lo que haces tú con la copia que guardaste.
- **Volver atrás**: ir a una versión más antigua, cuando varias de las últimas fueron un mal camino. Es posible si guardaste esa versión tú (hábito de trabajo del curso).
- **Pedir un artefacto nuevo**: según la ayuda, cuando quieres **otra dirección**, no un cambio, se pide un artefacto nuevo. Por ejemplo, de un tablero a una presentación.

El ejemplo de esta sección es el simulador de precio de Valeria: calcula el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, utilidad antes de intereses, impuestos, depreciación y amortización) cuando cambia el precio, usando la **elasticidad** (*elasticity*, cuánto cambia lo que se vende cuando cambia el precio), y se maneja con un **deslizador** (*slider*, una barra con un tirador que se arrastra) y un selector de escenario.

*Diagrama: **La línea de versiones de un simulador.** Seis versiones en fila: v1 con el EBITDA fijo a +5 %, v2 con un deslizador de precio, v3 con un selector de escenario, v4 con la pestaña «Cómo se calcula», v5 con un error (olvida los costos fijos) y v6 con el error corregido. Una flecha curva de v5 a v4 es «Deshacer» (en «Ask Claude», «Undo»). Desde v3 sale una rama punteada hacia «Artefacto nuevo», para cuando se quiere otra dirección. Es un esquema del proceso, no la interfaz del producto.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-diagrama-2))

El laboratorio siguiente es un esquema del proceso (no la interfaz real de Claude): una máquina del tiempo del simulador de precio de Valeria. Mueve el control de versiones y mira qué se agregó en cada una. La versión 5 tiene un error a propósito: una cifra que se ve plausible y está mal.

> **Laboratorio interactivo: Máquina del tiempo**
>
> Mueve el control de versiones, de la 1 a la 6, y mira qué pedido produjo cada una y qué cambió. Activa «Resaltar lo que cambió» para ver, con borde punteado, la pieza nueva. En la versión 5 el EBITDA sale mal (olvida los costos fijos de US$29 M): compáralo con el control del capítulo (US$20,95 M con el precio en US$52,50 y el escenario base) y usa «Deshacer» para volver a la versión 4.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-lab-2

Fíjate en cuál es la pregunta que resuelve el deshacer: no «¿cómo arreglo esto?», sino «¿cuál fue la última versión buena?». Volver a ella es mucho más barato si la guardaste; arreglar sobre un error que no entiendes puede costar horas.

## Cuando el artefacto se rompe: el botón para que Claude lo arregle, pegar el mensaje de error y cuándo es mejor volver a empezar

Los artefactos se rompen. A veces aparece una pantalla en blanco, un mensaje de error o un número que no cuadra. Según la ayuda de Anthropic, cuando falla aparece un botón «Try fixing with Claude» (intentar arreglarlo con Claude). Ese es el primer recurso, y a menudo basta.

Si no basta, hay tres pasos más:

1. **Pega el mensaje de error** que ves, tal cual, y cuenta qué esperabas ver y qué ves. «No funciona» no dice nada; el texto exacto del error sí.
2. **Vuelve a la versión anterior** (con «Undo» si usas «Ask Claude», o con la copia que guardaste) y pide un cambio más pequeño. La mayoría de los errores nacen de un cambio demasiado grande.
3. **Empieza de nuevo** con el prompt guardado, si después de dos intentos sigue enredado. Empezar de cero parece lento, pero un artefacto reparado diez veces se vuelve cada vez más difícil de corregir.

*Diagrama: **Qué hacer cuando algo se rompe.** Cuatro tarjetas de arriba abajo: 1, pulsa «Try fixing with Claude»; 2, pega el mensaje de error y di qué esperabas; 3, vuelve a la versión anterior y pide un cambio más pequeño; 4, empieza de nuevo con el prompt guardado. Entre una y otra, la flecha «No se arregló». Desde cada tarjeta, otra flecha lleva a «Se arregló: sigues».* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-diagrama-3))

Cuando el error es de **cálculo** (no hay mensaje, pero el número está mal), el reporte se escribe como el de un error de programa: lo que ves, lo que debería ser y qué dato lo prueba.

### Prompt para la IA: Reportar un error de cálculo

```
En la versión actual del simulador de precio, el EBITDA da US$49,95 millones con el precio en US$52,50 y el escenario base. Debería dar US$20,95 millones. Parece que el cálculo ya no resta los costos fijos de US$29 millones. Corrígelo y no toques nada más: ni los controles ni los colores. Después dime qué fórmula usas ahora.
```

Fíjate en que el pedido tiene los mismos ingredientes de siempre: qué ves, qué esperabas, cuál es la causa probable y qué no tocar. Y termina pidiendo la fórmula, que es la forma de comprobar que Claude entendió el error. Los errores que dependen del tamaño del artefacto (uno de 3.000 líneas se rompe más que uno de 300) se explican en el capítulo [5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html).

## Descargar, copiar el código y guardar el prompt como la fuente real del artefacto

Un artefacto es lo que ves, pero también es un archivo. En los artefactos clásicos del chat, la ayuda de Anthropic dice que los controles de la parte de arriba del panel permiten **ver el código**, **copiarlo** o **descargarlo**. Es útil para guardar una copia de respaldo, para enviarlo a alguien que sepa de código o para mirar cómo está hecho por dentro.

Pero hay una trampa: el código es el **resultado**, no la **fuente**. El código dice cómo es el artefacto hoy; no dice por qué. La fuente real de un artefacto, como criterio de este curso, es el **prompt** que lo produjo, con todos los cambios que le pediste después. Con el prompt guardado, el artefacto puede volver a generarse si se pierde, se rompe o hay que moverlo a otra herramienta. Sin el prompt, nadie sabe qué se pidió, qué se decidió y por qué una pieza quedó así.

*Diagrama: **El prompt es la fuente.** A la izquierda, el prompt guardado (los cuatro ingredientes y los cambios pedidos, con fecha y versión); en el centro, Claude; a la derecha, el artefacto. Una flecha punteada de regreso dice «Si se pierde o se rompe: se vuelve a generar». Debajo, un recuadro: copiar el código o descargarlo es una copia de respaldo del resultado de hoy, pero no guarda el porqué.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-diagrama-6))

Un **registro del prompt** corto basta: la fecha, la versión del artefacto, el pedido completo y los cambios aplicados hasta ahí. Puede vivir en un documento, en una hoja de cálculo o en un archivo de texto en la carpeta del equipo. Lo importante es que **no viva solo en la conversación**, que puede cerrarse, perderse o ser demasiado larga para encontrar algo.

### Práctica (en el navegador): Mira un artefacto por dentro

No instalas ni cambias nada: solo miras. Abre en el navegador la página de este curso donde está el primer laboratorio de este capítulo («Cinco iteraciones»). Abre las herramientas para desarrolladores con **F12** (Windows y Linux) o **Cmd + Opción + I** (macOS) y entra a la pestaña de elementos (*Elements*).

1. Pasa el puntero por las filas del panel y mira cómo se resalta en la página la parte que corresponde.
2. Busca el texto de una tarjeta, por ejemplo «Valor 1» o «Acumulado al día 20», y mira cómo está escrito.
3. Anota tres partes de la lista de nombres del capítulo 2 (por ejemplo, tarjeta, selector, pestañas) que reconozcas en el panel.
4. Cierra las herramientas sin cambiar nada.

**Qué observar:** que el artefacto es una página como las demás: está hecho de las mismas partes que cualquier sitio web, y los nombres del curso de «Anatomía de una página web» corresponden a lo que ves escrito. Observa también que la página no dice por qué se hizo así: esa información está en el prompt.

## Compartir: empieza privado; solo tú, personas invitadas, toda la organización o cualquiera con el enlace; y quién puede ver, comentar o editar

Un artefacto **empieza privado**: solo tú lo ves. Para compartirlo eliges un alcance y, según el plan, quién entra y con qué permiso. La ayuda de Anthropic describe estas opciones (fuente: [compartir artefactos](https://support.claude.com/en/articles/9547008-share-artifacts)):

| Plan | Opciones de alcance |
|---|---|
| **Free** | «Solo tú» o «cualquiera con el enlace», para documentos, presentaciones y hojas. La cuenta debe tener al menos 30 días |
| **Pro, Max y Ultra** | «Solo tú», «cualquiera con el enlace» e **invitar personas por correo** (en beta) |
| **Team y Enterprise** | «Solo personas invitadas», «cualquiera en la organización» o «cualquiera con el enlace» (este último, solo si el administrador permite compartir fuera de la organización). Los grupos se invitan solo en Enterprise |

Y hay cuatro **niveles de acceso**: **ver**, **comentar**, **contribuir** (Team y Enterprise, con datos compartidos) y **editar**. «Contribuir» está pensado para artefactos con datos compartidos (el capítulo [4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) explica el **almacenamiento persistente** (*persistent storage*, guardar datos entre una visita y otra)). Para dejar de compartir, se vuelve a «solo tú» (o a «solo personas invitadas» en Team y Enterprise).

*Diagrama: **La escalera de alcance.** Cuatro columnas que suben de izquierda a derecha: «Solo tú» (así empieza todo artefacto; todos los planes), «Personas invitadas» (por correo en Pro, Max y Ultra, y «solo personas invitadas» en Team y Enterprise), «Cualquiera en la organización» (Team y Enterprise) y «Cualquiera con el enlace» (incluso sin cuenta; en Team y Enterprise, solo si el administrador permite compartir fuera). Debajo, los cuatro niveles de acceso: ver, comentar, contribuir y editar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-diagrama-4))

Dos reglas de prudencia. **Primera:** elige siempre el alcance más chico que cumpla la tarea. Para que Valeria vea el tablero, basta invitarla; no hace falta abrirlo a «cualquiera con el enlace». **Segunda:** antes de compartir, revisa qué datos lleva dentro. Un tablero con cifras reales en un enlace abierto es una fuga que no se deshace borrando el mensaje.

### Práctica (en el navegador): Encuentra tu plan en la ayuda de compartir

No necesitas una cuenta de Claude para leer. Abre la ayuda pública [Compartir artefactos](https://support.claude.com/en/articles/9547008-share-artifacts) y busca la fila que corresponda a tu plan (Free, Pro, Max, Ultra, Team o Enterprise).

1. Anota las opciones de alcance que tiene tu plan.
2. Anota quién puede ver, comentar, contribuir y editar.
3. Busca qué dice sobre el compartir con personas de fuera de la organización y cuántas puede haber por artefacto.
4. Escribe en una línea con qué alcance compartirías el tablero de Tomás con Valeria y por qué.

**Qué observar:** cuántas opciones tienes con tu plan y cuáles dependen de que el administrador de tu organización las encienda. Observa también la fecha de la página: es la que manda sobre este capítulo.

## El enlace abierto y quien no tiene cuenta, lo que decide la organización en los planes de equipo y empresa, y copiar un artefacto ajeno para hacer tu propia versión

**El enlace abierto** significa que cualquiera que lo tenga puede abrirlo. Según la ayuda, con el enlace abierto casi todo se abre sin iniciar sesión, pero un documento o una hoja solo se ven; no se editan. Eso sirve para mostrar un tablero a alguien de fuera, pero obliga a pensar: si el enlace se reenvía, ya no controlas quién lo ve.

**La organización decide** en Team y Enterprise. Una persona con permisos de administrador (según la ayuda de administración, [artefactos en Team y Enterprise](https://support.claude.com/en/articles/16994751)) puede apagar el compartir externo o los artefactos completos. Si no puedes compartir con alguien de fuera, probablemente no es un error: es una regla de tu empresa, y la forma correcta de cambiarla es pedirla, no saltársela.

Hay límites que conviene conocer: hasta 50 personas de fuera de la organización por artefacto, y las invitaciones vencen a los 30 días.

**Copiar un artefacto ajeno** sirve para hacer tu propia versión sin tocar el original. Según la ayuda: en los artefactos publicados clásicos, el botón «Copy» copia el código para que armes una versión aparte; en Team y Enterprise, las personas invitadas pueden duplicar el artefacto dentro de su organización. Si lo copias, la copia es tuya: según la ayuda, es una versión aparte, y los cambios que hagas no vuelven al original (fuente: [qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)).

Y la palabra «publicar»: en los artefactos clásicos del chat existe «publicar» y «despublicar», y la ayuda advierte dos cosas: que no puedes volver a publicar un artefacto después de despublicarlo y que al despublicarlo se borran sus datos guardados. En los artefactos actuales, el vocabulario es el de compartir: un alcance que eliges y puedes cambiar. Existe además una colección pública, **Explore** (en beta), que cualquiera puede recorrer: lo que está ahí es público. La diferencia entre **compartir con un equipo** y **publicar para todo el mundo** es, en el fondo, de responsabilidad: lo primero lo controlas persona por persona; lo segundo no.

## Un registro de cambios del artefacto: qué se pidió, qué se cambió y quién lo aprobó

Los equipos que mantienen herramientas, aunque sean pequeñas, llevan un **registro de cambios** (*changelog*): una lista con una fila por versión que dice qué se pidió, qué cambió, cuándo y quién dio el visto bueno. En un artefacto sirve para tres cosas: saber por qué es como es, volver a una versión conocida y demostrar que alguien **distinto de quien lo pidió** lo revisó.

*Diagrama: **Plantilla de un registro de cambios.** Una tabla con cinco columnas (versión, fecha, qué se pidió, qué cambió, quién aprobó) y tres filas de ejemplo del simulador de precio: v1 (EBITDA fijo de US$20,95 M, la aprobó Valeria), v2 (deslizador de precio, la aprobó Tomás) y v5 (el error que subió el EBITDA a US$49,95 M, que nadie aprobó y se deshizo).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html#03-diagrama-5))

El registro cabe en una hoja de cálculo o en un documento junto al registro del prompt. La regla del buen registro es que **quien pide no es quien aprueba**: la persona que verifica los números (el control de US$20,95 millones, por ejemplo) no es la misma que escribió el pedido. En el capítulo [12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) ese control forma parte de la lista de revisión antes de compartir, y en el [13](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html) verás cuándo un artefacto con registro deja de bastar y pasa a ser un producto con dueño.

> **En la práctica.** Un equipo pequeño suele resolverlo así: una carpeta compartida con tres cosas por artefacto (el prompt completo con su fecha, el registro de cambios y el enlace del artefacto) y una regla de una línea: «los cambios los pide una persona y los aprueba otra». No hace falta una herramienta especial: una hoja de cálculo y disciplina alcanzan. Cuando muchas personas dependen del artefacto, aparecen los repositorios de código y el control de versiones con **Git** (*Git*, una herramienta que guarda la historia de cada cambio de un archivo y permite volver a cualquier punto), que el capítulo 13 presenta.

La idea clave: **Un artefacto se mejora con un cambio por vez; el prompt que lo produjo vale tanto como el artefacto mismo.**

### Pruébate

- **Tomás pide cinco cambios en un solo pedido y salen tres mal. ¿Por qué es difícil arreglar eso?**
  Respuesta: Porque no sabe cuál cambio causó cada falla ni cuáles quedaron bien. Un pedido largo falla a medias y sin avisar: puede omitir, mezclar o extender un cambio. De a uno, cada cambio se prueba y se sabe exactamente cuál falló.
- **¿Qué diferencia hay entre «mejora el diseño» y «agranda el valor de la tarjeta Avance de 20 a 28 px y deja los rótulos igual»?**
  Respuesta: El segundo nombra la parte (valor de la tarjeta Avance), el cambio y la cantidad (de 20 a 28 px) y qué no se toca (los rótulos). El primero deja todas esas decisiones a Claude.
- **El simulador de la versión 5 marca un EBITDA de US$49,95 M. ¿Cómo detectas que está mal y qué haces?**
  Respuesta: Con el control del capítulo: con el precio en US$52,50 y el escenario base debe dar US$20,95 M. Lo que ocurrió es que la cuenta dejó de restar los costos fijos de US$29 M. Se deshace a la versión 4 y se pide la corrección diciendo qué estaba mal y qué no tocar.
- **¿Por qué se dice que el prompt es la fuente real del artefacto y no su código?**
  Respuesta: Porque el código dice cómo es hoy, pero no por qué: con el prompt guardado se puede volver a generar si se pierde o se rompe, y se sabe qué se decidió. Copiar o descargar el código es solo una copia de respaldo.
- **Un artefacto empieza privado. ¿Qué alcance usarías para que Valeria vea el tablero y por qué?**
  Respuesta: Invitar a Valeria por correo (Pro, Max y Ultra, en beta) o como persona invitada (Team y Enterprise): el alcance más chico que cumple la tarea. Abrirlo a «cualquiera con el enlace» no es necesario y deja de controlar quién lo ve.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué se parece y en qué se diferencia el **control de versiones** (*version control*) de Git del hábito de guardar tú las versiones de un artefacto?
   Pista: busca «qué es Git para no programadores».
2. ¿Qué es una **API** (*Application Programming Interface*) y por qué un artefacto aislado no puede llamar a la de tu empresa?
   Pista: busca «qué es una API explicación para no técnicos».
3. ¿Qué es una **copia de seguridad** (*backup*) y qué significa la regla 3-2-1?
   Pista: busca «regla de respaldo 3-2-1».
4. ¿Cómo se lee un **mensaje de error de JavaScript** en la consola del navegador y qué partes tiene?
   Pista: busca «consola de herramientas para desarrolladores error JavaScript cómo leer».

### Para saber más

- [Ayuda de Anthropic: compartir artefactos (inglés)](https://support.claude.com/en/articles/9547008-share-artifacts) · referencia
- [Ayuda de Anthropic: administración de artefactos en Team y Enterprise (inglés)](https://support.claude.com/en/articles/16994751) · referencia
- [Documentación de Claude Code: artefactos (inglés)](https://code.claude.com/docs/en/artifacts) · referencia
- [«Anatomía de una página web»: capítulo 16, pedirle cambios a la IA](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) · curso hermano
