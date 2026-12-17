---
titulo: "Del artefacto al producto: repositorio, GitHub Pages y herramientas del equipo"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del artefacto al producto: repositorio, GitHub Pages y herramientas del equipo

*El tablero de ventas de Tomás Quintero nació como una conversación con Claude y hoy lo miran cuarenta personas cada lunes. Un artefacto sirve para probar una idea; cuando muchos dependen de él, hace falta un dueño, un historial y un lugar donde vivir. Este capítulo muestra los peldaños, las señales de que ya toca subir uno, y qué cambia (y quién responde) en cada uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html.

El tablero «Ventas · noviembre 2026» que **Tomás Quintero** pidió en el [capítulo 6](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) pasó la lista de revisión del [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) y **Valeria Saavedra** lo mostró en el comité. Ahora el área comercial lo pide cada lunes, las regiones quieren sus propios filtros y alguien pregunta: «¿esto quién lo arregla si Tomás se va de vacaciones?». Es una buena pregunta, y es la que separa un **artefacto** (*artifact*, la página que Claude construye en la conversación) de un producto.

## Del cuaderno de notas al libro publicado: el mismo contenido, otro nivel de responsabilidad

Un cuaderno de notas lo escribes para ti: si tiene un tachón, nadie se entera. Un libro publicado tiene editor, número de edición, fe de erratas y alguien que contesta si hay un error. El texto puede ser casi el mismo; lo que cambia es **quién responde por él**.

> **Imagínalo así.** Un artefacto es el cuaderno de notas; un producto es el libro publicado. Escribir en el cuaderno es gratis y rápido, y por eso sirve para probar ideas. Publicar un libro cuesta: edición, versión, corrección de erratas, quién lo reimprime. No todo cuaderno merece ser libro, pero el que muchos van a leer, sí.

Un **producto** (*product*), en este curso, es una herramienta que otras personas usan para trabajar y que alguien se compromete a mantener. Llegar ahí no es automático ni siempre conveniente: es una decisión con costo, y hay cuatro peldaños.

*Diagrama: **Los cuatro peldaños.** Cuatro bloques que suben en altura de izquierda a derecha: la conversación (la usas tú), el artefacto compartido en Claude (tu equipo, con enlace o invitación), el repositorio con página publicada (mucha gente, con historial y página en GitHub Pages) y la herramienta del equipo (toda la empresa, con dueño, permisos y soporte). Una flecha inferior recuerda que cada peldaño suma usuarios y también responsabilidades.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-diagrama-1))

## Las señales de que ya no basta: más de una persona lo usa, los datos cambian, hay que guardar y hay que cuidarlo

Cuatro señales dicen que el peldaño actual se quedó corto:

1. **Más de una persona depende de él.** Si el comité lo abre cada lunes para decidir, un error ya no es una molestia personal.
2. **Los datos cambian.** Un artefacto no se actualiza solo: alguien tiene que pegar el archivo nuevo o volver a pedir. Si eso es semanal o diario, es trabajo manual que se olvida.
3. **Hay que guardar.** Si varias personas escriben (comentarios, respuestas, ajustes), alguien debe asegurarse de que queden y de que no se pisen. Lo que Claude permite guardar tiene [límites y reglas](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html), y no es una base de datos de empresa.
4. **Hay que cuidarlo.** Los formatos cambian, los datos de origen se mueven, la dirección se rompe. Alguien debe notarlo y arreglarlo.

*Diagrama: **Cuatro señales.** Cuatro tarjetas con casilla: «Más de una persona depende de él» (el comité de ventas lo mira cada lunes), «Los datos cambian» (cada día llegan ventas nuevas), «Hay que guardar» (alguien escribe un comentario y debe quedar) y «Hay que cuidarlo» (si Tomás se va, ¿quién lo arregla?). Abajo, la regla: con 0 o 1 casillas, quédate; con 2 o más, sube un peldaño.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-diagrama-2))

Con esas señales y la sensibilidad de los datos se puede hacer un mapa. El laboratorio lo arma con cinco preguntas sobre **tu** artefacto:

