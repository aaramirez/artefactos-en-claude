---
titulo: "Buenas prácticas: accesibilidad, celular, cálculos verificados y datos protegidos"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Buenas prácticas: accesibilidad, celular, cálculos verificados y datos protegidos

*Tomás Quintero tiene el tablero «Ventas · noviembre 2026» terminado y Valeria Saavedra quiere mostrarlo en el comité. Antes de enviar el enlace, Tomás recorre una lista de ocho casillas: que se lea bien, que quepa en el celular, que las cuentas cierren, que no lleve datos que no deben salir y que diga de cuándo es. Este capítulo es esa lista, con sus pruebas y los pedidos de corrección para cada defecto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html.

**Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo**, le pidió a Claude el tablero de ventas de noviembre. Quedó bien: se ve ordenado, las tarjetas tienen cifras y el gráfico se mueve. **Valeria Saavedra**, la directora financiera, quiere proyectarlo en el comité del lunes. Tomás está a un clic de compartirlo, y esa es justo la hora de frenar: lo que se ve bien en la pantalla del autor suele fallar en la del otro. Este capítulo es el freno ordenado. Los datos del ejemplo son sintéticos, como en todo el curso.

## La lista del piloto: revisar antes de despegar, siempre, aunque parezca perfecto

Un piloto con diez mil horas de vuelo recorre la lista de verificación antes de cada despegue. No lo hace porque dude de su habilidad: lo hace porque el error que lo tumbaría es justo el que ya no ve. Con un **artefacto** (*artifact*, la página o aplicación que Claude construye dentro de la conversación) pasa igual. Quien lo pidió sabe qué quiso decir cada tarjeta y lo lee con esa ayuda; quien lo abre por primera vez, no.

> **Imagínalo así.** La lista del piloto no sirve para encontrar defectos grandes, que se ven solos. Sirve para los chicos que se esconden en lo que **tú** no mirarías: el celular, el teclado, el día 1 del mes, la fila vacía. Se recorre completa, en el mismo orden y todas las veces.

La lista de este curso tiene ocho casillas, y se recorre **antes de pasar de «solo tú» a «invitar» o «cualquiera con el enlace»** (cómo se comparte, en el [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html)). Un artefacto empieza privado, y esa es la mejor hora para revisarlo.

*Diagrama: **La lista del piloto.** Ocho tarjetas en dos filas de cuatro: accesibilidad, celular, cálculos, datos, textos inventados, persona nueva, constancia y permisos, cada una con su pregunta. Abajo, dos caminos: si una casilla falla, se pide la corrección con una frase precisa y se repite la lista completa; si las ocho están marcadas, se comparte.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-diagrama-1))

Conviene saber de antemano que Claude puede ayudar a revisar (la **inteligencia artificial**, IA, también revisa), pero que **no es el único revisor**: puede pasar por alto lo que él mismo escribió. Por eso cada casilla termina en algo que **tú** comprobaste con tus ojos, tu teclado o una cuenta hecha aparte. El laboratorio de abajo es el recorrido completo sobre un tablero de ejemplo con defectos escondidos.

> **Laboratorio interactivo: Lista de revisión**
>
> Un tablero de borrador con diez defectos escondidos y tres partes que están bien. Toca cada parte para ver la prueba que le harías y su evidencia, y decide si es un defecto. Al terminar, el laboratorio te dice cuáles se te pasaron y qué pedido de corrección escribirías.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-lab-1

## Accesibilidad: contraste, tamaño de texto, teclado, foco, etiquetas y no depender solo del color

