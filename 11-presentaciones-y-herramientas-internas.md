---
titulo: "Ejemplo 6: presentaciones y pequeñas herramientas internas"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ejemplo 6: presentaciones y pequeñas herramientas internas

*Andrea Salas arma con Claude una presentación navegable con los resultados de su encuesta, y el equipo de Alimentos Ejemplo pide tres pequeñas herramientas: un comparador de proveedores, una lista de verificación de lanzamiento y un generador de fichas de producto. El capítulo muestra cada prompt, qué conviene pedir en cada caso y cuándo una herramienta que nadie mantiene se convierte en un riesgo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html.

El comité comercial de **Alimentos Ejemplo** se reúne el jueves. **Andrea Salas**, coordinadora de mercadeo, tiene los resultados de su encuesta de las Arvejas en conserva (el [capítulo anterior](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html): 120 respuestas de ejemplo y un puntaje neto de recomendación, el *Net Promoter Score*, **NPS**) y tiene que presentarlos. En vez de armar diapositivas a mano, le pide a Claude una presentación como página. Ese mismo día, **Sebastián Prieto**, gerente de compras, le pregunta a Andrea cómo hizo, porque él lleva semanas comparando tres proveedores de avena en una hoja de cálculo que nadie entiende. Este capítulo recorre las dos cosas: la **presentación** y las **pequeñas herramientas internas**.

Una presentación así es un **artefacto** (*artifact*): una página que Claude hace para ti y que puedes mostrar a otras personas. Los datos son de ejemplo, inventados para el curso. Lo que se dice del producto sale de la ayuda de Anthropic ([qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them), leída el 16 de diciembre de 2026). El producto cambia rápido: si tu pantalla no coincide, manda la ayuda.

## La presentación como página: diapositivas navegables con teclado y sin descargar nada

Una presentación tradicional es un archivo que se abre en un programa. Una **presentación como página** es una página web que muestra **una diapositiva a la vez** y se navega con las flechas del teclado. Piensa en un **rotafolio**: una hoja por idea, y se pasa a la siguiente cuando toca. La diferencia es que aquí la hoja puede tener un gráfico que se mueve, y que para compartirla basta un enlace.

> **Imagínalo así.** Una presentación es un rotafolio con memoria: cada hoja dice una cosa, la persona que habla decide cuándo pasar a la siguiente y las notas que le ayudan a recordar no se ven desde la sala. Pedírsela a Claude es dictar el guion y las hojas; lo que no dictas, lo decide quien las dibuja.

Lo que la hace utilizable en una sala son pocos elementos: la **diapositiva** (*slide*), los controles «Anterior» y «Siguiente», un **indicador de posición** («Diapositiva 3 de 7») y los **atajos de teclado**: flecha derecha e izquierda para avanzar y retroceder, y Inicio y Fin para ir a la primera y a la última. Esos atajos no vienen solos: se piden. Si el pedido no los menciona, Claude puede dejar solo los botones, y quien presenta con el control remoto de la sala se queda sin cómo avanzar.

*Diagrama: **Las partes de una presentación como página.** Una diapositiva de Alimentos Ejemplo, «Al 73,3 % le gusta el sabor», con sus piezas señaladas: título que es el mensaje, gráfico de barras con los números sobre las barras, pie con la fuente («Datos de ejemplo»), botones «Anterior» y «Siguiente», indicador «Diapositiva 3 de 7» y panel de notas del orador (visible con la tecla N). A la derecha, la lista de atajos: flechas, Inicio, Fin y N.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-diagrama-1))

La ayuda de Anthropic también describe plantillas para presentaciones y documentos en el producto (entre ellas, Slides, que según la ayuda de diciembre de 2026 está en todos los planes). Esas plantillas y su edición directa se tratan en [«Claude de punta a punta»](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html); este curso se queda con la presentación como página, que es un artefacto que tú pides, pruebas e iteras como los demás.

### Práctica (en el navegador): Navega dos presentaciones públicas solo con el teclado

Vas a comprobar cómo se comporta una presentación hecha como página. No escribes ni envías nada.