> **Laboratorio interactivo: El árbol de decisión**
>
> Responde cinco preguntas (quién lo usa, cómo llegan los datos, cuánto cambia, qué tan sensibles son y quién lo mantiene) y mira el camino recomendado, con las razones y las advertencias. Cambia una respuesta a la vez para ver qué hace saltar de peldaño.
>
> Es una regla de decisión simple para pensar, no una norma: cada empresa tiene sus propias políticas. Cambia una respuesta a la vez y mira qué hace saltar al camino recomendado.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-lab-1

## El repositorio de código y el control de versiones con Git: guardar la historia del artefacto

Un **repositorio** (*repository*) es una carpeta de archivos con memoria: cada cambio que se guarda queda registrado, con quién lo hizo, cuándo y por qué. La memoria la lleva **Git**, un sistema de **control de versiones** (*version control*) que usa casi todo el software del mundo. **GitHub** es un servicio web donde se alojan repositorios de Git y se trabaja en equipo sobre ellos ([qué es un repositorio](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories), [qué es Git](https://docs.github.com/en/get-started/using-git/about-git)).

Las versiones que Claude guarda en la conversación sirven para volver atrás mientras construyes ([capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html)). El historial de Git sirve para otra cosa: **responder por el artefacto** cuando lo usan muchos. Cada versión lleva un mensaje («corrige la meta prorrateada»), así que meses después se entiende por qué cambió una cifra.

*Diagrama: **El historial de un repositorio.** Una línea de tiempo con cuatro versiones del tablero: la 1 (20 de noviembre, primer tablero con cuatro tarjetas), la 2 (21 de noviembre, agrega el ritmo necesario), la 3 (21 de noviembre, corrige la meta prorrateada) y la 4 (1 de diciembre, cierre de noviembre con US$8,30 M). Cada una guarda autor, fecha y mensaje. Una flecha punteada muestra que volver a la versión 2 es un solo paso.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-diagrama-3))

