---
titulo: "Ejemplo 2: un árbol de valor navegable"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ejemplo 2: un árbol de valor navegable

*Tomás Quintero ya tiene su tablero de ventas. Ahora Valeria Saavedra, la directora financiera de Alimentos Ejemplo, le pide algo más difícil: que el árbol de valor que vive en su hoja de cálculo se pueda abrir, cerrar y mover desde una página. Este capítulo muestra cómo se describe un árbol como datos, cómo se pide que se navegue y se calcule, qué errores aparecen en las iteraciones y cuándo un artefacto deja de bastar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html.

**Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo**, recibe un pedido de **Valeria Saavedra**, la directora financiera: «Tengo el árbol del EBITDA (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización) en una hoja de cálculo, con cuarenta filas. Quiero algo que le pueda mostrar al comité: que se abra rama por rama y que, si bajo el costo del material, se vea cuánto sube el resultado». Tomás decide pedírselo a Claude como un **artefacto** (*artifact*). En el [capítulo 6](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) pidió un tablero de ventas; este es el segundo ejemplo de la galería, y es más exigente porque tiene estructura, cálculo y navegación a la vez. Todas las cifras de la empresa son ficticias, de ejemplo.

## El pedido: de la hoja de cálculo de Valeria Saavedra a un árbol que se abre y se cierra

Piensa en las carpetas de tu computador. Una carpeta cerrada muestra su nombre; la abres y ves lo que contiene; abres una subcarpeta y sigues bajando. Nadie muestra los miles de archivos a la vez: se baja por niveles, y arriba siempre se ve el camino («Documentos › Finanzas › 2026»). Un árbol de valor navegable es lo mismo, pero con cifras: en cada **nodo** (cada punto del árbol, con su indicador) hay un valor, y cada valor se explica con los nodos que tiene debajo.

> **Imagínalo así.** Un árbol de valor navegable es un índice plegable. El EBITDA es el título del libro; los ingresos, el costo de ventas y los gastos operativos son sus capítulos; cada capítulo se abre en secciones, y en las hojas están los datos que alguien mide o decide. Quien lo lee abre solo lo que le interesa y siempre sabe en qué página está.

Un **árbol de valor** (*value driver tree*, VDT) es un modelo en el que cada indicador cuelga, por una fórmula, del resultado financiero que mueve; y un **inductor** (*driver*) es el dato de abajo que, al cambiar, mueve lo de arriba. El curso [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) lo explica a fondo. Aquí solo hace falta saber que la copa del árbol es el **EBITDA**: US$20,0 M al año, igual a los ingresos de US$100,0 M, menos el **costo de ventas** (**COGS**, *Cost of Goods Sold*) de US$60,0 M, menos los **gastos operativos** (**OPEX**, *Operating Expenses*) de US$20,0 M.

*Diagrama: **De la hoja de Valeria al artefacto de Tomás.** Tres columnas de izquierda a derecha. A la izquierda, la hoja de cálculo con cuarenta filas planas: nombre, valor y fórmula, sin ver quién cuelga de quién. En el centro, el pedido de Tomás a Claude, con tres ingredientes marcados: los nodos como datos, la navegación (abrir y cerrar) y el cálculo (cambiar un inductor). A la derecha, el artefacto: el EBITDA arriba con un signo «+» para abrir cada rama, una barra lateral (*sidebar*) de detalle a un lado y las migas de pan arriba.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-diagrama-1))

El pedido de Tomás tiene tres partes y cada una se puede pedir por separado: **tener** el árbol (los nodos y sus cifras), **recorrerlo** (abrir, cerrar, saber dónde estás) y **moverlo** (cambiar un inductor y ver el efecto). El orden importa, y lo verás en las iteraciones: primero se acierta con los datos, después con la navegación, al final con el cálculo.

## Cómo describir un árbol en un pedido (*prompt*): nodos, relaciones y fórmulas como datos, no como dibujo