1. Abre la página de [reveal.js](https://revealjs.com/), un marco de presentaciones web de código abierto, y recorre su demostración con las flechas del teclado, sin usar el ratón.
2. Abre la página de [remark](https://remarkjs.com/), que es en sí una presentación hecha con otra herramienta pública, y navégala con las mismas teclas.
3. En cada una prueba: flecha derecha e izquierda, la tecla Inicio, la tecla Fin y la tecla Tab para ver si el **foco** (*focus*, el contorno que marca dónde estás) llega a los enlaces.
4. Anota qué le pedirías a Claude para que **tu** presentación hiciera lo mismo (atajos, indicador de posición, foco visible).

**Qué observar:** cuál de las dos se puede usar sin ratón de principio a fin, si siempre sabes en qué diapositiva estás y si el foco se ve. Si una falla, escribe el pedido de corrección con nombres exactos: «Agrega el indicador «Diapositiva N de M» abajo a la derecha y haz que la tecla Fin lleve a la última diapositiva». La [norma de teclado](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) de las pautas de accesibilidad para el contenido web (**WCAG**, *Web Content Accessibility Guidelines*, versión 2.2) explica por qué importa.

## El prompt de Andrea: estructura, mensaje por diapositiva, estilo de la marca y datos reales

Para pedir una presentación hay que decidir antes **qué quiere que piense el comité al salir**. Andrea lo resume en una frase: «el sabor gusta, el precio no tanto, y el canal cambia la historia». Con esa frase como columna, arma la lista de diapositivas y el mensaje de cada una. Lo que le pide a Claude, en un *prompt* (en español, «pedido»), es un guion, no un diseño:

### Prompt para la IA: Presentación de resultados de las Arvejas en conserva

```
Crea un artefacto con una presentación de 7 diapositivas, una por pantalla, para que Andrea Salas la muestre al comité comercial de Alimentos Ejemplo. Se navega con las flechas izquierda y derecha del teclado y con los botones «Anterior» y «Siguiente»; muestra «Diapositiva 3 de 7»; Inicio y Fin llevan a la primera y a la última; y la tecla N muestra u oculta las notas del orador.

Estructura, con el mensaje de cada diapositiva como título:
1. Portada: «Arvejas en conserva: lo que opinan 120 clientes».
2. «Preguntamos a 120 clientes en cinco preguntas»: canal de compra, sabor, precio, recomendación y comentario.
3. «Al 73,3 % le gusta el sabor»: barras de 1 a 5 con 4, 8, 20, 44 y 44 personas; 4 y 5 resaltadas.
4. «El precio convence solo al 40,0 %»: barras con 12, 22, 38, 30 y 18 personas.
5. «El NPS es +15»: una barra con 25,0 % detractores, 35,0 % pasivos y 40,0 % promotores.
6. «Qué proponemos»: tres puntos cortos.
7. «Preguntas».

Reglas: una idea por diapositiva; un solo gráfico por diapositiva con los números sobre las barras; texto de al menos 24 px y títulos de 44 px; contraste de al menos 4,5 a 1. Paleta de Alimentos Ejemplo: verde #2E6B3A, mostaza #E0A526 de acento, fondo crema #FFF8EC y texto #1F2421. Pie de cada diapositiva con la fuente: «Datos de ejemplo».

Notas del orador: 2 o 3 frases por diapositiva, visibles solo con la tecla N.

No inventes cifras ni nombres que no te haya dado. Si la presentación necesita un dato que no está aquí, escribe «Por completar».
```

Fíjate en tres decisiones del pedido. **El título es el mensaje**: «Al 73,3 % le gusta el sabor» dice más que «Resultados de sabor». **Las cifras las trae el prompt**, y se le ordena a Claude que no invente otras; es la misma regla de los datos de ejemplo del [capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html). Y **la última instrucción** prefiere un «Por completar» visible antes que un número inventado, que es el error más peligroso de una presentación: se ve profesional y está mal.

## Una idea por diapositiva, gráficos que se explican solos y notas del orador

La regla más repetida de las presentaciones es también la más difícil: **una idea por diapositiva**. Si una diapositiva necesita dos títulos, son dos diapositivas. Si la persona que habla dice «aquí hay que fijarse en…», el gráfico no se explica solo.

*Diagrama: **El guion de la presentación de Andrea.** Siete cajas en orden, cada una con su mensaje como título: portada, qué se hizo, sabor (73,3 %), precio (40,0 %), recomendación (NPS +15), qué se propone y preguntas. Una línea las agrupa en tres actos: contexto (diapositivas 1 y 2), evidencia (3 a 5) y decisión (6 y 7). Debajo de cada acto, la pregunta del comité que responde: «¿de qué hablamos?», «¿qué encontraste?» y «¿qué hacemos?».* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-diagrama-2))