El artefacto del chat tiene un aspecto cómodo: en los artefactos clásicos, los controles de arriba del panel permiten **ver el código, copiarlo o descargarlo** (la [ayuda de Anthropic](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) lo describe y, como el producto cambia rápido, conviene mirarla). Eso es lo que pasa a un repositorio: **un archivo**, que es la página entera. Y para quien no programa hay una vía más corta: Claude Code, de la que trata el [capítulo 14](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html), también publica artefactos ([documentación](https://code.claude.com/docs/en/artifacts)).

### Práctica (en el navegador): Mira un repositorio público y su historial

Vas a mirar, sin crear cuenta, cómo es un repositorio con una página dentro.

1. Abre el [repositorio público de este curso](https://github.com/aaramirez/artefactos-en-claude) en GitHub. Verás una lista de archivos.
2. Busca el archivo de la página de inicio (se llama `index.html`) y el de este capítulo (`13-del-artefacto-al-producto.html`).
3. Abre el historial de cambios: pulsa el enlace con el número de «commits» (cada uno es una versión guardada) que aparece arriba a la derecha de la lista de archivos.
4. Pulsa uno de los cambios más recientes: verás en rojo lo que salió y en verde lo que entró.
5. Si quieres comparar, abre el [repositorio público del curso «Anatomía de una página web»](https://github.com/aaramirez/anatomia-de-una-pagina-web) y repite.

**Qué observar:** qué archivo es la página, qué cambió en cada versión y quién lo hizo, y qué dice el mensaje de cada cambio (si el mensaje te ayuda a entender el porqué). Fíjate en que no hay nada de datos personales: los repositorios públicos los ve cualquiera.

## GitHub Pages y otros alojamientos estáticos: publicar una página sin servidor

Una página **estática** (*static*) es la que se entrega tal cual está: no hay un programa que la arme para cada visitante. Un artefacto es así: una página con sus archivos. Por eso se puede **publicar** en un servicio que solo sabe entregar archivos. **GitHub Pages** es uno de esos: toma los archivos de un repositorio y los sirve en una dirección web, gratis o a bajo costo, sin que montes un servidor ([documentación](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)). En la configuración del repositorio hay una sección «Pages» donde se activa, y la [guía oficial](https://docs.github.com/es/pages/getting-started-with-github-pages/creating-a-github-pages-site) tiene los pasos.

Lo que aprendiste del artefacto en Claude se aplica con una diferencia: **quién lo ve cambia**. En Claude, un artefacto nace privado y tú decides el alcance; una página publicada en una dirección pública es, en la práctica, **pública**. Quien tenga la dirección la abre. No se pone ahí nada que no pueda ver cualquiera: ni cifras internas, ni nombres de clientes, y por eso la lista del capítulo 12 llega antes de publicar.

También cambia lo que funciona. Lo que depende del entorno de Claude (el **almacenamiento persistente** (*persistent storage*, datos que el artefacto conserva entre visitas), los **artefactos con IA** (*AI-powered artifacts*, los que llaman a Claude por dentro), los **conectores** (*connectors*, los enlaces de Claude con otras aplicaciones)) es probable que no funcione fuera de él, porque lo provee la plataforma. Es una pregunta para hacerle a Claude antes de mudarse:

### Prompt para la IA: Qué cambia si lo publico fuera de Claude

```
Quiero publicar este tablero como una página estática en un servicio de alojamiento. Explícame, sin tecnicismos: 1) qué archivo es la página y qué otros archivos necesita; 2) qué partes del tablero dependen de que corra dentro de Claude (almacenamiento guardado, llamadas a Claude, conectores) y dejarían de funcionar; 3) qué datos quedarían visibles para cualquiera que abra la dirección; 4) qué tendría que cambiar para que funcione sin Claude. No cambies nada todavía.
```

> **Laboratorio interactivo: Línea de tiempo de un artefacto**
>
> Avanza por las cuatro etapas (conversación, artefacto compartido, repositorio con página y herramienta del equipo) y mira cómo cambian el dueño, las versiones, quién lo ve, los datos, qué pasa si falla y el costo del cuidado. Con el selector «¿Qué pasa si…?» ves cómo se resuelve un imprevisto en cada etapa.
>
> La barra de arriba muestra, a modo de ilustración, cuánto cuidado pide cada etapa: crece porque cada peldaño suma cosas que alguien debe atender.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-lab-2

## Cuando hace falta un servidor: datos de usuarios, autenticación, bases de datos y permisos

Una página estática tiene un límite que importa. La [documentación de artefactos en Claude Code](https://code.claude.com/docs/en/artifacts) lo dice sin rodeos para los artefactos: es una página estática, **sin servidor propio, sin varias rutas y sin autenticar por sí misma a quien la abre**. Por eso no se puede, con una página estática sola:

- **Saber quién eres.** Pedir usuario y clave, o decidir que el gerente ve cosas que el analista no. Eso exige un **servidor** (*server*): un programa que corre siempre, recibe la petición, verifica quién la hace y responde.
- **Guardar lo que escribe cada persona** en una **base de datos** (*database*) de la empresa, con respaldo y control de quién lo cambia.
- **Aplicar permisos por rol** y dejar un registro de quién hizo qué.

*Diagrama: **Página estática frente a servidor.** A la izquierda, la página estática: el navegador pide archivos y los recibe tal cual, sin saber quién eres ni guardar nada; ejemplo, GitHub Pages. A la derecha, una aplicación con servidor: el navegador habla con un servidor que verifica quién eres y consulta una base de datos; pide usuario y clave y guarda lo que escriben. Debajo, lo que cada una no puede y lo que sí puede.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-diagrama-4))

Un servidor no es «mejor»: **cuesta más** (se contrata, se actualiza, se vigila, se protege de ataques) y exige un equipo que lo cuide. Por eso la primera pregunta es si de verdad se necesita. Muchos artefactos de este curso no lo necesitan; el tablero con datos que salen de otro sistema, con permisos por región y con respuestas guardadas, sí.

## Herramientas del mercado que cubren el hueco: BI, formularios, hojas con automatización y plataformas sin código

Hay una salida intermedia entre «un artefacto» y «montar un servidor»: **herramientas del mercado que ya traen el servidor, las cuentas y los permisos**. Se usan como ejemplos públicos, no como recomendaciones:

- **Herramientas de BI** (*Business Intelligence*, inteligencia de negocios), como Power BI, Tableau o Looker Studio: tableros con datos que se actualizan solos y permisos por persona.
- **Formularios**, como Google Forms o Microsoft Forms: para una encuesta, ya guardan las respuestas en una hoja (lo que el [capítulo 10](https://aaramirez.github.io/artefactos-en-claude/10-formularios-y-encuestas.html) hace con un artefacto, aquí lo trae hecho la herramienta).
- **Hojas con automatización**, como Google Sheets o Excel con flujos (por ejemplo, Power Automate): para lo que es una cuenta con tareas que se repiten.
- **Plataformas sin código** (*no-code*), como Airtable: aplicaciones internas con cuentas y bases de datos, armadas sin programar.

*Diagrama: **El hueco y la herramienta.** Cuatro filas de dos bloques unidos por una flecha: el hueco (tableros con permisos y datos que se actualizan solos; formularios y encuestas con respuestas guardadas; hojas con tareas que corren solas; aplicaciones internas con cuentas y bases de datos) y el tipo de herramienta que lo cubre, con ejemplos públicos: herramientas de BI, formularios, hojas con automatización y plataformas sin código.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-diagrama-5))

El artefacto sigue siendo útil en esos casos: sirve de **prototipo**. Tomás puede construir primero el tablero con Claude, ver qué le sirve al comité y llevar esa experiencia a la herramienta de BI que la empresa ya paga. Lo que cuesta caro no es construir, es **equivocarse de lo que se pedía**, y el prototipo es la forma más barata de descubrirlo. Quién decide qué herramienta adopta la empresa suele ser sistemas o gobierno de datos: consulta antes de llevar nada nuevo. Dos cursos de la biblioteca van más lejos: [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/) y [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/).

## Quién lo mantiene: dueño, revisión periódica, seguridad y fin de vida del artefacto

Lo que nadie mantiene se convierte en un riesgo, y ese es el peligro silencioso de los artefactos fáciles de construir: aparecen diez y nadie sabe de quién es cuál. Un producto, aunque sea pequeño, necesita cuatro cosas:

1. **Un dueño con nombre y un suplente.** Una persona a quien preguntar y otra que lo cubre. «El equipo» no es un dueño.
2. **Una revisión periódica.** Cada trimestre, por ejemplo: ¿se sigue usando?, ¿los datos siguen siendo los correctos?, ¿cambió algo en el origen?, ¿cumple todavía la lista del capítulo 12?
3. **Cuidado de seguridad.** Quién tiene acceso hoy, a quién hay que quitarle el acceso cuando se va de la empresa y si los datos publicados siguen siendo los que se pueden publicar.
4. **Un fin de vida.** Decidir de antemano cuándo se apaga: cuando el proceso cambie, cuando exista una herramienta oficial o cuando nadie lo abra en seis meses. Retirar una página publicada es retirarla de verdad; y en un artefacto clásico del chat, la ayuda de Anthropic advierte que despublicarlo borra sus datos guardados y que no se puede volver a publicar, así que se exporta lo que importe antes ([compartir artefactos](https://support.claude.com/en/articles/9547008-share-artifacts)).

> **Un caso real.** **Un caso frecuente en empresas medianas: las hojas que nadie recordaba.** Es común que, al migrar de sistema, una empresa descubra decenas de pequeñas hojas y páginas hechas por distintas áreas que alimentan reportes que la gerencia usa cada mes. Ninguna tiene dueño ni fecha de revisión, y algunas llevan años con fórmulas erradas. La solución rara vez es prohibirlas: es un registro simple con nombre, dueño, quién lo usa, de dónde salen los datos y fecha de la última revisión. Con los artefactos hechos con IA pasa lo mismo, solo que se multiplican más rápido.

## El camino del curso: cómo se publican los cursos de esta biblioteca, desde un archivo fuente hasta la página

Este mismo curso recorrió ese camino, y sirve de ejemplo. El texto de cada capítulo se escribe como un archivo de texto (con figuras y laboratorios) que vive en un **repositorio privado**. Un **generador**, el motor de cursos de la biblioteca, convierte esos archivos en páginas. Las páginas ya armadas se copian a un **repositorio público** que contiene solo ellas, y **GitHub Pages** las publica en una dirección web. Quien lo lee solo abre la dirección.

*Diagrama: **Del archivo fuente a la página.** Seis bloques en dos filas con flechas: 1) el archivo fuente (texto, figuras y laboratorios, en un repositorio privado); 2) el generador, que convierte el texto en páginas; 3) las páginas, archivos ya armados; 4) el repositorio público con solo esas páginas; 5) GitHub Pages, que las publica en una dirección web; 6) la lectura, cuando alguien abre la dirección. Una nota recuerda que nadie edita las páginas a mano: se cambia la fuente y se vuelve a generar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html#13-diagrama-6))