La primera tentación es pedir un dibujo: «hazme un árbol del EBITDA de una empresa de alimentos». Claude lo hará, y se verá bien, pero las cifras saldrán de su imaginación: un EBITDA de 18, unos ingresos de 95, costos que no suman. Un dibujo no tiene cómo comprobar nada. Lo que Valeria necesita es un **modelo** con cifras que cuadran, y la pantalla es solo su vista.

Por eso el *prompt* (el texto que se le escribe a Claude; en español, «pedido») describe el árbol como **datos**: para cada nodo, su nombre, de quién cuelga, cómo se calcula y cuánto vale. Con esos datos, Claude puede dibujar el árbol, abrirlo, cerrarlo y recalcularlo, porque tiene la información y no solo la imagen.

*Diagrama: **Pedir un dibujo contra pedir datos.** Dos columnas. A la izquierda, «Pídele un dibujo»: el pedido de una línea, el árbol bonito con cifras inventadas (EBITDA 18, ingresos 95) y la lista de lo que no se puede hacer con él: no reconcilia, no se puede cambiar un valor, no se sabe de dónde salió cada número. A la derecha, «Pídele los datos»: el pedido con la lista de nodos, el mismo árbol con las cifras de la hoja y lo que sí se puede: abrir, cambiar, recalcular y comprobar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-diagrama-2))

El primer pedido de Tomás, completo, es el que sigue. Fíjate en que usa los cuatro ingredientes del [capítulo 2](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html) (propósito, datos, interacción y estilo) y que le pide a Claude declarar sus dudas antes de construir.

### Prompt para la IA: Pedido inicial: el árbol como datos

```
Quiero un artefacto: una página con un árbol de valor de Alimentos Ejemplo, una empresa ficticia de alimentos envasados. Las cifras son de ejemplo (sintéticas) y la página debe decirlo en un aviso visible.

Propósito: que Valeria Saavedra, directora financiera, le muestre al comité cómo se construye el EBITDA y qué inductores lo mueven.

Datos: usa solo estos nodos y no inventes ni redondees ninguna cifra. Valores anuales en dólares.
- EBITDA = ingresos − costo de ventas − gastos operativos = 20,0 M
- Ingresos = unidades vendidas × precio neto = 100,0 M. Unidades vendidas = clientes activos (200.000) × pedidos por cliente (5) × unidades por pedido (2) = 2.000.000. Precio neto = US$50 por unidad.
- Costo de ventas = costo variable + costo fijo = 60,0 M.
- Costo variable = material + otros costos variables = 51,0 M. Material = unidades vendidas × costo de material por unidad (US$13,50) = 27,0 M. Otros costos variables = producción variable (US$9,00 por unidad, 18,0 M) + logística variable (US$3,00 por unidad, 6,0 M) = 24,0 M.
- Costo fijo = producción fija (6,0 M) + logística fija (3,0 M) = 9,0 M.
- Gastos operativos = suma de siete partidas = 20,0 M: comercial 6,0; personal administrativo 5,0 (nómina 3,0 + gasto de reemplazo 2,0, que es 1.000 empleados × rotación de 20 % × US$10.000); tecnología 3,0; instalaciones 2,0; investigación y desarrollo 1,6; legal y finanzas 1,4; otros 1,0.

Interacción: el árbol empieza cerrado, solo con el EBITDA. Cada nodo con hijos tiene un botón + o − para abrirlo o cerrarlo.

Estilo: fondo crema, verde oscuro para los títulos, texto legible a 390 píxeles de ancho y navegable con el teclado.

Antes de construir, dime qué supuestos haces y qué dudas tienes.
```

La última línea es la que evita sorpresas. Claude puede contestar con dos o tres preguntas útiles («¿el costo de reemplazo está dentro de personal administrativo o aparte?») y, si los datos no cuadran, advertirlo antes de construir. Si Valeria hubiera pegado una hoja con una resta mal hecha, este es el momento en que puede salir.