La estructura en tres actos (contexto, evidencia, decisión) es una convención de las presentaciones de negocios, no una ley, pero tiene una virtud: el comité sabe en cada momento qué espera. Para cada diapositiva de evidencia, tres cuidados:

- **El gráfico se explica solo.** El título dice la conclusión, los números van **sobre las barras** y el eje tiene rótulos. Si hay que leer una leyenda de colores para entender, el gráfico no se explica solo.
- **El contraste se mide.** Texto normal, al menos 4,5 a 1 contra el fondo ([WCAG 2.2, contraste mínimo](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)); en una sala con proyector, la regla se vuelve más exigente porque los colores se lavan. El mostaza sobre crema, por ejemplo, es una combinación de la marca que **no** sirve para texto.
- **Las notas del orador** (*speaker notes*) son el guion corto de quien presenta, visibles solo para esa persona. En una página, se piden como un panel que se muestra y se oculta con una tecla, y recuerda que dentro de una sala conectada a un proyector esa tecla puede mostrar las notas a todos por error: si es un riesgo, pide también la versión sin notas.

Cuando Andrea revisa el primer resultado ve defectos típicos que se corrigen con el vocabulario del curso, de a uno:

| Pedido vago | Pedido preciso |
|---|---|
| «Que se vea más profesional» | «En todas las diapositivas, alinea el título arriba a la izquierda, a 44 px, y deja 48 px de margen a los lados; no cambies los colores» |
| «Que el gráfico se entienda» | «En la diapositiva 3, escribe el número de personas encima de cada barra y rotula el eje: «1 = nada satisfecho, 5 = muy satisfecho»» |
| «Está muy lleno» | «Pasa los tres puntos de la diapositiva 6 a una tarjeta cada uno y reduce cada punto a una línea de máximo 12 palabras» |

El laboratorio de esta sección arma la presentación con las ocho diapositivas posibles del tema. Mueve el orden, quita las que sobran y cambia el estilo: el artefacto te dice si la historia sigue siendo coherente y mide el contraste de cada estilo.

> **Laboratorio interactivo: Armador de presentación**
>
> Ordena las diapositivas con «Subir» y «Bajar», quita las que no quieras y cambia el estilo. La vista previa se reconstruye y puedes recorrerla con las flechas del teclado. La lectura te avisa si la historia se rompe (por ejemplo, proponer antes de mostrar los datos), cuántos minutos durará y cuál es el contraste del estilo elegido. Prueba el estilo «Llamativo» y mira por qué no sirve.
>
> El laboratorio no usa inteligencia artificial: la presentación ya está construida y solo se reordena. Datos de ejemplo (120 respuestas inventadas para el curso). Esquema simplificado, no es la interfaz real de Claude.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-lab-1

## Presentación interactiva: un deslizador o un filtro que se mueve en vivo frente a la audiencia

Una página puede hacer algo que un archivo de diapositivas no hace con facilidad: **responder en vivo**. Si alguien del comité pregunta «¿y en tienda de barrio, cómo les parece el precio?», Andrea puede mover un filtro en lugar de volver a calcular. Le pide a Claude una iteración con **chips** (*chip*: botones pequeños, en forma de píldora, para elegir un filtro):

