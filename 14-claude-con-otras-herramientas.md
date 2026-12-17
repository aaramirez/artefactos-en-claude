---
titulo: "Claude con otras herramientas: proyectos, conectores y Claude Code"
curso: "Artefactos interactivos en Claude"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Claude con otras herramientas: proyectos, conectores y Claude Code

*Tomás Quintero ya sabe pedir, revisar y compartir artefactos. Ahora le piden el mismo tablero cada mes, con datos que están en otra aplicación y con un historial que se pueda auditar. Este capítulo es el mapa corto de lo que Claude ofrece más allá del artefacto: proyectos, conectores, Claude Code y las tareas que corren solas, con la pregunta de cuándo conviene cada una y qué cambia en el trabajo de quien dirige.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html.

Durante trece capítulos, **Tomás Quintero** construyó casi todo con una sola herramienta: el **artefacto** (*artifact*, la página que Claude construye en la conversación). Funciona bien para probar y para compartir. Pero **Valeria Saavedra** acaba de pedirle tres cosas que el artefacto solo no hace cómodamente: que el tablero salga cada mes con las mismas reglas sin que él las reexplique, que lea las ventas directo de la hoja de la empresa y que haya un historial de quién cambió qué. Cada una tiene una herramienta. Este capítulo las presenta una por una, en lo justo para saber que existen y cuándo conviene cada una; el detalle de cada función está en otro curso.

> **En la práctica.** Todo lo que sigue es el **mapa corto**. El curso hermano [«Claude de punta a punta»](https://aaramirez.github.io/funcionalidades-de-claude/temario.html) (en preparación) recorre cada función, los planes y la administración; aquí solo se ve cómo encajan con los artefactos. El producto cambia rápido: lo que dice cada sección sale de la ayuda y la documentación oficial de Anthropic a diciembre de 2026, y se enlaza para que lo compruebes.

## La caja de herramientas: cada una resuelve un tipo distinto de trabajo

Un carpintero no martilla con el taladro. Tiene un martillo, un taladro, una sierra, y sabe cuál sirve para qué; además, combina: marca con el lápiz, corta con la sierra, une con el martillo. Con Claude pasa igual: son piezas distintas que se usan juntas.

> **Imagínalo así.** El artefacto es el banco de trabajo donde pruebas rápido; el proyecto es el cajón con tus instrucciones y tus planos; el conector es el tubo por el que llega el material desde otra bodega; Claude Code es el aprendiz que trabaja directo en el taller y deja todo anotado en el libro de obra. Un buen trabajo suele usar dos o tres.

*Diagrama: **La caja de herramientas.** Cuatro tarjetas: artefacto (lo que se toca, para probar una idea y compartirla), proyecto (instrucciones y archivos que se reutilizan), conector (datos de otras aplicaciones que llegan solos) y Claude Code (trabaja sobre archivos y carpetas de código con historial, o repositorios), cada una con su «cuándo». Debajo, una franja explica cómo se combinan en el tablero de ventas.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-diagrama-1))

Para elegir, se hacen cuatro preguntas sobre la tarea: **¿se repite?**, **¿hay datos externos?**, **¿hay archivos de código?** y **¿lo usará más gente?** El primer laboratorio las convierte en una recomendación.

> **Laboratorio interactivo: ¿Cuál herramienta?**
>
> Elige una tarea de Alimentos Ejemplo (o cambia las cuatro respuestas por tu cuenta) y mira cuál herramienta es la principal y cuáles se suman. Verás que casi nunca es una sola.
>
> Las herramientas se suman, no se excluyen: lo normal es que un trabajo real use dos o tres a la vez. Aquí se marca la principal y las que acompañan.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-lab-1

## Proyectos: un espacio con instrucciones y archivos que se reutilizan entre conversaciones

Un **proyecto** (*project*) es un espacio de trabajo de Claude con dos cosas que se guardan una vez: **instrucciones** (el tono, el rol, el formato, las reglas que quieres que siga) y una **base de conocimiento** (documentos, texto, código u otros archivos que Claude usa como contexto). Cada conversación dentro del proyecto arranca con ese contexto ya puesto, sin tener que repetirlo. Es lo que dice la [ayuda oficial](https://support.claude.com/en/articles/9517075-what-are-projects), que además da datos útiles a diciembre de 2026: los proyectos están disponibles para todas las cuentas, incluida la gratuita (con un tope de cinco proyectos); la mejora de conocimiento (RAG, *Retrieval-Augmented Generation*, generación aumentada por recuperación: una búsqueda que amplía la capacidad de los archivos) es de los planes de pago; y compartir un proyecto es cosa de Team y Enterprise, solo para los proyectos clásicos, con permisos de «puede ver» y «puede editar».

*Diagrama: **Un proyecto.** A la izquierda, lo que se guarda una vez: instrucciones (reglas de la casa, paleta verde y mostaza, cifras en US$ con coma decimal) y archivos (el archivo de ventas del mes y el glosario de ritmo y proyección). Flechas llevan ese contexto a tres conversaciones (el tablero de noviembre, la presentación del comité y la encuesta de Andrea), cada una con su artefacto. Una franja avisa que sin proyecto las reglas se repiten y se olvidan.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-diagrama-2))