La **accesibilidad** (*accessibility*) es lograr que lo use también quien ve poco, no distingue ciertos colores (**daltonismo**, *color blindness*), no puede usar el ratón o navega con un **lector de pantalla** (*screen reader*, el programa que lee la página en voz alta). Las pautas de referencia se llaman **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web); las publica el W3C (*World Wide Web Consortium*), el consorcio que define los estándares de la web, y el curso usa la versión WCAG 2.2 ([W3C, 2023](https://www.w3.org/TR/WCAG22/)). El curso hermano [«Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) las explica con calma; aquí van las cinco pruebas que sirven para un artefacto:

1. **Contraste** (*contrast*). Se mide con una **razón de contraste** (*contrast ratio*): cuántas veces más luminoso es el color más claro que el más oscuro, entre 1 a 1 (iguales) y 21 a 1 (negro sobre blanco). WCAG pide **4,5 a 1** para texto normal y **3 a 1** para texto grande (desde unos 24 px, o unos 19 px en negrita) y también para los bordes de los controles y las partes de un gráfico ([criterio 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) y [1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)). En la paleta del curso, el texto oscuro `#1F2421` sobre crema da 14,9 a 1; el gris medio, 4,8 a 1, justo suficiente; el gris claro de moda, 2,2 a 1, que no cumple.
2. **Tamaño**. Texto de cuerpo de al menos 16 px y botones que se puedan tocar: el mínimo de WCAG 2.2 es un área de 24 × 24 px ([criterio 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)), y 44 px es lo cómodo para un dedo.
3. **Teclado** (*keyboard navigation*). Todo lo que se toca con el ratón debe poder alcanzarse con la tecla Tab y activarse con Enter, en un orden que siga la lectura ([criterio 2.1.1](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)).
4. **Foco visible** (*focus indicator*). Cuando algo recibe el foco, debe verse un contorno claro ([criterio 2.4.7](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)). Sin él, quien navega con teclado no sabe dónde está.
5. **Nombre y no solo color**. Un botón de icono necesita un nombre que el lector de pantalla pueda decir ([criterio 4.1.2](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html)), y un estado nunca se comunica solo con el color ([criterio 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)): el semáforo de Tomás dice «En ritmo», «Atrasado» o «En riesgo» con **palabras** además de verde, ámbar y rojo.

*Diagrama: **La razón de contraste de cuatro combinaciones.** Cuatro filas con su muestra de color, su razón y su veredicto: texto oscuro sobre crema (14,9 a 1, cumple), gris medio (4,8 a 1, cumple justo), gris claro (2,2 a 1, no cumple) y blanco sobre mostaza (2,2 a 1, no cumple). Una regla vertical marca los mínimos: 3 a 1 para texto grande, 4,5 a 1 para texto normal y 7 a 1 para el nivel más exigente.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-diagrama-2))

Con las dos primeras pruebas no hace falta fe: se miden. El laboratorio calcula la razón con la fórmula de las pautas y, de paso, muestra cómo se ve el tablero para quien no distingue el rojo o el verde.

> **Laboratorio interactivo: Contraste y color**
>
> Cambia el color del texto y del fondo (o elige una combinación de ejemplo), escoge la pareja de colores del semáforo y mira el tablero con las vistas de daltonismo. La lectura te da la razón de contraste, si cumple el mínimo y qué pedido harías. Activa «Ver en celular» para ver cómo se acomoda.
>
> Los números salen de la fórmula de las pautas WCAG 2.2 (luminancia relativa). Las vistas de daltonismo son aproximaciones matemáticas: sirven para sospechar, no reemplazan la prueba con personas.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-lab-2

Fíjate en lo que muestra el semáforo de verde y rojo: con protanopia (no se percibe bien el rojo), deuteranopia (no se percibe bien el verde) y en escala de grises, el verde y el rojo se parecen tanto que, sin palabras, no se sabe cuál es cuál. Por eso la regla no es «usa otra paleta», sino **«no dependas solo del color»**.

Y el pedido para que Claude haga una primera pasada, que luego tú confirmas, es este:

### Prompt para la IA: Revisión de accesibilidad del tablero

```
Revisa el tablero «Ventas · noviembre 2026» que construiste, sin cambiarlo todavía. Entrégame una tabla con tres columnas (problema, dónde está, cómo lo corregirías) con: 1) pares de color de texto y fondo con contraste menor de 4,5 a 1 (3 a 1 si el texto es grande); 2) controles que no se alcancen con la tecla Tab o que no muestren el foco; 3) estados que dependan solo del color; 4) botones de icono sin nombre. Si algo no lo puedes comprobar por tu cuenta, dilo en una última fila en vez de suponerlo.
```