### Prompt para la IA: Filtro por canal en la diapositiva 4

```
En la diapositiva 4, agrega debajo del título tres chips de filtro más uno que diga «Todos»: «Supermercado», «Tienda de barrio» y «En línea». Al elegir uno, la barra de porcentaje y el número de satisfechos con el precio (respuestas 4 y 5) se recalculan con estos datos:
- Todos: 48 de 120 (40,0 %).
- Supermercado: 18 de 54 (33,3 %).
- Tienda de barrio: 20 de 36 (55,6 %).
- En línea: 10 de 30 (33,3 %).

Muestra siempre «n = » con el número de respuestas del filtro, deja «Todos» seleccionado al abrir y no cambies nada más de la presentación. Los chips se pueden elegir con el teclado y el elegido se ve con claridad aunque no se distingan los colores.
```

Con esto, el comité descubre algo que el promedio escondía: al 55,6 % de quienes compraron en tienda de barrio el precio les parece bien, contra 33,3 % de quienes compraron en supermercado y de quienes compraron en línea. Cuatro cuidados al presentar en vivo:

1. **El número de personas siempre a la vista** («n = 30»). Un porcentaje de 30 personas no pesa lo mismo que uno de 120.
2. **El estado inicial es el general**: «Todos». Si la página se recarga, vuelve ahí.
3. **Un plan B.** Según la [documentación de red de Claude Code](https://code.claude.com/docs/en/network-config.md), el artefacto carga sus bibliotecas solo desde unos pocos sitios de internet autorizados. Como inferencia nuestra, no como dato de la ayuda, una sala sin conexión podría dejarlo sin abrir. Lleva una presentación tradicional de respaldo.
4. **Ensayar el ritmo.** Un filtro que se mueve sin pensar marea; una interacción por diapositiva, como mucho.

## Exportar, imprimir y compartir: qué formatos hay y cuándo es mejor una presentación tradicional

Una presentación como página sale al mundo de tres maneras, y conviene decidir antes cuál necesita cada ocasión.

- **Compartir el enlace.** Es lo más fácil y mantiene la interacción. Según la ayuda de Anthropic, los artefactos empiezan **privados** y quien lo creó decide con quién compartirlos (solo él, personas invitadas, la organización o cualquiera con el enlace, según el plan y lo que permita el administrador; ver el [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html)). Si compartes con el comité, comprueba antes que cada persona puede abrirlo.
- **Descargar o copiar.** En los artefactos clásicos del chat, los controles de arriba del panel permiten ver el código, copiarlo o descargarlo (ayuda de Anthropic). Imprimir la página o guardarla como PDF **no** aparece en esa ayuda: pruébalo con tu presentación antes de confiar en él, y no lo uses como único respaldo.
- **Una presentación tradicional**, hecha en un programa de presentaciones como PowerPoint, Keynote o Google Slides (marcas del mercado, solo como ejemplos).

*Diagrama: **Qué formato para qué ocasión.** Cuatro caminos a partir de la pregunta «¿Cómo se va a usar?». Presentar en vivo con interacción: página navegable (enlace). Enviar para leer o archivar: descargar o copiar con los controles del artefacto clásico (imprimir como PDF, solo tras probarlo). Que otras personas la editen o la integren a una plantilla corporativa: presentación tradicional o plantilla de presentaciones del producto. Sala sin conexión o sin control sobre el computador: presentación tradicional de respaldo. Cada camino lleva un ejemplo de Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-diagrama-3))

La regla de Andrea: **la página es para presentar y explorar; descargar o copiar, para guardar; la tradicional, para colaborar y como respaldo**. Si el comité va a editar las diapositivas, una presentación como página es la herramienta equivocada, porque editar obliga a pedirle cambios a Claude.

## Pequeñas herramientas internas: un comparador de proveedores, una lista de verificación de lanzamiento y un generador de fichas de producto

Terminada la presentación, Sebastián le pide a Andrea que le enseñe a pedir *sus* herramientas. En una empresa casi todas las áreas tienen una **pequeña herramienta interna** pendiente: algo demasiado chico para pedirle a sistemas, y demasiado repetido para hacerlo a mano. Tres que salen en Alimentos Ejemplo:

- **Comparador de proveedores** (de Sebastián): tres proveedores de avena, **Granos del Valle**, **Cereales Andinos** y **AgroSur**, puntuados de 1 a 10 en precio, plazo de entrega y calidad. Es un **puntaje ponderado** (*weighted score*), la misma cuenta del índice de satisfacción del capítulo anterior.
- **Lista de verificación de lanzamiento** (*checklist*, de Andrea): ocho tareas del lanzamiento de las Arvejas (ficha técnica aprobada, etiqueta revisada, precio confirmado en 52,80 dólares estadounidenses (US$), muestras enviadas, encuesta publicada, presentación al comité, inventario inicial y aviso en la web con la insignia «Nuevo»), cada una con su responsable y una casilla. Necesita **almacenamiento persistente** (*persistent storage*): si es personal, cada quien ve su avance; si es compartido, todo el equipo ve el mismo.
- **Generador de fichas de producto**: se llenan los campos (nombre, presentación, precio, ingredientes, conservación) y sale una **ficha técnica de producto** (*product data sheet*), un documento para imprimir. Ojo con el nombre: aquí «ficha» es un documento, no una **tarjeta** (*card*) de la interfaz, que es el nombre que usa todo el curso.

Cada una pide cosas distintas del artefacto: el comparador, una cuenta y una lectura clara; la lista de verificación, que los datos persistan; el generador, un diseño que se imprima bien. Por eso se piden por separado y con su propio prompt.

> **En la práctica.** Es frecuente que las herramientas pequeñas nazcan en una hoja de cálculo que un día crece demasiado. Cuando la lógica es pequeña y **la usan pocas personas**, un artefacto la deja más clara que la hoja: los controles están a la vista, las cuentas se muestran y no hay fórmulas escondidas en celdas. Cuando la lógica crece o la usan muchas personas, es la señal de que hay que pasar a otra herramienta, como se explica en el [capítulo 13](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html).

## Pedir la herramienta con el flujo completo: entrada, regla y salida, con ejemplos de lo que debe y no debe hacer

Una herramienta, por pequeña que sea, siempre hace tres cosas: recibe una **entrada**, aplica una **regla** y entrega una **salida**. Un buen pedido las dice las tres, y agrega **ejemplos de lo que debe y de lo que no debe hacer**, porque son los casos en los que Claude suele decidir por su cuenta.

*Diagrama: **Entrada, regla y salida del comparador de proveedores.** Tres columnas. Entrada: los puntajes de 1 a 10 de tres proveedores en precio, plazo y calidad, y los tres pesos (50 %, 30 % y 20 %). Regla: puntaje ponderado = suma de cada puntaje por su peso; si los pesos no suman 100 %, se ajustan a 100 % y se avisa. Salida: un ranking con el puntaje de cada proveedor, el ganador marcado con texto y no solo con color, y un aviso si hay empate. Debajo, dos filas de ejemplos: «debe» (mostrar los pesos usados, avisar los empates) y «no debe» (inventar proveedores o puntajes, elegir un ganador en un empate).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-diagrama-4))

El pedido completo de Sebastián, con **deslizadores** (*slider*: la barra que se arrastra para elegir un valor) para los pesos:

### Prompt para la IA: Comparador de proveedores de avena