Dos cosas del camino valen para cualquier producto: **la fuente y la salida están separadas** (se edita una, se genera la otra) y **cada paso tiene dueño y se puede repetir**. Si el generador falla, se corrige y se vuelve a correr; si una página sale mal, se vuelve a la versión anterior del repositorio. Es la misma disciplina que necesita el tablero de Tomás cuando pase de artefacto a producto.

### Pruébate

- **¿Qué diferencia hay entre un artefacto y un producto?**
  Respuesta: Un producto lo usan otras personas para trabajar y alguien se compromete a mantenerlo: tiene dueño, versión y cuidado. Un artefacto basta para probar una idea.
- **Menciona dos de las cuatro señales de que un artefacto ya no basta.**
  Respuesta: Más de una persona depende de él, los datos cambian, hay que guardar lo que escriben las personas y hay que cuidarlo. Con dos o más, conviene subir un peldaño.
- **¿Para qué sirve Git que no resuelven las versiones de la conversación?**
  Respuesta: Para responder por el artefacto ante muchos usuarios: cada cambio queda con autor, fecha y mensaje, y se puede volver a cualquier versión.
- **¿Qué cambia respecto a quién lo ve cuando publicas en una dirección pública?**
  Respuesta: En Claude lo ve quien tú decides; en una dirección pública, cualquiera que tenga la dirección. No se publica nada que no pueda verse así.