### Práctica (en el navegador): Mide el contraste y pasa la auditoría del navegador

Vas a revisar la accesibilidad de la página de este capítulo, que es un artefacto de ejemplo en sí misma, sin escribir ni enviar nada.

1. Abre el [verificador de contraste de WebAIM](https://webaim.org/resources/contrastchecker/). Escribe `#6B6F6C` como color del texto y `#FFF8EC` como fondo; anota la razón. Repite con `#A9ADAA` y con blanco (`#FFFFFF`) sobre mostaza (`#E0A526`).
2. Abre la página de este capítulo en Chrome y las herramientas del navegador: F12 en Windows y Linux, Cmd + Opción + I en macOS. Busca la pestaña «Lighthouse» (la auditoría automática de Chrome, que puntúa accesibilidad y otros aspectos; si no aparece, pulsa el signo » al final de la fila de pestañas).
3. Marca solo la categoría «Accessibility», elige «Desktop» y pulsa «Analyze page load».
4. Abre la lista de problemas que reporta y, para cada uno, escribe el pedido de corrección que le harías a Claude, con la fórmula del [capítulo 16 de «Anatomía»](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html).

**Qué observar:** las tres razones del paso 1 (4,8, 2,2 y 2,2 a 1) y cuáles de los problemas de Lighthouse son de contraste, de nombres o de etiquetas. Recuerda que una auditoría automática solo detecta una parte de los problemas: no sabe si el orden del teclado tiene sentido ni si una descripción dice lo correcto.

## En el celular: diseño adaptable, controles táctiles y tablas que no se rompen

Muchos enlaces que se comparten por mensajería se abren **en el celular**, y en un comité, en la pantalla de un proyector. Un tablero con cuatro tarjetas en fila y una tabla de ocho columnas que se ve perfecto en el escritorio, en 390 px de ancho se desborda. El nombre de esta propiedad es **diseño adaptable** (*responsive design*), y [el capítulo 10 de «Anatomía»](https://aaramirez.github.io/anatomia-de-una-pagina-web/10-pagina-adaptable.html) lo explica; aquí importa la **prueba de un minuto**:

1. Abre el artefacto en el navegador del escritorio, abre las herramientas (F12 en Windows y Linux, Cmd + Opción + I en macOS) y activa la [vista de dispositivo](https://developer.chrome.com/docs/devtools/device-mode) con un ancho de 390 px.
2. Busca **desplazamiento horizontal**: si hay que deslizar de lado para ver todo, falla. La pauta de reflujo de WCAG (el [criterio 1.4.10](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)) pide justo eso, que el contenido se acomode sin desplazarse de lado.
3. Toca los controles con el dedo, no con la mirada: botones muy juntos o de 20 px son un error esperando suceder.
4. Revisa las tablas: cuántas columnas son realmente necesarias en una pantalla estrecha.

*Diagrama: **Un tablero, dos anchos.** A la izquierda, el tablero en escritorio: cuatro tarjetas de indicador (*KPI card*, una tarjeta con una cifra clave) en una fila y una tabla de ocho columnas. A la derecha, en celular: las tarjetas pasan a dos filas de dos, la tabla muestra solo las tres columnas clave y las otras cinco quedan detrás de «Ver las otras cinco columnas». Debajo, tres reglas: un solo desplazamiento vertical, controles de 44 px y texto que no se achica.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-diagrama-3))

El pedido de corrección típico no dice «arréglalo para celular». Nombra las partes (como en [«Cómo pedirlo»](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html)):

> «En pantallas de menos de 600 px, muestra las cuatro **tarjetas de indicador** en dos filas de dos, deja en la **tabla** de pedidos solo las columnas Fecha, Región y Ventas con una fila que se despliega para el resto, y asegúrate de que no haya desplazamiento horizontal. No cambies textos ni colores.»

## Verificar los cálculos: casos conocidos, una segunda fuente y los extremos

Este es el defecto más caro porque **no se ve**. Un tablero con un 64,7 % donde debería decir 97,1 % se ve igual de ordenado; solo que le da una mala noticia al comité por una cuenta mal armada. Claude calcula bien casi siempre, pero «casi» no basta para una cifra que alguien va a usar: puede dividir entre los días equivocados, usar la meta de todo el mes donde iba la **meta prorrateada** (*prorated target*: la parte de la meta que corresponde a los días transcurridos) o redondear en el paso equivocado.

Tres pruebas, que son las que ya hizo el [capítulo 6](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) al construir el tablero:

- **Un caso conocido.** Escoges números fáciles, haces la cuenta a mano y comparas. Con el acumulado de US$5,50 M al día 20 de 30 y una meta de US$8,5 M: el **ritmo de ejecución** (*run rate*, la proyección lineal al cierre) es 5,50 ÷ 20 × 30 = **US$8,25 M**; el **ritmo necesario** (lo que hay que vender por día en los días que quedan) es (8,5 − 5,5) ÷ 10 = **US$300 mil por día**; y el avance contra la meta prorrateada, 5,50 ÷ 5,667 = **97,1 %**. Si el artefacto muestra otra cosa, el error está en una fórmula.
- **Una segunda fuente.** La misma cuenta en una hoja de cálculo, que no depende de lo que Claude escribió. Dos caminos distintos que llegan al mismo número valen mucho más que el mismo camino revisado dos veces.
- **Los extremos.** Es donde viven los errores: el día 0 del mes (¿divide entre cero?), una meta vacía, una región sin ventas, el día 30 (¿qué pasa con el ritmo necesario cuando no quedan días?), un solo registro o ninguno. Un buen artefacto muestra un **estado vacío** (*empty state*) con una frase, no un «NaN» (*Not a Number*, «no es un número», lo que sale de dividir 0 entre 0) ni un «Infinity» (infinito, lo que sale de dividir entre cero).

*Diagrama: **Verificar un cálculo.** Tres columnas: caso conocido (5,50 ÷ 20 × 30 = US$8,25 M, que el artefacto debe mostrar exactamente), segunda fuente (la misma cuenta en una hoja de cálculo) y extremos (día 0, meta en cero, región sin ventas, día 30 y un solo registro). Debajo, la advertencia de que Claude puede proponer los casos de prueba, pero la respuesta correcta de cada uno la pones tú con una cuenta aparte.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-diagrama-4))