```
Crea un artefacto que compare tres proveedores de avena de Alimentos Ejemplo: Granos del Valle, Cereales Andinos y AgroSur. Lo usará Sebastián Prieto, gerente de compras, con el área de calidad.

Entradas: puntajes de 1 a 10 en precio, plazo de entrega y calidad (fijos, de la tabla de abajo) y tres deslizadores con el peso de cada criterio, que empiezan en 50 % (precio), 30 % (plazo) y 20 % (calidad). Cuando se mueve un deslizador, los otros dos se reparten el resto en la misma proporción para que la suma sea siempre 100 %.

Tabla de puntajes (precio, plazo, calidad):
- Granos del Valle: 8, 8, 6.
- Cereales Andinos: 6, 6, 9.
- AgroSur: 9, 4, 7.

Regla: el puntaje de cada proveedor es la suma de cada puntaje multiplicado por el peso de su criterio. Muestra los puntajes con dos decimales.

Salida: una tabla ordenada de mayor a menor puntaje, con barras, el ganador marcado con la palabra «Primero» (no solo con color) y una frase como «Con estos pesos gana Granos del Valle».

Lo que debe hacer: mostrar siempre los pesos usados; mostrar «Empate» cuando dos proveedores tengan el mismo puntaje con dos decimales y no elegir uno; agregar un gráfico con la línea de cada proveedor al variar el peso de la calidad de 0 % a 100 %.
Lo que no debe hacer: inventar proveedores ni puntajes; decidir por Sebastián; mostrar solo el ganador sin los demás.

Al pie escribe: «Puntajes de ejemplo. Los pesos los decide el equipo de compras y calidad, no esta herramienta.»
```

Con esos datos, la cuenta es de lectura sencilla. Con los pesos base (50 %, 30 % y 20 %):

| Proveedor | Precio | Plazo | Calidad | Puntaje |
|---|---|---|---|---|
| **Granos del Valle** | 8 | 8 | 6 | **7,60** |
| AgroSur | 9 | 4 | 7 | 7,10 |
| Cereales Andinos | 6 | 6 | 9 | 6,60 |

Gana Granos del Valle, con 7,60. La pregunta interesante es qué pasa si calidad pesa más. Si se sube el peso de la calidad y el precio y el plazo se reparten el resto en proporción 5 a 3, **hay un punto exacto en que el primero cambia: 40 %**. Con la calidad en 40 %, Granos del Valle y Cereales Andinos empatan en 7,20; por encima de 40 %, gana **Cereales Andinos**. Mueve el deslizador y encuéntralo tú.

> **Laboratorio interactivo: Comparador de proveedores**
>
> Cambia los pesos de precio, plazo y calidad (cuando mueves uno, los otros dos se reparten el resto) y mira cómo cambia el ranking y el gráfico. Busca el peso de la calidad en el que el primero deja de ganar, o pulsa «Buscar el punto de cambio». Prueba también «El precio manda»: un tercer proveedor llega a la cima.
>
> El laboratorio no usa inteligencia artificial: aplica la cuenta del prompt con puntajes fijos de ejemplo. El gráfico supone que precio y plazo se reparten el resto con la proporción que tengan en ese momento. Esquema simplificado.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-lab-2

El gráfico de la derecha del laboratorio es lo que la figura siguiente dibuja: tres líneas, una por proveedor, que se cruzan en 40 %. Un solo ranking dice **quién gana con esos pesos**; el gráfico dice **qué tan frágil es** esa victoria.

*Diagrama: **Puntaje de cada proveedor según el peso de la calidad.** Un gráfico de líneas. El eje horizontal va de 0 % a 100 % de peso de calidad, con precio y plazo repartiendo el resto en proporción 5 a 3. Granos del Valle baja de 8,0 a 6,0; Cereales Andinos sube de 6,0 a 9,0; AgroSur casi no se mueve (de 7,1 a 7,0). Una marca vertical en 20 % (los pesos base) y otra en 40 % (el punto en que Granos del Valle y Cereales Andinos empatan en 7,2). A la izquierda de 40 % gana Granos del Valle; a la derecha, Cereales Andinos.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-diagrama-5))

### Práctica (en el navegador): Reproduce el ranking en una hoja de cálculo

Usa la hoja de cálculo gratuita del navegador que ya tengas, con los datos de ejemplo de esta sección.

1. Escribe la tabla de puntajes de los tres proveedores y, en otra celda, los pesos 50 %, 30 % y 20 %.
2. Calcula el puntaje de cada proveedor con la función que multiplica y suma dos listas (SUMAPRODUCTO en español, SUMPRODUCT en inglés).
3. Cambia los pesos a 37,5 %, 22,5 % y 40 % y vuelve a calcular.