## La estructura de datos del árbol: un listado de nodos con padre, fórmula y valor, y por qué importa

Por dentro, un árbol así es una lista de filas. Cada fila es un **nodo** (*node*) y dice cuatro cosas: cómo se llama, de quién cuelga (su **padre**, *parent*), cómo se calcula y cuánto vale. Una parte de la lista de Alimentos Ejemplo se ve así:

| Nodo | Padre | Cómo se calcula | Valor |
|---|---|---|---|
| EBITDA | (ninguno) | ingresos − costo de ventas − gastos operativos | US$20,0 M |
| Ingresos | EBITDA | unidades vendidas × precio neto | US$100,0 M |
| Unidades vendidas | Ingresos | clientes × pedidos × unidades por pedido | 2.000.000 |
| Precio neto | Ingresos | dato de entrada | US$50 |
| Costo de ventas | EBITDA | costo variable + costo fijo | US$60,0 M |
| Costo variable | Costo de ventas | material + otros costos variables | US$51,0 M |
| Material | Costo variable | unidades × costo de material por unidad | US$27,0 M |
| Costo de material por unidad | Material | dato de entrada | US$13,50 |
| Costo fijo | Costo de ventas | producción fija + logística fija | US$9,0 M |
| Gastos operativos | EBITDA | suma de siete partidas | US$20,0 M |

Esa tabla es lo que verás escrito por dentro del artefacto, con otro formato, y no necesitas escribirla tú: Claude la genera a partir de tu pedido. Pero conviene saber que existe, porque explica tres cosas.

1. **Cambiar un valor es cambiar una fila.** Si el costo de material baja, se modifica una celda y todo lo que cuelga de ella se recalcula. En un dibujo, habría que redibujar.
2. **Agregar una rama es agregar filas.** Para sumar una partida al OPEX se agrega una fila con su padre. No hay que rehacer el árbol.
3. **Se puede verificar.** Con la lista a la vista, un humano puede revisar que el padre suma lo que sus hijos dicen. Sin ella, hay que creerle a la pantalla.

*Diagrama: **La misma información como lista y como árbol.** A la izquierda, la lista de nodos como tabla (nombre, padre, fórmula, valor) con tres filas resaltadas: Material, Costo variable y Costo de ventas. A la derecha, los mismos nodos como árbol, con la rama Material–Costo variable–Costo de ventas–EBITDA marcada. Una flecha doble dice «una es la vista de la otra»: quien cambia una fila cambia el árbol.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-diagrama-3))

Una advertencia honesta: en una empresa real, un mismo dato alimenta varias ramas. Las unidades vendidas cuentan para los ingresos y también para el material, la producción y la logística, así que el modelo es en realidad una red y no un árbol puro (el curso «Árboles de valor» lo llama grafo). El artefacto lo resuelve mostrando cada nodo bajo un solo padre y diciendo en su barra lateral de detalle de dónde más se alimenta. Si Claude dibuja las unidades solo debajo de los ingresos y olvida que el material también depende de ellas, el árbol se verá bien y calculará mal; lo verás más adelante, en las iteraciones.

## Navegar: expandir y contraer, el panel de detalle y las migas de pan que muestran dónde estás

Con los datos correctos, se pide la navegación. Tres piezas, con los nombres de «Anatomía de una página web» ([capítulo 4](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html) y [capítulo 6](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html)):

- **Abrir y cerrar con un acordeón** (*accordion*): cada rama tiene un botón + o − que despliega a sus hijos. Empezar cerrado y abrir de a una rama evita la pared de cuarenta filas.
- **Una barra lateral** (*sidebar*) de detalle, fija al lado: al elegir un nodo muestra su valor, su fórmula, sus hijos y quién es el dueño del dato.
- **Migas de pan** (*breadcrumbs*) arriba: «EBITDA › Costo de ventas › Costo variable › Material». Dicen dónde estás y cada paso es un botón para subir.