### Prompt para la IA: Casos de prueba para el tablero

```
Antes de darme por terminado el tablero, escribe una lista de casos de prueba. Para cada tarjeta, dime el valor que debe mostrar con estos datos (acumulado al día 20: US$5,50 M; meta del mes: US$8,5 M; mes de 30 días) y la cuenta que lo produce. Después compara cada valor con lo que muestra el artefacto y dime cuáles no coinciden. Incluye los casos extremos: día 0, meta vacía, una región sin ventas y el día 30. No cambies nada del tablero: solo informa.
```

### Práctica (en el navegador): Rehaz el ritmo de ejecución en una hoja de cálculo

Usa la hoja de cálculo que ya tengas en el navegador (Google Sheets, Excel en la web u otra), con datos del curso y nunca de tu empresa.

1. En la celda A1 escribe 5,5 (acumulado en millones), en A2 escribe 20 (días transcurridos), en A3 escribe 30 (días del mes) y en A4 escribe 8,5 (meta).
2. En B1 calcula el ritmo de ejecución: acumulado dividido entre días transcurridos, por días del mes.
3. En B2 calcula el ritmo necesario por día: (meta menos acumulado) dividido entre los días que quedan. Recuerda que quedan 30 menos 20.
4. En B3 calcula la meta prorrateada (meta por días transcurridos dividido entre 30) y, en B4, el avance (acumulado dividido entre la meta prorrateada).
5. Cambia A2 a 0 y a 30 y mira qué pasa con cada celda.

