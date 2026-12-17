---
titulo: "Datos para un artefacto: pegados, CSV, Excel y datos que persisten"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos para un artefacto: pegados, CSV, Excel y datos que persisten

*Tomás Quintero, analista de inteligencia de negocios de Alimentos Ejemplo, quiere que el tablero «Ventas · noviembre 2026» deje de mostrar tres filas inventadas y muestre las 90 filas reales del mes. Este capítulo recorre las maneras de darle datos a un artefacto (pegarlos, subir un archivo, incrustarlos, guardarlos y leerlos de otra fuente), qué hacer para que Claude los entienda bien y cómo limpiarlos antes de pedir. Todo con datos sintéticos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html.

**Tomás Quintero** ya sabe pedir un tablero: en los [capítulos 2](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html) y [3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) aprendió a decir para quién es, qué se mueve y cómo se ve, y a mejorarlo con cambios pequeños. Hoy tiene otro problema: el tablero de ejemplo le queda bien con tres filas inventadas, pero el mes tiene **90 filas** (30 días por tres regiones) y no quiere teclearlas: lo que tiene es un archivo **CSV** (*Comma-Separated Values*, valores separados por comas) que sale de su hoja de cálculo. Su pregunta es práctica: ¿cómo le entrega esos datos a Claude, cómo se asegura de que los entendió y qué pasa mañana, cuando entre el día 21?

## El recetario y los ingredientes: la herramienta sirve si trae los datos correctos

Un recetario hermoso no sirve si en la cocina faltan los ingredientes, o si llegaron los equivocados: el pastel sale, pero sale mal. Un **artefacto** (*artifact*: la página interactiva que Claude construye y que se abre junto a la conversación) es igual. Claude puede construir el mejor tablero del mundo y mostrar cifras falsas, porque el artefacto **no sabe** cuánto vendió Alimentos Ejemplo: sabe lo que tú le diste.

> **Imagínalo así.** El artefacto es la receta y los datos son los ingredientes. Una receta perfecta con ingredientes vencidos da un plato perfectamente malo. Antes de pulir colores y botones, mira qué ingredientes entran, de dónde vienen, qué tan frescos están y quién más va a comer ese plato.

Hay cinco caminos para que los datos lleguen a un artefacto. Cada uno responde a una pregunta distinta:

| Camino | La pregunta que responde | Lo bueno | El cuidado |
|---|---|---|---|
| **Pegarlos** en el pedido | ¿Tengo pocas filas a la mano? | Rápido, a la vista | Se pierde si no lo guardas |
| **Subir un archivo** (CSV) | ¿Tengo una tabla grande? | Cabe más | Hay que verificar que se leyó bien |
| **Incrustarlos** en el artefacto | ¿Los datos no cambian? | El artefacto queda autosuficiente | Son una foto: caducan |
| **Persistirlos** (almacenamiento persistente, *persistent storage*: una libreta donde el artefacto anota y de donde lee) | ¿Se escriben datos desde el propio artefacto? | Se conservan entre visitas | Límites y datos sensibles |
| **Leerlos de una fuente** (con un conector, *connector*: un puente entre Claude y otra herramienta) | ¿Los datos viven en otro sistema? | Pueden estar al día | Depende del plan y de cada persona |

*Diagrama: **Cinco caminos para darle datos a un artefacto.** A la izquierda, de dónde salen los datos (una tabla pegada, un CSV, una hoja de cálculo de Excel, un sistema de la empresa). En el centro, el artefacto con una caja interior que dice «datos incrustados». A la derecha, el almacenamiento persistente, personal o compartido. Cada flecha lleva el nombre del camino y una frase corta con su cuidado principal.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html#04-diagrama-1))

Los datos de este capítulo son los de siempre en el curso: las ventas **sintéticas** (inventadas) de noviembre de 2026 de Alimentos Ejemplo, con las columnas `fecha`, `region` y `ventas_usd`.

## Datos pegados en el pedido (*prompt*): tablas pequeñas, JSON y texto

El camino más corto es escribirlos en el propio pedido. Sirve cuando son pocas filas: una tabla de diez filas, una lista de productos, un párrafo con cifras. Claude las lee como cualquier otro texto y las usa para construir el artefacto.

Se pueden pegar de tres formas. Una **tabla** copiada de una hoja de cálculo, que llega como columnas separadas por tabuladores. **Texto con cifras** («las ventas del día 20 fueron 291.000 dólares»). Y **JSON** (*JavaScript Object Notation*, una forma de escribir datos con etiquetas que usan los programas), que verás cuando otra herramienta te entregue los datos ya estructurados:

```
{"fecha": "2026-11-20", "region": "Norte", "ventas_usd": 116400}
```

No necesitas escribir JSON: basta con que sepas reconocerlo y pegarlo tal cual si te lo dan. Un pedido con datos pegados se ve así (una **tarjeta de indicador**, *KPI card*, es el recuadro que muestra una cifra importante con su contexto):

### Prompt para la IA: Tablero con ventas pegadas (pocas filas)

```
Crea un artefacto con una tarjeta de indicador que muestre las ventas acumuladas y una tabla con los datos de abajo. Son ventas sintéticas, de ejemplo, de Alimentos Ejemplo; en el pie de la tabla escribe «Datos de ejemplo». Antes de construir, dime cuántas filas leíste y cuánto suman las ventas. No agregues ni inventes datos que no estén en la lista.

fecha,region,ventas_usd
2026-11-18,Norte,122248
2026-11-18,Centro,106967
2026-11-18,Sur,76405
2026-11-19,Norte,112912
2026-11-19,Centro,98798
2026-11-19,Sur,70570
2026-11-20,Norte,116400
2026-11-20,Centro,101850
2026-11-20,Sur,72750
```

Fíjate en la frase «dime cuántas filas leíste y cuánto suman»: es una **cifra de control**. Tú ya sabes la respuesta (9 filas, US$878.900) y comparas. Si Claude responde otra cosa, el problema está en los datos o en la lectura, no en el color del tablero. Esa costumbre vale para todo el capítulo.

Pegar tiene un límite natural: a partir de unas cuantas decenas de filas, el pedido se vuelve incómodo de leer y de corregir, y los datos quedan enterrados en la conversación. Para eso existe el siguiente camino.

## Archivos CSV y Excel: subirlos, pedir que Claude los lea y verificar que los entendió bien

Un **CSV** es un archivo de texto donde cada línea es una fila y las columnas se separan con comas. Es el idioma común de las tablas: cualquier hoja de cálculo lo exporta y cualquier programa lo lee. La primera línea trae los nombres de las columnas. Esto es lo que verás si abres el archivo de Tomás con un editor de texto:

*Diagrama: **Un CSV por dentro y como tabla.** A la izquierda, el archivo tal como se ve en un editor de texto: la primera línea con `fecha,region,ventas_usd` y cuatro filas de datos separadas por comas. A la derecha, la misma información como tabla de tres columnas y cuatro filas. Unas flechas unen cada coma con la línea que separa las columnas. Debajo, una nota: una celda con una coma adentro, como «Santiago, Chile», va entre comillas.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html#04-diagrama-2))

Según la [ayuda oficial de Anthropic](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) (leída el 16 de diciembre de 2026), se pueden subir imágenes, PDF y hojas de cálculo guardadas como CSV. Por eso, si tu información está en **Excel**, el paso previo es guardarla como CSV: en Excel, «Guardar como» y el tipo «CSV». Dos advertencias de oficio:

- Un CSV guarda **una sola hoja** y solo los valores: se pierden las fórmulas, los colores y las demás hojas. Si tu libro tiene tres hojas, guarda una por archivo.
- Según la configuración regional de tu computador, Excel puede separar las columnas con **punto y coma** en lugar de coma. Ábrelo con un editor de texto antes de subirlo y mira cómo quedó.

Subirlo es solo la mitad del trabajo. La otra mitad es **comprobar que Claude entendió el archivo**, y se hace con un pedido corto, antes de construir nada:

### Prompt para la IA: Verificar el CSV antes de construir

```
Te subí el archivo ventas-noviembre-2026.csv. Son datos sintéticos de ejemplo. Todavía no construyas nada. Respóndeme en una lista corta: cuántas filas de datos tiene, cuáles son las columnas y de qué tipo es cada una (fecha, texto o número), cuál es la primera y la última fecha, cuánto suman las ventas por región y en total, y qué filas o valores te parecen raros (vacíos, fechas con otro formato, regiones escritas de dos maneras). Espera mi confirmación para construir el artefacto.
```

Si el archivo está limpio, la respuesta correcta es esta: 90 filas, tres columnas, del 1 al 30 de noviembre de 2026, Norte US$3.320.000, Centro US$2.905.000, Sur US$2.075.000 y un total de **US$8.300.000**. Es la misma cifra con la que cerró el mes en el [capítulo 1](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html), y por eso sirve de control. Si Claude dice 89 filas o 8,29 millones, algo se leyó mal y ahora mismo es barato arreglarlo.