**Qué observar:** con los pesos base debes obtener 7,60, 7,10 y 6,60. Con 37,5 %, 22,5 % y 40 % verás un empate exacto en 7,20 entre Granos del Valle y Cereales Andinos, y AgroSur en 7,08 (7,075 sin redondear). Si tu hoja coincide con el laboratorio, ya tienes una segunda fuente; si no, revisa qué pesos escribiste, porque ese es el origen casi siempre.

Una advertencia de fondo: este tipo de cuenta se llama **suma ponderada** (*weighted sum model*) y es uno de los métodos más simples de **decisión multicriterio**; funciona si los puntajes y los pesos están bien dados, y esa es la parte que **no** pone el artefacto. Quien decide los pesos decide el resultado, como en el índice de satisfacción del capítulo 10.

Los otros dos pedidos siguen el mismo molde, y cada uno agrega lo que le toca:

- **Lista de verificación de lanzamiento**: «Ocho tareas con responsable y casilla; guarda el avance en almacenamiento compartido, para que todo el equipo vea el mismo; muestra «5 de 8 listas»; al marcar una tarea, anota la fecha en el registro; no borres tareas, solo márcalas». El cuidado nuevo: con datos compartidos, **todos pueden cambiar todo** ([capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html)).
- **Generador de fichas de producto**: «Campos nombre, presentación, precio, ingredientes y conservación; vista previa de la ficha en una hoja vertical lista para imprimir; si un campo está vacío, escribe «Por completar» y no inventes datos». El cuidado nuevo: lo que dice la ficha lo da el área de calidad, **no la inteligencia artificial** (*artificial intelligence*, IA).

## El problema de las herramientas que nadie mantiene: quién es el dueño, dónde vive el prompt y cada cuánto se revisa

Lo más caro de una herramienta interna no es hacerla: es **que siga funcionando y diciendo la verdad un año después**. Una herramienta chica que nadie cuida se vuelve un riesgo silencioso: los puntajes de los proveedores ya no son los de hoy, el responsable de una tarea cambió de área y la ficha lleva una conservación vieja. Nada falla con ruido: simplemente se decide con datos de hace un año.

> **Imagínalo así.** Una herramienta interna es un botiquín: sirve el día que lo necesitas **si** alguien repuso lo que se usó y revisó lo que venció. El botiquín que nadie mira está lleno de pastillas vencidas y da una falsa tranquilidad.

Cuatro preguntas hacen que la herramienta no se vuelva huérfana:

1. **¿Quién es el dueño?** Una persona con nombre, no «compras». Sebastián, para el comparador; Andrea, para la presentación y la lista de verificación.
2. **¿Dónde vive el prompt?** El prompt que produjo la herramienta es su fuente real (lo dijo el [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html)): guárdalo con la herramienta, con su fecha, en un lugar que el equipo encuentre.
3. **¿Cada cuánto se revisa?** Una fecha en el calendario («revisar puntajes cada tres meses»), no un propósito.
4. **¿Cuándo se apaga?** Qué señal indica que la herramienta ya no sirve: el proveedor desapareció, la presentación ya se hizo, hay una herramienta mejor.

*Diagrama: **El ciclo de vida de una herramienta interna.** Un círculo de cinco pasos: pedir (prompt guardado con fecha), probar (casos conocidos y extremos), usar (con el dueño nombrado), revisar (fecha fija: puntajes, responsables, datos) y retirar o pasar a otra herramienta (cuando muchas personas dependen de ella). Al centro, la ficha de la herramienta con siete datos: nombre, dueño, para qué sirve, qué datos usa y de qué fecha, dónde está el prompt, última revisión y próxima revisión.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/11-presentaciones-y-herramientas-internas.html#11-diagrama-6))

Esas respuestas caben en una **ficha de la herramienta**, que se pega en la primera pantalla del artefacto o en el mismo documento donde se guarda el prompt:

| Dato | Comparador de proveedores |
|---|---|
| Nombre | Comparador de proveedores de avena |
| Dueño | Sebastián Prieto, gerente de compras |
| Para qué sirve | Comparar tres proveedores con pesos que decide compras con calidad |
| Datos que usa | Puntajes de ejemplo, última actualización: 16-12-2026 |
| Dónde está el prompt | En la carpeta del equipo de compras, con la versión del artefacto |
| Última revisión | 16-12-2026 |
| Próxima revisión | Cada tres meses, o antes si cambia un proveedor |

Con la ficha completa, la herramienta puede crecer o morir sin que nadie se sorprenda. Y cuando más de unas pocas personas dependen de ella, o toca datos sensibles, el [capítulo 13](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html) explica cuándo conviene pasarla a un repositorio o a una herramienta del mercado. Antes de compartir cualquier cosa, la lista de revisión del [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html).

### Pruébate

- **¿Por qué la presentación de Andrea usa como título «Al 73,3 % le gusta el sabor» y no «Resultados de sabor»?**
  Respuesta: Porque el título es el mensaje: el comité entiende la conclusión sin que nadie la explique, y cada diapositiva queda con una sola idea.
- **¿Qué cuatro cosas hay que pedir para que una presentación como página se use en una sala?**
  Respuesta: Navegación con flechas del teclado, indicador de posición y atajos de Inicio y Fin, más una presentación tradicional de respaldo. Imprimir o guardar como PDF no está respaldado por la ayuda de Anthropic: pruébalo antes de confiar.
- **En el comparador, con los pesos 50 %, 30 % y 20 %, ¿quién gana y con cuánto?**
  Respuesta: Granos del Valle, con 7,60 (AgroSur 7,10 y Cereales Andinos 6,60).
- **¿En qué peso de calidad deja de ganar Granos del Valle y quién pasa a ganar?**
  Respuesta: Por encima de 40 % (con precio y plazo repartiendo el resto en proporción 5 a 3): en 40 % empatan en 7,20 y después gana Cereales Andinos.
- **¿Qué cuatro preguntas evitan que una herramienta interna quede huérfana?**
  Respuesta: Quién es el dueño, dónde vive el prompt, cada cuánto se revisa y cuándo se apaga.

La idea clave: **Una herramienta interna pequeña se pide con su flujo completo y su dueño: lo que nadie mantiene se convierte en un riesgo.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **modo presentador** (*presenter view*) de los programas de presentaciones y qué muestra que no ve la audiencia?
   Pista: busca «vista del presentador PowerPoint qué muestra».
2. ¿Qué es la **carga cognitiva** (*cognitive load*) y qué dice sobre cuánta información cabe en una diapositiva?
   Pista: busca «teoría de la carga cognitiva presentaciones».
3. ¿Qué otros métodos de **decisión multicriterio**, además de la suma ponderada, existen para comparar proveedores?
   Pista: busca «proceso analítico jerárquico (AHP, *Analytic Hierarchy Process*) proveedores».
4. ¿Qué es el **bus factor** y por qué importa que una sola persona entienda una herramienta?
   Pista: busca «bus factor qué es».
5. ¿Qué es una **matriz de asignación de responsabilidades** (*Responsible, Accountable, Consulted, Informed*, RACI) y cómo ayudaría a fijar el dueño de una herramienta?
   Pista: busca «matriz RACI para qué sirve».

### Para saber más

- [Ayuda de Anthropic: qué son los artefactos y cómo se usan (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · ayuda oficial
- [reveal.js: marco de presentaciones web (inglés)](https://revealjs.com/) · herramienta
- [WCAG 2.2: contraste mínimo (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · norma
- [WebAIM: verificador de contraste (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta
- [Wikipedia: modelo de suma ponderada (inglés)](https://en.wikipedia.org/wiki/Weighted_sum_model) · lectura
- [Wikipedia: análisis de decisión multicriterio (inglés)](https://en.wikipedia.org/wiki/Multiple-criteria_decision_analysis) · lectura
- [Documentación de Claude Code: red y sitios autorizados (inglés)](https://code.claude.com/docs/en/network-config.md) · documentación oficial