Prueba las tres en el laboratorio. Abre «Gastos operativos», elige «Gasto de reemplazo» y mira que la barra lateral explique que sale de empleados × rotación × costo de reemplazo. Después activa el error de la hoja y observa qué pasa con la fila del total.

> **Laboratorio interactivo: Árbol que se abre**
>
> Abre y cierra las ramas de ingresos, costos y gastos de Alimentos Ejemplo. Pulsa el nombre de un nodo para ver su detalle y usa las migas de pan para subir. Cada nodo con fórmula se reconcilia con sus hijos: la suma, el producto o la resta da el valor del nodo. Activa «Simular un error en la hoja» para ver cómo un total que no suma sus partes se marca como «No reconcilia».
>
> Esquema simplificado de un artefacto, con datos sintéticos de Alimentos Ejemplo: no llama a ninguna IA ni a la red. Pulsa el signo + o − para abrir o cerrar una rama y el nombre de un nodo para ver su detalle.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-lab-1

### Práctica (en el navegador): Compara el árbol de este curso con el del curso «Árboles de valor»

Vas a abrir dos laboratorios en tu navegador y a compararlos. No escribes ni envías nada.

1. Abre el [primer capítulo de «Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) y busca el laboratorio «Tablero contra árbol». Pasa a «Árbol de valor» y abre y cierra ramas con los signos + y −.
2. En otra pestaña, abre el laboratorio «Árbol que se abre» de esta sección.
3. Anota tres cosas que son iguales (por ejemplo, las cifras del EBITDA) y tres que son distintas (cómo se dibuja, cómo se ve el detalle, qué se puede cambiar).
4. Para cada diferencia, escribe en una línea cómo la pedirías en un prompt, con los nombres de las partes de la página.

**Qué observar:** las cifras del tronco coinciden, porque los dos parten de los mismos datos; lo que cambia es la vista. Uno dibuja cajas unidas por líneas y el otro una lista con signos + y −, y cada elección se pide con palabras distintas («dibuja las ramas como cajas conectadas» frente a «muestra cada rama como un acordeón»).

## Calcular: propagar un cambio hasta el EBITDA y verificar que las ramas reconcilian con el tronco

La pregunta de Valeria era: ¿cuánto sube el resultado si compras baja el costo del material? **Sebastián Prieto**, gerente de compras, cree que puede lograr un 5 %. El costo de material por unidad pasa de US$13,50 a US$12,825. Con 2.000.000 de unidades, el material baja de US$27,0 M a US$25,65 M, es decir, US$1,35 M menos. El costo variable, el costo de ventas y el EBITDA se mueven en la misma cantidad: **el EBITDA sube de US$20,0 M a US$21,35 M**.

Esa cadena se llama **propagar** (*propagate*) un cambio: el valor modificado avanza hacia arriba por las fórmulas hasta llegar a la copa. Un artefacto bien pedido lo hace en vivo y muestra por dónde pasó.

*Diagrama: **El camino de un cambio hasta el EBITDA.** Cuatro cajas en cadena, de abajo hacia arriba, con sus cifras de antes y después: costo de material por unidad (US$13,50 a US$12,825), material (US$27,0 M a US$25,65 M), costo de ventas (US$60,0 M a US$58,65 M) y EBITDA (US$20,0 M a US$21,35 M). Cada flecha lleva su fórmula («× 2.000.000 unidades», «+ otros costos variables y fijos», «ingresos − costo de ventas − gastos»). A la derecha, la hoja de control: unidades × (precio − costos variables por unidad) − costos fijos da también US$21,35 M.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-diagrama-4))

Pero un número bonito no prueba nada. Hay dos controles que Tomás pide de entrada.