**Qué observar:** los resultados de los pasos 2 a 4 deben ser 8,25, 0,3 (US$300 mil por día), 5,667 y 97,1 %. En el paso 5, qué celdas dan error o un número absurdo: esos son los extremos que le exigirías al artefacto.

## Datos confidenciales: qué no se pega, cómo anonimizar y qué dice la política de la empresa

Un artefacto se construye conversando, y en esa conversación es muy fácil pegar «solo un ratito» la hoja real de clientes. Las tres zonas de la figura sirven como semáforo: lo que es **de ejemplo** se pega sin problema, lo interno se pega **solo con permiso** y anonimizado, y lo que nunca se pega (contraseñas, documentos de identidad, datos personales, contratos) no se pega ni «para probar».

*Diagrama: **Qué se pega y qué no.** Tres columnas: «Sin problema» (datos de ejemplo claramente falsos, cifras inventadas, nombres ficticios, texto público), «Solo con permiso y anonimizado» (cifras internas ya agregadas, códigos de cliente en vez de nombres) y «Nunca» (contraseñas y claves, documentos de identidad, datos personales de clientes o empleados, contratos y todo lo marcado «confidencial»). Debajo, tres preguntas antes de compartir: quién puede abrirlo, quién puede editarlo y si guarda datos compartidos.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-diagrama-5))

**Anonimizar** (*anonymize*) es quitar o reemplazar lo que identifica a una persona antes de usar los datos: el nombre por un código (C-0412), la dirección por la región, la fecha exacta por el mes. Es más difícil de lo que parece, porque con tres datos sueltos (barrio, edad, profesión) a veces se reconoce a alguien; por eso se pide a Claude que lo haga **antes** de trabajar, y se revisa el resultado. Si dudas, usa datos de ejemplo, que es lo que hace todo este curso.

Qué dice **la política de uso de IA de tu empresa** (qué herramientas están permitidas, qué datos pueden entrar y qué cuenta se usa) es lo que manda sobre cualquier consejo de un curso. Pregúntala antes de empezar, no después. El último capítulo ([«Claude con otras herramientas»](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html)) trata del gobierno.