Para Tomás, el proyecto resuelve «las mismas reglas sin reexplicarlas». Guarda ahí las [reglas de la casa](https://aaramirez.github.io/anatomia-de-una-pagina-web/14-buenas-practicas.html) de la página, la lista de revisión del [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) y el glosario de ritmo y proyección. Cada mes empieza una conversación nueva con el archivo actualizado y dice: «actualiza el tablero con este archivo».

### Prompt para la IA: Instrucciones de un proyecto

```
Eres el asistente de inteligencia de negocios de Alimentos Ejemplo. Cuando te pida un tablero o una página: 1) usa cifras en dólares con coma decimal y separador de miles con punto (US$8,25 M); 2) calcula la meta prorrateada, el ritmo de ejecución (acumulado dividido entre los días transcurridos, por los días del mes) y el ritmo necesario (lo que falta de la meta dividido entre los días que quedan); 3) escribe el estado con palabras (En ritmo, Atrasado o En riesgo) además del color; 4) agrega siempre un pie con la fecha de los datos, la versión y el revisor; 5) si un dato no está en lo que te di, dilo en lugar de inventarlo. Usa la paleta del proyecto y cambia solo lo que te pida.
```

## Conectores: conectar Claude con otras aplicaciones de la empresa y qué cambia cuando los datos llegan solos

Hasta ahora Tomás pegaba el archivo de ventas. Un **conector** (*connector*) hace que Claude pueda **leer** (y, según el conector, actuar sobre) una aplicación de la empresa: la hoja de ventas, el correo, el calendario o el sistema de documentos. Los conectores se apoyan en el **protocolo de contexto de modelos** (MCP, *Model Context Protocol*), un estándar abierto para conectar aplicaciones de inteligencia artificial (IA) con sistemas externos; su sitio lo explica con una imagen: es el **puerto USB-C** de la IA, un enchufe común en vez de uno distinto para cada aparato ([introducción a MCP](https://modelcontextprotocol.io/docs/getting-started/intro)).

*Diagrama: **Conectores y MCP.** A la izquierda, Claude (conversación y artefactos); en medio, el conector, que habla el protocolo MCP; a la derecha, tres aplicaciones de la empresa: la hoja de ventas, el correo con el calendario y los documentos. Flechas unen cada pieza. Debajo, una franja aclara que la llamada la hace claude.ai con los permisos de la persona que usa el artefacto, y por eso Tomás y Valeria pueden ver cosas distintas en el mismo tablero.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-diagrama-3))

Lo que cambia cuando los datos llegan solos, según la ayuda oficial (a diciembre de 2026, para planes de Pro en adelante): un artefacto puede **leer datos por los conectores de quien lo abre**; la llamada la hace claude.ai, y **cada persona usa sus propios conectores**, no los del autor. Dos consecuencias prácticas:

- **Ya no se pega el archivo cada mes.** Se pide al artefacto que lea los datos al abrirse. El [capítulo 5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html) explica los límites, entre ellos que el artefacto no llama a una API propia.
- **Cada persona ve lo que sus permisos le dejan ver.** Si Valeria abre el tablero y no tiene acceso a la hoja de ventas, el tablero no le muestra esos datos. Es una ventaja de seguridad, y también una sorpresa si no se avisa: «a mí no me sale lo mismo que a Tomás».

Hay también un cuidado: un conector da acceso a cosas reales. Se conectan solo las aplicaciones que la política de la empresa permite y con la cuenta que corresponde; el apartado de gobierno más abajo lo retoma. La [ayuda oficial de conectores](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) tiene los pasos vigentes.

## Claude Code: el agente que trabaja sobre los archivos y el repositorio desde la terminal, y cuándo conviene pasar a él

**Claude Code** es, según su [documentación](https://code.claude.com/docs/en/overview), una herramienta de IA que lee tu código, edita archivos, ejecuta comandos y se integra con tus herramientas de desarrollo. Corre en la **terminal** (la ventana de texto donde se escriben órdenes), en editores de código, en una aplicación de escritorio y en el navegador. Trabaja directo sobre una **carpeta de archivos**, como el **repositorio** (*repository*) del [capítulo 13](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html): entiende varios archivos a la vez, los cambia, guarda los cambios con **Git** (*el sistema de control de versiones que lleva el historial*) y puede preparar una **solicitud de cambios** (*pull request*, la propuesta de cambio que otra persona revisa) en GitHub ([documentación](https://code.claude.com/docs/en/overview)). Para este curso importan tres cosas:

- **Es un agente** (*agent*): no solo contesta; planifica, edita, ejecuta y verifica. Por eso pide permisos y deja que **tú apruebes** lo que hace.
- **Publica artefactos.** La documentación de artefactos desde Claude Code ([aquí](https://code.claude.com/docs/en/artifacts)) dice que cada publicación nueva va a la misma dirección, y que está disponible desde el plan Pro (no con plataformas de nube de terceros como Amazon Bedrock, Google Vertex AI o Microsoft Foundry).
- **Se pide en lenguaje natural**, como todo lo demás en este curso. No hace falta escribir código para pedírselo; sí hace falta **revisar** lo que hizo.

¿Cuándo conviene pasar a él? Cuando **hay archivos y un repositorio**: el tablero vive en una carpeta con varias páginas, con historial, y varias personas lo cambian. Para un tablero de una sola página sin esa estructura, el artefacto sigue siendo lo adecuado.

### Prompt para la IA: Un primer pedido a Claude Code

```
Lee los archivos de esta carpeta y dime, en palabras sencillas, qué hace cada uno. Después propón un plan para agregar un filtro por región al tablero de ventas sin cambiar nada que ya funcione, y espera mi aprobación antes de modificar ningún archivo. Cuando lo apruebe, guarda el cambio con un mensaje claro que diga qué cambió y por qué.
```

## Un mismo pedido en tres herramientas: el tablero de Tomás como artefacto, como proyecto y como código en un repositorio

El mismo tablero, tres formas de llevarlo. No son rivales; son etapas:

1. **Como artefacto.** Tomás pega el archivo del mes y pide el tablero con frases cortas ([capítulo 6](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html)). Se comparte con un enlace. Cada mes repite el trabajo.
2. **Como proyecto.** Las reglas y el archivo quedan guardados; cada mes pide «actualiza con el archivo nuevo». Sigue siendo un artefacto, pero con memoria.
3. **Como código en un repositorio.** Los archivos del tablero viven en un repositorio con historial; Claude Code los edita y Tomás revisa los cambios antes de publicar.

*Diagrama: **El tablero de Tomás en tres herramientas.** Tres columnas con cuatro pasos cada una: como artefacto (pega el archivo, pide el tablero, comparte un enlace, repite el mes siguiente; rápido, ideal para empezar), como proyecto (reglas y archivo guardados, pide la actualización cada mes, mismas reglas sin reexplicar; consistencia entre meses) y como código en un repositorio (archivos en un repositorio, Claude Code los edita, Tomás revisa, historial y publicación; control y equipo). Abajo, una nota: no son rivales sino etapas.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-diagrama-4))

### Práctica (en el navegador): Pide el tablero y anota lo que repetirías cada mes

Esta práctica funciona con el plan gratuito de Claude (si no tienes cuenta, léela como ejercicio mental) y solo con datos de ejemplo del curso: nunca uses datos de tu empresa.

1. Abre una conversación nueva y pega estas cinco líneas de ventas de ejemplo: «2026-11-16, Norte, 110200», «2026-11-17, Centro, 96300», «2026-11-18, Sur, 68900», «2026-11-19, Norte, 112400», «2026-11-20, Centro, 98700».
2. Pide: «Hazme un artefacto con una tarjeta de indicador con el acumulado de estos cinco días y una tabla por región. Son datos de ejemplo».
3. Cuando salga, anota en una hoja de papel todo lo que le tuviste que decir que **repetirías el mes siguiente**: el formato de las cifras, el nombre de las regiones, que el estado lleve palabras.
4. Pregúntate para cada línea: ¿lo guardaría un proyecto?, ¿lo traería un conector?, ¿lo cuidaría un repositorio?

**Qué observar:** cuántas de tus anotaciones son «reglas» (candidatas a las instrucciones de un proyecto), cuántas son «datos» (candidatas a un conector) y cuántas son «cambios en el artefacto» (candidatas a un repositorio con historial).

## Automatización y agentes: del artefacto a un flujo que corre solo

El siguiente paso, cuando el trabajo se repite y los datos llegan solos, es que **corra sin que nadie lo pida**: cada lunes a las siete, el tablero se actualiza, se compara con la meta prorrateada y se envía una nota a Valeria si el estado es «En riesgo». Eso es **automatización** (*automation*), y cuando incluye decisiones intermedias que toma una IA, hablamos de un **agente** (*agent*, un sistema que planifica y ejecuta pasos por su cuenta para cumplir un objetivo). Claude Code, por ejemplo, permite programar tareas que corren de forma periódica ([documentación](https://code.claude.com/docs/en/overview)).

*Diagrama: **De pedirlo cada vez a un flujo que corre solo.** Cuatro peldaños: pides y haces (cada vez, a mano), reglas guardadas (un proyecto, tú lo lanzas), datos solos (un conector, tú revisas) y corre solo (programado o agente, avisa si falla). Una flecha indica «más automático», y una nota recuerda que aun en el último peldaño una persona decide qué hacer con el resultado.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-diagrama-5))

Dos advertencias de sentido común. Primero, **automatizar un error lo multiplica**: un cálculo mal hecho, que en el tablero se vería una vez, en un flujo diario llega cada mañana a mucha gente. La lista del capítulo 12 pesa más, no menos. Segundo, la responsabilidad no se automatiza: alguien sigue decidiendo qué se hace con el resultado y qué pasa cuando falla. Los dos cursos de la biblioteca que van a fondo son [«Agentes personales»](https://aaramirez.github.io/agentes-personales/) y [«Plataforma agéntica empresarial»](https://aaramirez.github.io/plataforma-agentica-empresarial/).

> **Laboratorio interactivo: Mapa de la caja de herramientas**
>
> Haz clic en artefacto, proyecto, conector y Claude Code. Para cada una verás qué entra, qué sale y quién se encarga de qué, y cómo ayuda al tablero de Tomás.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-lab-2

## Cómo cambia el trabajo con la IA: de escribir código a dirigir, revisar y decidir

Antes, para tener una herramienta como el tablero, había que **escribir** el código o pedírselo a alguien que supiera. Hoy el trabajo se parece más al de un director: **dirigir** (pedir con propósito, datos, interacción y estilo; [capítulo 2](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html)), **revisar** (la lista del capítulo 12), **decidir** (compartir, corregir o descartar) y **dejar constancia**. La IA hace el trabajo manual; las decisiones siguen siendo de personas.

Eso cambia lo que vale en una persona. Importa menos recordar una sintaxis y más saber **qué se necesita**, nombrar las partes de la página con precisión, **desconfiar a tiempo** de lo que sale demasiado bien y conocer el negocio lo suficiente para saber si una cifra tiene sentido: Valeria detecta en cinco segundos que 64,7 % de avance a mitad de mes está mal calculado, porque entiende cómo se prorratea una meta. Esa mirada no la reemplaza la IA.

*Diagrama: **De escribir a dirigir, y el gobierno que lo rodea.** Arriba, un ciclo de cuatro pasos con flechas: dirigir, revisar, decidir y dejar constancia, con una flecha de retorno «y vuelta a empezar». Abajo, tres tarjetas de gobierno: qué sale de la empresa, qué política aplica y qué rastro queda de quién pidió, revisó y aprobó.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html#14-diagrama-6))

## Gobierno: política de uso de IA, datos que salen de la empresa y trazabilidad

Cuando la IA entra al trabajo de todos, tres preguntas dejan de ser del autor y pasan a ser **de la empresa**:

- **¿Qué sale de la empresa?** Cada vez que se pega un dato en una conversación, se conecta una aplicación o se publica una página, algo sale o queda a la vista. La empresa define qué datos pueden ir a qué herramienta y quién lo autoriza (lo que el capítulo 12 llamó las tres zonas).
- **¿Qué política aplica?** Qué herramientas de IA están permitidas, con qué cuenta (la de la empresa, no la personal), qué se puede conectar y cuándo hay que pedir permiso. Es la **política de uso de IA**; si tu empresa no tiene una, pregunta a sistemas o a gobierno de datos antes de construir nada que otras personas vayan a usar. En los planes Team y Enterprise, según la [ayuda oficial](https://support.claude.com/en/articles/16994751), el administrador puede, por ejemplo, apagar el compartir externo o los artefactos completos.
- **¿Qué rastro queda?** La **trazabilidad** (*traceability*) es poder reconstruir quién pidió qué, quién revisó y quién aprobó. En un repositorio esa memoria es el historial; en un artefacto, el pie de constancia y las versiones.

La parte de riesgos (sesgos, errores graves, impacto en las personas) tiene su propio curso: [«IA responsable»](https://aaramirez.github.io/ia-responsable/). Y el uso de la IA en toda la empresa, con sus políticas y su adopción, está en [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/). Aquí basta la regla práctica: **antes de conectar, publicar o automatizar, pregunta**.

### Práctica (en el navegador): Lee qué problema resuelve cada herramienta

Vas a leer la presentación oficial de tres de ellas, sin instalar ni registrar nada.

1. Abre la [ayuda de Anthropic sobre proyectos](https://support.claude.com/en/articles/9517075-what-are-projects) y lee los dos primeros apartados.
2. Abre la [presentación de Claude Code](https://code.claude.com/docs/en/overview) y mira la lista «What you can do».
3. Abre la [introducción al protocolo MCP](https://modelcontextprotocol.io/docs/getting-started/intro) y busca la analogía con un puerto.
4. Escribe una frase por herramienta: «Sirve para…».

**Qué observar:** qué problema dice resolver cada una con sus propias palabras y cuál usarías para el tablero de ventas de Tomás en cada etapa (artefacto para empezar, proyecto para repetirlo, conector para que los datos lleguen solos, Claude Code para el repositorio). Fíjate también en las fechas y planes que cada página menciona: es información que cambia.

### Pruébate

- **¿Qué guarda un proyecto y para qué sirve?**
  Respuesta: Instrucciones y archivos de conocimiento que se aplican a todas las conversaciones del proyecto. Sirve cuando haces lo mismo muchas veces y no quieres reexplicarlo.
- **¿Qué es un conector y qué ventaja tiene sobre pegar el archivo?**
  Respuesta: Es el enlace entre Claude y una aplicación (mediante MCP). Los datos llegan solos y cada persona usa sus propios permisos.
- **¿Cuándo conviene pasar a Claude Code?**
  Respuesta: Cuando hay archivos y un repositorio, varias personas cambian el trabajo y se necesita historial. Para una página sola, el artefacto sigue bastando.
- **¿Por qué automatizar no quita la necesidad de revisar?**
  Respuesta: Porque un error automatizado se repite cada vez y llega a más gente; una persona debe seguir decidiendo qué hacer con el resultado.
- **¿Cuáles son las tres preguntas de gobierno?**
  Respuesta: Qué sale de la empresa, qué política de uso de IA aplica y qué rastro queda de quién pidió, revisó y aprobó.
- **¿Por qué Tomás y Valeria pueden ver cosas distintas en un tablero que usa un conector?**
  Respuesta: Porque el artefacto lee los datos con los conectores de quien lo abre, y cada persona tiene sus propios permisos.

La idea clave: **Los artefactos son la puerta de entrada: cuando la tarea se repite, usa datos externos o vive en un repositorio, otra herramienta de Claude se hace cargo.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **sistema multiagente** y cuándo conviene repartir una tarea entre varios agentes?
   Pista: busca «multi-agent systems explicación para no técnicos».
2. ¿Qué son los **embeddings** (vectores) y cómo permiten que RAG encuentre el fragmento relevante entre muchos archivos?
   Pista: busca «embeddings explicación sencilla».
3. ¿Qué es una **API** y por qué las aplicaciones se conectan entre sí mediante una?
   Pista: busca «qué es una API explicación sencilla».
4. ¿Qué es la **integración continua** (*CI*) y qué comprueba antes de aceptar un cambio en un repositorio?
   Pista: busca «continuous integration qué es».
5. ¿Qué es la **gobernanza de datos** y qué áreas de una empresa la ejercen?
   Pista: busca «gobierno de datos empresa funciones».

### Para saber más

- [Ayuda de Anthropic: qué son los proyectos (inglés)](https://support.claude.com/en/articles/9517075-what-are-projects) · referencia
- [Ayuda de Anthropic: conectores (inglés)](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) · referencia
- [Documentación de Claude Code: presentación (inglés)](https://code.claude.com/docs/en/overview) · referencia
- [Model Context Protocol: introducción (inglés)](https://modelcontextprotocol.io/docs/getting-started/intro) · referencia
- [Claude de punta a punta: temario del curso](https://aaramirez.github.io/funcionalidades-de-claude/temario.html) · curso