- **Reconciliar** (*reconcile*): cada padre debe ser igual a lo que dicen sus hijos. Si el OPEX dice 20,0 y sus siete partidas suman 20,5, el árbol lo marca «No reconcilia». Es la misma idea de una conciliación bancaria: dos caminos al mismo número, y si no coinciden hay un error.
- **Una hoja de control**: una cuenta aparte que llega al EBITDA por otro camino. Aquí, unidades × contribución por unidad (lo que deja cada unidad vendida después de sus costos variables) − costos fijos totales. Si el árbol y la hoja difieren, algo está mal en uno de los dos.

Y conviene verificar contra casos que se conocen de antemano. Para Alimentos Ejemplo, el árbol debe dar estos resultados (que también salen del curso de árboles de valor):

| Cambio | Efecto en el EBITDA | EBITDA resultante |
|---|---|---|
| Costo de material −5 % | +US$1,35 M | US$21,35 M |
| Precio neto +1 % | +US$1,00 M | US$21,00 M |
| Clientes activos +1 % | +US$0,49 M | US$20,49 M |
| Rotación de personal 20 % → 15 % | +US$0,50 M | US$20,50 M |

El tercer renglón es la trampa clásica: un 1 % más de clientes vende un 1 % más de unidades, pero esas unidades también cuestan material, producción y logística (US$25,50 por unidad), así que cada una deja US$24,50 y no los US$50 del precio. Un árbol que dé +US$1,00 M para ese cambio olvidó los costos que cuelgan de las unidades.

> **Laboratorio interactivo: Cambia un inductor**
>
> Elige un inductor (el costo de material, el precio, los clientes, la rotación…) y mueve el deslizador (*slider*). La tabla lista los nodos que cambian, desde el dato hasta el EBITDA, y la hoja de control calcula el resultado por otro camino. Prueba primero «Material −5 %» y comprueba los US$21,35 M; después «Clientes +1 %» y mira que el efecto sea de US$0,49 M y no de US$1,00 M.
>
> Esquema simplificado de un artefacto con datos sintéticos de Alimentos Ejemplo. La «hoja de control» calcula el EBITDA por otro camino (unidades × contribución unitaria − costos fijos), como lo haría una hoja de cálculo aparte.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-lab-2

### Práctica (en el navegador): Reproduce el EBITDA de US$21,35 M en una hoja de cálculo

Usa la hoja de cálculo que ya tengas (Excel, Google Sheets, LibreOffice Calc) o una gratuita en el navegador. Los datos son los de ejemplo del curso: no uses datos de tu empresa.

1. En la columna A escribe los nombres y en la B los valores: unidades vendidas 2000000; precio neto 50; costo de material por unidad 12,825; producción variable por unidad 9; logística variable por unidad 3; costos fijos del costo de ventas 9000000; gastos operativos 20000000.
2. En una celda calcula los ingresos (unidades × precio) y en otra el costo de ventas (unidades × la suma de los tres costos por unidad + costos fijos).
3. Calcula el EBITDA: ingresos − costo de ventas − gastos operativos.
4. Cambia el costo de material a 13,5 y mira cómo vuelve a US$20 M.

**Qué observar:** con 12,825 el EBITDA es 21.350.000 y con 13,5, 20.000.000. Compara con el laboratorio: son los mismos dos números. Esa hoja es tu «hoja de control»: si algún día un artefacto da otra cifra con los mismos datos, la hoja te dice cuál de los dos se equivocó.

## Cuándo un árbol hecho con un artefacto es suficiente y cuándo hace falta una plataforma

Un artefacto es ideal para **explorar y explicar**: Valeria lo abre en una reunión, mueve un inductor, el comité ve el efecto. Es rápido de pedir, se corrige con frases y se comparte con un enlace. Pero tiene límites que ya conoces del [capítulo 5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html): corre aislado, no tiene servidor propio, no identifica por sí mismo a quien lo abre y los datos que contiene son, normalmente, pegados o de ejemplo (una foto, como en el [capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html)); con conectores o almacenamiento compartido pueden estar vivos (capítulos [4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) y [5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html)), pero siguen sin lo que da una plataforma: auditoría, permisos por rama, historia de cada cifra e integración con el ERP (*Enterprise Resource Planning*, el sistema de gestión de la empresa).