Hay un riesgo propio de los artefactos: al compartir, el dato **sale**. Cuatro cosas de la ayuda oficial de Anthropic (a diciembre de 2026, y el producto cambia rápido, por eso se enlaza la [fuente](https://support.claude.com/en/articles/9547008-share-artifacts)) que conviene tener presentes:

- Un artefacto **empieza privado**, y «cualquiera con el enlace» significa que lo abre quien reciba el enlace, aunque no sea de tu empresa (en Team y Enterprise, esa opción solo existe si el administrador permite compartir fuera).
- Con **almacenamiento compartido** (*shared storage*, datos que guarda el artefacto y que ven todos sus usuarios), todos los que lo usan ven y modifican los mismos datos. La ayuda advierte que, antes de escribir algo sensible, revises si el artefacto usa almacenamiento compartido y quién puede editarlo (el [capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) lo desarrolla).
- Un **artefacto con IA** (*AI-powered artifact*, el que llama a Claude por dentro) gasta el uso del plan de **cada persona que lo usa**, no del autor: avisa a quien lo reciba.
- Dejar de compartir es volver a «solo tú» o a «solo personas invitadas»; no recupera lo que alguien ya copió o fotografió.

Para el pedido de anonimizar, el prompt de ejemplo:

### Prompt para la IA: Anonimizar antes de trabajar

```
Voy a pegarte una tabla de pedidos de ejemplo. Antes de construir nada, reemplaza el nombre y el correo de cada cliente por un código de la forma C-0001, C-0002..., en el orden en que aparecen, y quita la columna de teléfono. Muéstrame la tabla resultante para que yo la apruebe, y usa solo esa versión en el artefacto. Si ves algún dato que pueda identificar a una persona y que yo no haya mencionado, avísame en vez de dejarlo.
```

## Textos que se inventan: cifras, fuentes y nombres que Claude puede equivocar

Un modelo de lenguaje escribe lo que **suena** correcto, y a veces eso no coincide con lo que **es**. Al construir un tablero rellena huecos para que se vea completo: una tarjeta «Clientes nuevos: 12.480 (+8 %)» cuando nadie le dio esa columna, una nota «Fuente: informe sectorial 2026» de un informe que no existe, un nombre de gerente que se «le ocurrió». Esto se llama **alucinación** (*hallucination*, un dato inventado que se presenta con aplomo) y es el error más difícil de ver, porque la cifra tiene el mismo aspecto que las verdaderas.

Tres hábitos bastan para atraparlo:

1. **Cada cifra debe tener un origen que puedas señalar.** Una columna, una cuenta o un archivo. Lo que no se pueda señalar, se quita o se rotula «de ejemplo».
2. **Desconfía de lo «demasiado completo».** Si pediste cuatro tarjetas y aparecieron seis, las dos extras salieron de la imaginación del modelo.
3. **Las fuentes y los enlaces se abren, uno por uno.** Si Claude cita un informe, una norma o una cifra del mercado, búscala tú en la fuente. Si no la encuentras, no se queda.

### Prompt para la IA: Rastrear cada cifra

```
Para cada cifra, nombre y texto de fuente que aparece en el tablero, dime de qué columna de mis datos o de qué cuenta sale. Marca «SIN FUENTE» toda cifra que no puedas rastrear a los datos que te di y propón quitarla o rotularla como de ejemplo. No agregues datos nuevos ni mercados de referencia que yo no haya pedido.
```

> **En la práctica.** Los equipos de software hacen lo mismo con el código que alguien más escribió: lo someten a una **revisión** (*review*) por otra persona antes de publicarlo y lo prueban con casos que el autor no pensó. Que el autor sea una IA no cambia la regla; solo la hace más necesaria, porque la IA escribe sin cansancio y sin sospechar de sí misma.

## Probar con una persona nueva: la prueba de los cinco minutos

Quien construyó el artefacto no puede probarlo bien: sabe dónde tocar. La **prueba de los cinco minutos** es una forma barata de usar a alguien que no lo vio nunca:

1. Escoge a una persona del área que no participó, por ejemplo **Andrea Salas**, de mercadeo, que no conoce el tablero.
2. Dale **una tarea**, no una explicación: «Averigua si noviembre va en ritmo y cuánto hay que vender por día para llegar a la meta».
3. Cállate y **mira sin ayudar**. Anota dónde se detiene, qué toca primero y qué dice en voz alta.
4. Cuenta si resolvió en cinco minutos y si su respuesta fue la correcta: «Atrasado, 97,1 % de la meta prorrateada, US$300 mil por día».

Con cinco personas se encuentra la mayoría de los problemas de uso, según los estudios de usabilidad de Nielsen Norman Group ([artículo](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/)); con una sola ya aparece lo más grave. Lo que anotes se convierte en pedidos de corrección con las partes de la página por su nombre.

## Dejar constancia: fecha de los datos, versión del artefacto y quién lo revisó

Un tablero compartido sobrevive a la reunión: lo abren de nuevo la semana siguiente, con otros datos y sin que nadie acuerde de qué mes era. La **constancia** (*record*) es una línea fija en el pie que responde tres preguntas: ¿de cuándo son los datos?, ¿qué versión estoy viendo? y ¿quién lo revisó?

*Diagrama: **El pie de constancia.** Arriba, el tablero «Ventas · noviembre 2026» con sus cuatro tarjetas (acumulado, avance, ritmo necesario y ritmo de ejecución). Abajo, un pie con cuatro datos señalados por flechas: fecha de los datos (20-11-2026), versión (3), fuente (el archivo de ventas, en CSV, *Comma-Separated Values*: una tabla en texto plano) y revisor (Valeria Saavedra, 21-11-2026), cada uno con la pregunta que responde.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html#12-diagrama-6))

### Prompt para la IA: Pie de constancia

```
Agrega al pie del tablero una línea de constancia con este formato: «Datos al 20-11-2026 · Versión 3 · Fuente: ventas-noviembre-2026.csv · Revisó: Valeria Saavedra, 21-11-2026». La fecha de los datos debe salir del archivo que te di, no de la fecha de hoy. No cambies nada más del tablero.
```

La **versión** del pie y las versiones que guarda Claude (el [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html)) conviene que coincidan: cada vez que el artefacto cambie de verdad, sube el número y anota qué cambió. El revisor es una persona, no «Claude». Con la constancia, el tablero del 20 de noviembre y el del cierre (US$8,30 M, 97,6 % de la meta) no se confunden.

Para repasar las ocho casillas:

### Pruébate

- **¿Por qué se revisa un artefacto aunque parezca perfecto?**
  Respuesta: Porque el autor lo lee con lo que sabe y no ve los defectos que le salen a otra persona: celular, teclado, extremos y datos que no debían salir. La lista se recorre completa y siempre.
- **Un texto gris da 2,2 a 1 sobre el fondo crema. ¿Cumple? ¿Qué mínimo se necesita?**
  Respuesta: No cumple. El texto normal necesita 4,5 a 1 y el grande 3 a 1; el gris medio del curso (4,8 a 1) sí llega.
- **El tablero muestra US$150 mil por día como ritmo necesario. ¿Cómo sabes que está mal?**
  Respuesta: Con el caso conocido: faltan 3,0 M de la meta y quedan 10 días, así que son 300 mil por día. El artefacto dividió entre los 20 días que ya pasaron.
- **¿Por qué no basta con marcar el estado con el color verde o rojo?**
  Respuesta: Porque quien no distingue esos colores, o mira en escala de grises, no sabe cuál es cuál. Se agrega la palabra: En ritmo, Atrasado o En riesgo.
- **Claude puso una tarjeta «Clientes nuevos» que nadie pidió. ¿Qué haces?**
  Respuesta: La rastreas a una columna de tus datos; si no existe, la quitas. Una cifra sin origen no se queda en un artefacto que otros usarán.
- **¿Para qué sirve el pie de constancia?**
  Respuesta: Para que quien abra el artefacto después sepa de cuándo son los datos, qué versión ve y quién la revisó.

La idea clave: **Un artefacto no se comparte hasta que se revisa: que se use con teclado y celular, que sus cuentas cierren y que no lleve datos que no deben salir.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **luminancia relativa** y por qué la fórmula del contraste la usa en lugar del «brillo» del color?
   Pista: busca «relative luminance WCAG definition».
2. ¿Qué diferencia hay entre **anonimizar** y **seudonimizar** unos datos, y cuál protege más?
   Pista: busca «anonimización vs seudonimización».
3. ¿Qué técnicas reducen las alucinaciones de un modelo, como pedirle que cite el documento del que sale cada dato?
   Pista: busca «grounding LLM reducir alucinaciones».
4. ¿Cuántos tipos de **daltonismo** hay y qué porcentaje de las personas tiene alguno?
   Pista: busca «tipos de daltonismo prevalencia».
5. ¿En qué se diferencia una prueba de usabilidad **moderada** de una **no moderada** y cuándo conviene cada una?
   Pista: busca «moderated vs unmoderated usability testing».

### Para saber más

- [WCAG 2.2: criterio 1.4.3, contraste mínimo (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · referencia
- [WCAG 2.2: criterio 2.5.8, tamaño del objetivo (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) · referencia
- [WebAIM: verificador de contraste (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta
- [Chrome: puntuación de accesibilidad de Lighthouse (inglés)](https://developer.chrome.com/docs/lighthouse/accessibility/scoring) · referencia
- [Ayuda de Anthropic: compartir artefactos (inglés)](https://support.claude.com/en/articles/9547008-share-artifacts) · referencia
- [Nielsen Norman Group: por qué bastan cinco usuarios (inglés)](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) · lectura