- **¿Por qué una página estática no sirve para un tablero con permisos por región?**
  Respuesta: Porque no sabe quién la abre: no autentica por sí misma. Hace falta un servidor o una herramienta del mercado que traiga cuentas y permisos.
- **¿Qué cuatro cosas necesita un producto pequeño para no volverse un riesgo?**
  Respuesta: Dueño con nombre y suplente, revisión periódica, cuidado de seguridad y una fecha o condición de fin de vida.

La idea clave: **Un artefacto sirve para probar la idea; cuando muchas personas dependen de él, se convierte en un producto y necesita dueño, versión y cuidado.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **fork** de un repositorio y en qué se diferencia de clonarlo?
   Pista: busca «git fork vs clone diferencia».
2. ¿Qué es una **rama** (*branch*) y para qué sirve cuando varias personas cambian el mismo proyecto?
   Pista: busca «git branch para principiantes».
3. ¿Qué es una **red de distribución de contenido** (*CDN*) y por qué las páginas estáticas se sirven bien desde una?
   Pista: busca «qué es una CDN».
4. ¿Qué es la **autorización** y en qué se diferencia el control de acceso por roles (RBAC) del control por atributos (ABAC)?
   Pista: busca «RBAC vs ABAC».
5. ¿Qué es un **catálogo de datos** (*data catalog*) y qué información guarda de cada conjunto de datos?
   Pista: busca «data catalog qué metadatos guarda».

### Para saber más

- [GitHub: qué es GitHub Pages (inglés)](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) · referencia
- [GitHub: crear un sitio con GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/creating-a-github-pages-site) · guía
- [Pro Git (español): acerca del control de versiones](https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones-Acerca-del-Control-de-Versiones) · libro
- [Ayuda de Anthropic: qué son los artefactos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · referencia
- [Documentación de Claude Code: artefactos (inglés)](https://code.claude.com/docs/en/artifacts) · referencia