Eso alcanza para un árbol de unas decenas de nodos, con fórmulas simples, que revisa una sola persona. Deja de alcanzar cuando aparecen estas señales:

- **Los datos cambian solos y deben quedar auditados.** El costo de material de hoy no es el de enero; si el artefacto no lee la fuente, alguien tiene que pegar los valores cada mes, y aun conectado no deja rastro de quién cambió qué ni se integra con el ERP.
- **Mucha gente edita** y hay que saber quién cambió qué y cuándo, con permisos por rama del árbol y por área, más finos que los niveles de acceso de un artefacto (ver, comentar, contribuir, editar).
- **Hay relaciones que no son fórmulas.** Una hipótesis («si baja la rotación, mejora la calidad») no se calcula como una identidad, y el árbol tiene que separarlas.
- **El árbol crece** a cientos de nodos con historia y escenarios guardados.

*Diagrama: **Artefacto o plataforma.** Dos columnas con cuatro filas. Para cada fila, qué hace el artefacto y qué haría una plataforma: datos (normalmente pegados o de ejemplo, o vivos con conectores, frente a conectados a la fuente con auditoría e integración con el ERP); personas (pocas, con los niveles de acceso del artefacto, frente a muchas con permisos por rama); historia (la versión del artefacto, frente a la historia de cada cifra y cada escenario); relaciones (fórmulas, frente a fórmulas, hipótesis y atribución). Una flecha dice: «empieza en el artefacto; si dos señales se encienden, pasa a la plataforma».* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-diagrama-5))