### Práctica (en el navegador): Revisa un CSV público antes de pensar en pegarlo

Vas a abrir un CSV público pequeño en la hoja de cálculo que ya tengas (Excel, LibreOffice Calc o Numbers; también sirve una hoja en el navegador si ya tienes cuenta) y a revisarlo como lo haría Claude. No necesitas registrarte en nada ni subir el archivo a ninguna parte.

1. Abre [esta lista pública de empresas](https://raw.githubusercontent.com/datasets/s-and-p-500-companies/main/data/constituents.csv). Es un CSV con unas 500 filas. Guárdalo en tu computador (Ctrl + S, o Cmd + S en macOS) con la extensión `.csv` y ábrelo con tu hoja de cálculo.
2. Cuenta las filas de datos (sin el encabezado) y anota el nombre de cada columna.
3. Elige tres columnas y escribe, al lado, de qué **tipo** es cada una: texto, número o fecha.
4. Busca la columna «Headquarters Location». Algunas celdas traen una coma adentro, como «Saint Paul, Minnesota». Mira cómo las trató tu hoja de cálculo.
5. Busca la columna «Founded». ¿Todas las celdas son un año o hay otras cosas?
6. Para cada hallazgo, escribe una frase como la que le darías a Claude: «la columna X trae…, trátala como…».

**Qué observar:** cuántos problemas habrías tenido que explicarle a Claude (una columna que mezcla años con texto, celdas con comas dentro, tipos que no son los que parecen). La lista puede haber cambiado desde que se escribió este capítulo; lo que importa es el hábito de mirar antes de pegar.

## Datos de ejemplo contra datos reales: ventas sintéticas de Alimentos Ejemplo para probar sin exponer nada

Antes de darle a un artefacto los datos verdaderos, dale unos de ejemplo. Hay dos razones. La primera es de **calidad**: con datos cuyo resultado ya conoces (las ventas del mes suman 8,3 millones) detectas rápido si el tablero calcula mal. La segunda es de **cuidado**: un artefacto de prueba pasa por varias manos, se comparte, se copia y se ajusta, y es mejor que en ese camino no viaje ninguna cifra que no deba salir.

Una prueba segura tiene tres reglas:

- **Datos sintéticos**, inventados pero realistas: mismas columnas, mismos formatos, mismos defectos que tendrían los verdaderos.
- **Un rótulo visible** en el propio artefacto: «Datos de ejemplo, no son cifras reales». Así nadie confunde la prueba con la producción cuando alguien le reenvíe el enlace.
- **Nada confidencial en el pedido**: ni nombres de clientes, ni precios acordados, ni datos personales. Si el área de seguridad de tu empresa tiene una política sobre qué puede subirse a herramientas externas, esa política manda sobre este capítulo.

Cuando el tablero de prueba funciona, recién entonces decides, con el criterio de tu empresa, si el uso real pasa por un artefacto, por una herramienta de la empresa o por ninguna de las dos. El curso no te da esa respuesta porque depende de tu organización; el [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) tiene la lista de revisión para antes de compartir.

## Datos incrustados en el código: ventajas, caducidad y el riesgo de olvidar que son una foto

Cuando pegas o subes datos y le pides a Claude que construya el artefacto, lo normal es que Claude los **incruste**: los escribe adentro del artefacto, como parte de su propio contenido. Es lo más simple y tiene ventajas reales: el artefacto es autosuficiente (no depende de ningún archivo), abre rápido y se comparte sin acompañar nada más.

El riesgo es que los datos incrustados son una **foto** (*snapshot*): el estado de las cosas el día que se tomó. Si el artefacto dice «Acumulado: US$5,50 M» y lo abres una semana después, seguirá diciendo 5,50 millones aunque ya vayas en 7. Nada se rompe, nada avisa, y la cifra vieja se ve igual de segura que una nueva. Es un error frecuente de los tableros hechos con inteligencia artificial (IA, *artificial intelligence*), y se evita con una costumbre: **toda foto lleva su fecha a la vista**.

### Prompt para la IA: Incrustar los datos con su fecha

```
Incrusta los datos del CSV en el artefacto y arriba del tablero, en letra pequeña y gris, escribe «Datos al 20 de noviembre de 2026 · ejemplo sintético». Si algún día los datos cambian, esa línea debe cambiar con ellos. No agregues nada más.
```

*Diagrama: **Foto o película.** Tres columnas con la misma línea de tiempo (días 20, 21 y 22). En la primera, los datos incrustados: el tablero sigue diciendo «Datos al 20 de noviembre» aunque pasen los días, con un candado de «foto». En la segunda, datos guardados por el propio artefacto: se actualizan cuando alguien escribe el día nuevo. En la tercera, datos leídos de otra fuente: se actualizan cada vez que alguien abre el artefacto. Debajo de cada columna, quién tiene que hacer algo para que el dato llegue.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html#04-diagrama-3))

El siguiente laboratorio lo muestra con el tablero de Tomás.

> **Laboratorio interactivo: Foto o película**
>
> Mueve el día de hoy entre el 21 y el 30 de noviembre y mira tres versiones del mismo tablero: una con los datos incrustados, otra con los datos guardados por el propio artefacto y otra que los lee de otra fuente. Pulsa los dos botones de actualización y observa cuál de las tres se queda con la foto vieja y cuál no, y cómo cambia el aviso de antigüedad.
>
> Las ventas son sintéticas. «Conector» es un ejemplo de una fuente que alguien mantiene al día: requiere un plan que lo incluya y que la persona que abre el artefacto tenga el conector activo.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html#04-lab-2

## Datos que persisten: almacenamiento personal (cada quien ve lo suyo) y compartido (todos ven lo mismo)

Un artefacto, por sí solo, **olvida**: lo que alguien escribe en un campo o lo que marca en una casilla desaparece al recargar la página. Para que algo se conserve entre una visita y otra, Claude puede darle al artefacto **almacenamiento persistente**, la libreta que ya viste en la tabla del comienzo. Según la ayuda de Anthropic, está disponible en los planes Pro, Max, Ultra, Team y Enterprise, y tiene dos formas:

- **Personal**: las entradas de cada persona se guardan aparte. Valeria y Andrea abren el mismo artefacto y cada una ve sus propias anotaciones.
- **Compartido**: todos ven y trabajan con los mismos datos. Si Tomás agrega la venta del día 21, Valeria la ve al abrirlo.

*Diagrama: **Almacenamiento personal y compartido.** Arriba, el mismo artefacto abierto por tres personas: Tomás, Valeria y Andrea. A la izquierda, almacenamiento personal: tres libretas separadas, cada una con las notas de su dueña o dueño. A la derecha, almacenamiento compartido: una sola libreta en el centro, con flechas de las tres personas que escriben y leen en ella. Debajo, los límites por defecto: 100 MB y 25.000 registros por artefacto, lo que llegue primero.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html#04-diagrama-4))

Los **límites** por defecto, también según la ayuda de Anthropic, son 100 MB y 25.000 registros por artefacto (lo que se alcance primero). Los archivos subidos tienen su propio tope: hasta 20 MB cada uno (2 MB si es SVG, *Scalable Vector Graphics*: un formato de imágenes dibujadas con trazos y no con puntos), hasta 5.000 archivos y 1 GB en total. Para una encuesta de 120 respuestas sobra; para guardar un millón de pedidos, no alcanza, y ahí el camino es otro (el [capítulo 5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html) vuelve sobre los límites).

### Prompt para la IA: Pedir almacenamiento compartido

```
Agrega al tablero un campo «Venta del día» y un botón «Guardar venta del día». Usa almacenamiento persistente compartido para que todas las personas que abran el artefacto vean la misma tabla. Al guardar, muestra el aviso emergente «Venta guardada» y la fecha en que se guardó. Dime qué datos quedan guardados y quién puede editarlos.
```

Hay un cuidado que la ayuda de Anthropic pone por escrito y que se repite aquí: **antes de escribir algo sensible, revisa si el artefacto usa almacenamiento compartido y quién puede editarlo**. Un campo «Comentarios» en un artefacto compartido es una pizarra que todos ven. Y como un artefacto empieza privado y se comparte después (capítulo 3), alguien que recibe el enlace puede encontrar anotaciones que no esperaba. La regla de la casa: en los artefactos compartidos solo se guarda lo que estarías dispuesto a decir en voz alta en la reunión.

Un detalle más sobre los artefactos clásicos publicados desde el chat: la ayuda de Anthropic advierte que, si dejas de publicar uno, sus datos guardados se borran. Los datos persistentes son una comodidad, no un archivo: lo importante, guárdalo también en tu hoja de cálculo.

## Datos que se actualizan: de pegar el CSV de cada mes a leerlos con los conectores de cada persona

Los datos cambian: mañana habrá un día más. Hay tres formas de mantener un artefacto al día, de la más manual a la más automática:

1. **Pedir una versión nueva con el CSV nuevo.** Es la más simple: subes el archivo de diciembre y pides que se cambien solo los datos. Cada actualización es una versión nueva (capítulo 3), con su fecha.
2. **Cargarlos desde el propio artefacto**, con almacenamiento persistente: el artefacto tiene un botón «Cargar un archivo» o un campo para el día nuevo, y alguien lo usa.
3. **Leerlos de la fuente con un conector**: un puente entre Claude y otra herramienta donde viven los datos. Según la ayuda, un artefacto puede leer datos por los conectores de **quien lo abre** (desde el plan Pro), la llamada la hace claude.ai y cada persona usa sus propios conectores. Es decir, dos personas que abren el mismo tablero ven lo que **cada una** tiene permiso de ver.

### Prompt para la IA: Actualizar el tablero con el mes nuevo

```
Te subí el archivo ventas-diciembre-2026.csv, con el mismo formato de columnas que el de noviembre (datos sintéticos). Haz una versión nueva del tablero con estos datos: cambia solo los datos, la meta del mes y la línea «Datos al…». Antes de cambiar nada, dime cuántas filas tiene el archivo nuevo y cuánto suman las ventas.
```

Esa última opción suena a lo ideal y tiene sus condiciones: hace falta un plan que la incluya, que exista un conector para la fuente, que cada persona lo tenga activo y que su administrador lo permita. Lo que un artefacto puede o no puede pedirle a otros sistemas lo trata el [capítulo 5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html); aquí basta con una idea: **un conector evita la foto, pero depende de quién abre el artefacto**.

## Limpiar antes de pedir: fechas, decimales, categorías duplicadas y celdas vacías

La mayoría de los problemas con datos no son de Claude: ya vienen en el archivo. Cuatro defectos aparecen una y otra vez, y los cuatro cambian las cuentas sin dar ningún aviso:

| Defecto | Cómo se ve | Qué le hace al tablero |
|---|---|---|
| **Fechas mezcladas** | `20/11/2026` y `2026-11-20` | El día 20 se cuenta como dos días distintos, o se lee como mes 20 y falla |
| **Comas decimales** | `101.850,00` (punto de miles, coma decimal) | Se lee como 101,85: la cifra queda mil veces menor |
| **Filas vacías** | Una línea solo con comas | Cuenta como un día sin ventas y baja el promedio |
| **Categorías duplicadas** | `Centro` y `centro` | Aparece una cuarta región que no existe |

Este es un trozo del archivo de Tomás con los cuatro defectos juntos:

```
fecha,region,ventas_usd
2026-11-19,Norte,112912
20/11/2026,Norte,116400
2026-11-20,centro,"101.850,00"
2026-11-20,Sur,72750
,,
```

*Diagrama: **Antes y después de limpiar.** A la izquierda, cinco filas del archivo con cada defecto marcado con su número: la fecha con otro formato (1), el valor con punto de miles y coma decimal (2), la fila vacía (3) y la región en minúscula (4). A la derecha, las mismas filas limpias, con todas las fechas en año-mes-día, las regiones con la inicial en mayúscula, los números sin separadores y la fila vacía eliminada. En medio, una flecha rotulada «limpiar» y un contador: 5 líneas, 4 defectos, 4 arreglos.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html#04-diagrama-5))

Hay dos maneras de limpiar, y las dos son válidas. Una es **arreglar el archivo tú mismo** en la hoja de cálculo antes de subirlo (la más segura, porque ves lo que cambias). La otra es **pedirle a Claude que limpie**, con una condición: que te diga qué cambió.

### Prompt para la IA: Limpiar con registro de cambios

```
Antes de construir el tablero, limpia el archivo: convierte todas las fechas al formato año-mes-día (2026-11-20), escribe las regiones con la inicial en mayúscula (Norte, Centro, Sur), convierte los números a números sin puntos de miles y con punto decimal, y descarta las filas vacías. No borres ni modifiques nada más. Al terminar, dame la lista de cada fila que cambiaste, con el valor antes y después, y confirma que el total sigue siendo el mismo que me diste.
```

La última frase es la importante: una limpieza sin **registro de cambios** es una caja negra. Con la lista en la mano revisas en dos minutos qué tocó Claude, y con la cifra de control confirmas que no se perdió ni se inventó nada.

> **Laboratorio interactivo: Del Excel al tablero**
>
> El archivo de Tomás trae cuatro defectos a propósito (datos sintéticos de los días 18 a 20). Sin arreglar nada, mira cómo el tablero lee mal las fechas, los decimales, las filas vacías y las regiones. Luego marca una limpieza a la vez y mira cómo vuelve cada cifra a su valor correcto, hasta llegar a las US$878.900 de control.
>
> La lectura ingenua es la de un programa que no sabe de formatos regionales: toma el texto tal como viene. Por eso los defectos pasan sin aviso.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html#04-lab-1

> **En la práctica.** La **cifra de control** (*control total*) es una costumbre vieja de contabilidad y de sistemas: al pasar datos de un lugar a otro, se anota un total antes y se compara después. Con un artefacto basta con tres: cuántas filas, cuánto suman las ventas y cuál es la última fecha. Si las tres coinciden con tu hoja de cálculo, lo más probable es que Claude haya leído bien. Si alguna no coincide, lo útil es preguntarle **qué filas** leyó distinto, no pedirle que lo intente de nuevo.

### Pruébate

- **Tomás tiene 90 filas de ventas. ¿Por qué no las pega en el pedido?**
  Respuesta: Porque pegar sirve para pocas filas. Con una tabla grande, el pedido se vuelve difícil de leer y de corregir; conviene guardar el archivo como CSV y subirlo.
- **Claude responde que el CSV tiene 89 filas y que las ventas suman US$8,29 millones. ¿Qué haces?**
  Respuesta: Comparas con tu cifra de control (90 filas, US$8,3 millones) y le preguntas qué filas leyó distinto. No construyes nada hasta que coincidan.
- **Un tablero con datos incrustados dice «Datos al 20 de noviembre». Hoy es 27. ¿Qué hay de malo?**
  Respuesta: Nada se rompió, pero los datos son una foto: faltan siete días. Por eso toda foto lleva su fecha a la vista y se pide una versión nueva cuando cambian.
- **¿En qué se diferencian el almacenamiento personal y el compartido?**
  Respuesta: En el personal las entradas de cada persona se guardan aparte; en el compartido todos ven y trabajan con los mismos datos. Por eso, antes de escribir algo sensible, se revisa cuál es y quién puede editar.
- **El valor «101.850,00» aparece en una celda de ventas. ¿Qué riesgo corre el tablero?**
  Respuesta: Que lo lea como 101,85 (punto como decimal) y la cifra quede mil veces menor, sin ningún aviso.

La idea clave: **Un artefacto vale lo que valen sus datos: se pegan limpios, se prueban primero con datos de ejemplo y se sabe cuándo son una foto.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **codificación UTF-8** de un archivo y por qué a veces las tildes y la «ñ» salen como símbolos raros al abrir un CSV?
   Pista: busca «CSV tildes caracteres raros UTF-8 BOM».
2. ¿Qué es la norma **ISO 8601**, quién la publica y qué más define además de la fecha (por ejemplo, horas y semanas)?
   Pista: busca «ISO 8601 quién publica la norma fecha y hora».
3. ¿Qué es la **anonimización** de datos y en qué se diferencia de la seudonimización?
   Pista: busca «anonimización vs seudonimización datos personales».
4. ¿Qué son los **datos en formato ancho y largo** (*wide* y *long*) y por qué una tabla con un mes por columna es más difícil para un tablero?
   Pista: busca «tidy data formato largo ancho».
5. ¿Qué es la **ventana de contexto** de un modelo de lenguaje y qué le pasa a un archivo muy grande que no cabe?
   Pista: busca «context window LLM archivos grandes».

### Para saber más

- [Qué son los artefactos y cómo usarlos: ayuda oficial de Anthropic (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación del producto
- [RFC 4180: el formato CSV (inglés)](https://www.rfc-editor.org/rfc/rfc4180) · referencia
- [W3C: fechas y horas en formato año-mes-día (inglés)](https://www.w3.org/TR/NOTE-datetime) · referencia
- [Guardar un libro de Excel en otro formato (Microsoft)](https://support.microsoft.com/en-us/office/save-a-workbook-in-another-file-format-6a16c862-4a36-48f9-a300-c2ca0065286e) · guía