El modelo completo (cómo se guardan los nodos, cómo se calcula en orden, cómo se separan las identidades de las hipótesis) está en el curso «Árboles de valor», en los capítulos de [herramientas del mercado](https://aaramirez.github.io/arboles-de-valor/16-herramientas-del-mercado.html), [modelo de datos](https://aaramirez.github.io/arboles-de-valor/18-modelo-de-datos.html) y [motor de cálculo](https://aaramirez.github.io/arboles-de-valor/19-motor-de-calculo.html). Este capítulo se queda con lo que un artefacto sabe hacer. Y como el producto cambia rápido, lo que hoy puede un artefacto se consulta siempre en la [ayuda oficial de Anthropic](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) (la fuente que usa este curso).

> **En la práctica.** Imagina un equipo de finanzas que arma su árbol de indicadores en un artefacto y lo usa en dos comités. Funciona mientras una sola analista pega las cifras de cada mes. Cuando otras tres áreas quieren cargar sus propios datos y comparar con el año anterior, el equipo ve que necesita historia, permisos y una fuente única: deja el artefacto como «maqueta» para explicar el modelo y pasa el modelo a una herramienta de BI. La maqueta sigue sirviendo para capacitar.

## Las iteraciones: del árbol estático al navegable, del navegable al simulable

El árbol de Tomás no salió de un solo pedido. Salió de cinco iteraciones, cada una con su **versión** (*version*), y con un error en el camino. Una **iteración** (*iteration*) es una vuelta de pedir, mirar y corregir; el [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) explica cómo se versiona.

*Diagrama: **Cinco iteraciones, cinco versiones.** Una línea de tiempo con cinco paradas. V1, estático: se ve bien pero las cifras son inventadas. V2, con datos: las cifras son las de la hoja, pero todo está abierto y hay que desplazarse mucho. V3, navegable: acordeón, barra lateral de detalle y migas de pan. V4, simulable: un deslizador cambia un inductor, pero el efecto de «clientes +1 %» sale mal (US$1,00 M). V5, con control: hoja de control y marca «No reconcilia». Debajo de cada parada, el error y el pedido que lo corrigió.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html#07-diagrama-6))

**V1, estático.** Pedido de una línea («un árbol del EBITDA de Alimentos Ejemplo»). Resultado: bonito, y con cifras inventadas (un EBITDA de 18). Corrección: el pedido inicial de arriba, con los nodos como datos. **V2, con datos.** Las cifras ya son las de la hoja, pero el árbol sale todo abierto: más de treinta filas en una pantalla. Corrección: «Empieza cerrado y deja un botón + o − en cada nodo con hijos». **V3, navegable.** Al contraer una rama, Tomás no sabe dónde está. Corrección:

### Prompt para la IA: Iteración 3: dónde estoy

```
Mantén todo igual. Agrega arriba del árbol unas migas de pan con el camino del nodo elegido (por ejemplo, EBITDA › Costo de ventas › Costo variable › Material), cada paso como botón para subir. Y a la derecha del árbol, una barra lateral de detalle que muestre del nodo elegido su valor, su fórmula, sus hijos con sus valores y su dueño. Si no hay un nodo elegido, que la barra lateral diga «Elige un nodo del árbol». En el celular, que la barra lateral quede debajo del árbol.
```

**V4, simulable.** Se agrega un selector de inductor y un deslizador. El error aparece al probar el caso conocido: con «Clientes +1 %» el EBITDA sube US$1,00 M en lugar de US$0,49 M. Claude había multiplicado el cambio por el precio y olvidado los costos que cuelgan de las unidades. Corrección:

### Prompt para la IA: Iteración 4: el efecto de las unidades

```
Con «Clientes activos +1 %» el EBITDA sube US$1,00 M y debería subir US$0,49 M. Las unidades vendidas también alimentan el material, la producción variable y la logística variable, no solo los ingresos. Corrige el cálculo para que cada una de esas tres partidas se recalcule con las unidades nuevas, y no toques nada más.
```

**V5, con control.** Para no depender de que Tomás pruebe cada caso a mano, se pide que el artefacto se vigile solo:

### Prompt para la IA: Iteración 5: reconciliar y controlar

```
Agrega dos controles. Uno: en cada nodo con fórmula, compara el valor del nodo con lo que dan sus hijos; si no coinciden, muestra al lado del nodo la insignia «No reconcilia» con la diferencia en dólares. Dos: debajo del EBITDA, una «hoja de control» que calcule el EBITDA por otro camino (unidades × (precio − costos variables por unidad) − costos fijos totales) y diga si coincide con el del árbol. Que los dos controles se vean en texto, no solo en color.
```

Cada pedido cambia una sola cosa, y cada uno deja una versión a la que se puede volver. Si V4 hubiera salido peor, Tomás habría regresado a V3 y habría repetido el pedido con más contexto.

## Mejorar con la nomenclatura: acordeón, pestañas y modal en lugar de «haz que se vea mejor»

Después de la V5 el árbol funciona, y Valeria dice: «Está bien, pero se ve apretado». Es el mismo momento que vivió **Andrea Salas** con sus pedidos vagos en el curso de anatomía. «Haz que se vea mejor» deja que Claude decida; los nombres de las partes dejan que decidas tú.

| En vez de decir… | Pide… |
|---|---|
| «Que se vea mejor» | «Aumenta el relleno de las filas del árbol de 5 a 8 píxeles y la separación entre los dos paneles de 12 a 20 píxeles» |
| «Ponle más información a cada nodo» | «En la barra lateral de detalle, agrega tres pestañas: Resumen, Fórmula y Dueño. Abre en Resumen» |
| «Que se vea la fórmula completa» | «Agrega un botón secundario “Ver fórmula completa” que abra una ventana modal con la fórmula escrita en palabras y con los valores, y que se cierre con Escape» |
| «Que se note lo que falla» | «Pon la insignia “No reconcilia” en el color de advertencia, con un icono y el texto, y un aviso emergente cuando se active el error» |
| «Que no se pierda la gente» | «Si no hay nodo elegido, muestra un estado vacío en la barra lateral con el texto “Elige un nodo del árbol”» |

Son los mismos nombres del [capítulo 5 de «Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html) (ventana modal, aviso emergente) y del capítulo 4 (acordeón, pestañas). El curso trata esos nombres como un lenguaje compartido con la inteligencia artificial (*artificial intelligence*, IA): cuanto más exactos, menos decisiones toma Claude por ti.

### Pruébate

- **¿Por qué se le pide a Claude el árbol «como datos» y no como un dibujo?**
  Respuesta: Porque con los datos (nodo, padre, fórmula y valor) Claude puede abrirlo, recalcularlo y comprobarlo; con un dibujo solo puede repintarlo, y las cifras salen de su imaginación.
- **Valeria pregunta cuánto sube el EBITDA si el material baja 5 %. ¿Qué cifra debe dar el artefacto y qué cuentas la comprueban?**
  Respuesta: US$21,35 M. El material baja de 27,0 a 25,65 M (−1,35 M), el costo de ventas de 60,0 a 58,65 M y el EBITDA sube lo mismo; la hoja de control (unidades × contribución − costos fijos) debe dar igual.
- **Con «Clientes activos +1 %» el artefacto muestra +US$1,00 M. ¿Qué está mal?**
  Respuesta: Olvidó que las unidades también alimentan el material, la producción y la logística. Cada unidad deja US$24,50 (50 − 25,50), así que el efecto correcto es +US$0,49 M.
- **¿Qué significa que un nodo «no reconcilia» y por qué conviene mostrarlo?**
  Respuesta: Que el valor del nodo no coincide con lo que dan sus hijos (la suma, el producto o la resta). Conviene mostrarlo porque avisa de un error en los datos antes de que llegue al EBITDA.
- **Nombra dos señales de que el árbol ya no cabe en un artefacto.**
  Respuesta: Que los datos cambian solos, que muchas personas lo editan, que hay relaciones que son hipótesis y no fórmulas, o que crece a cientos de nodos con historia.

La idea clave: **Un árbol de valor navegable se pide describiendo los nodos y las fórmulas como datos: la pantalla es solo la vista de ese modelo.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **grafo acíclico dirigido** (*directed acyclic graph*, DAG)?
   Pista: busca «DAG qué es grafo acíclico dirigido».
2. ¿Qué es el **orden topológico** y por qué importa para calcular las fórmulas de un modelo en el orden correcto?
   Pista: busca «topological sort explicación».
3. ¿Qué es una **referencia circular** en una hoja de cálculo y qué pasa si un nodo se calcula a partir de sí mismo?
   Pista: busca «referencia circular Excel qué es».
4. ¿Qué diferencia hay entre una **identidad contable** y una **hipótesis** en un modelo financiero?
   Pista: busca «identidad contable frente a supuesto en un modelo».
5. ¿Qué es el **apalancamiento operativo** y por qué un cambio pequeño en las ventas mueve mucho más el EBITDA cuando los costos fijos son altos?
   Pista: busca «apalancamiento operativo qué es».

### Para saber más

- [Ayuda oficial de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación
- [Árboles de valor, capítulo 1: del tablero al árbol](https://aaramirez.github.io/arboles-de-valor/01-del-tablero-al-arbol.html) · curso
- [Árboles de valor, capítulo 3: descomponer sin trampas](https://aaramirez.github.io/arboles-de-valor/03-descomponer-sin-trampas.html) · curso
- [W3C: patrón de árbol de navegación (inglés)](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/) · referencia
- [Anatomía de una página web, capítulo 6: navegar, buscar y filtrar](https://aaramirez.github.io/anatomia-de-una-pagina-web/06-navegar-buscar-y-filtrar.html) · curso
