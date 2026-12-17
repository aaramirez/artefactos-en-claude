# Artefactos interactivos en Claude

> Qué es un artefacto en Claude (código, documento, página HTML, componente React, SVG o diagrama), dónde se ve, cómo se pide, se itera, se versiona, se comparte y se publica; cómo darle datos y qué puede y no puede hacer; y una galería de ejemplos completos, cada uno con su prompt, su resultado y sus iteraciones: tableros de indicadores con ritmo y proyección, un árbol de valor navegable, simuladores y calculadoras financieras, laboratorios interactivos, diagramas, formularios y encuestas, presentaciones y pequeñas herramientas internas. Termina con las buenas prácticas, el paso del artefacto al producto y cómo se combina Claude con proyectos, conectores y Claude Code.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/artefactos-en-claude/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/temario.html.

## Parte 1 · Qué es un artefacto y cómo pedirlo

Qué construye Claude cuando construye un artefacto, dónde se ve, cómo se pide con propósito, datos, interacción y estilo, y cómo se mejora con cambios pequeños.

### 01. Qué es un artefacto: de la conversación a la herramienta que se toca

Lo que Claude construye para usar y no solo para leer (páginas, tableros, calculadoras, diagramas, documentos y presentaciones), los formatos por dentro, dónde aparecen y se guardan, y qué los distingue de una respuesta en texto.

- La cocina y la mesa: la conversación es donde se habla, el artefacto es lo que queda servido para usar
- Qué es un artefacto y qué no: una respuesta en texto, un fragmento de código y un artefacto no son lo mismo
- Qué se puede construir y con qué está hecho por dentro: página HTML, componente de React (la biblioteca de interfaces más usada), imagen vectorial SVG (*Scalable Vector Graphics*), diagrama, documento y presentación
- Dónde se ve y dónde queda: junto a la conversación, en la biblioteca de artefactos, en el escritorio y en el celular
- Cuándo conviene un artefacto y cuándo basta una respuesta: la prueba de «¿lo voy a tocar, copiar o reutilizar?»
- Qué plan se necesita para cada cosa (crear, guardar datos, usar Claude dentro, compartir), según la documentación de Anthropic de diciembre de 2026
- Los ocho ejemplos que recorre el curso, del tablero a la presentación

**Laboratorios**

- ¿Artefacto o respuesta?: elige diez pedidos de Alimentos Ejemplo (resumir un correo, calcular un margen, comparar tres proveedores, dibujar un flujo…) y mira cuáles ganan con un artefacto y por qué
- Un mismo pedido, cuatro formas: pide el avance de ventas como tabla de texto, documento, gráfico SVG o página interactiva y mira qué puedes hacer con cada resultado

**Prácticas**

- Abre en el navegador la página de ayuda pública de Anthropic sobre artefactos y la de este curso con el primer laboratorio. Qué observar: qué tipos de artefacto menciona la ayuda hoy y cuáles aparecen en la galería de este curso

**La idea clave:** Un artefacto es lo que construye Claude para que lo uses, no solo lo leas: si lo vas a tocar, copiar o repetir, pídelo como artefacto.

### 02. Cómo pedir un artefacto: propósito, datos, interacción y estilo

La estructura de un buen pedido, con la nomenclatura de las partes de una página para decir exactamente qué se quiere, y la diferencia entre un prompt vago y uno que se puede construir.

- El pedido al arquitecto: quién lo usará, para qué decisión y con qué datos, antes de hablar de colores
- Los cuatro ingredientes: propósito, datos, interacción y estilo
- La nomenclatura que ahorra rondas: encabezado, tarjetas, pestañas, acordeón, modal, deslizador (*slider*) y estados vacíos, según «Anatomía de una página web»
- Qué entra y qué sale: cuáles son las entradas que mueve la persona y cuáles los resultados que se recalculan
- Pedir lo que no se quiere: límites, lo que no debe hacer y los supuestos que Claude debe declarar
- Pegar datos, subir archivos y usar datos de ejemplo con la advertencia clara de que son de ejemplo
- Dejar que Claude pregunte: pedir primero las dudas, luego el artefacto
- Las plantillas de prompt del curso: una por tipo de ejemplo

**Laboratorios**

- Armador de prompts: elige propósito, datos, interacción y estilo con selectores y mira cómo cambia el tablero que resulta de cada combinación
- Vago contra preciso: diez pedidos vagos para reescribir con los nombres correctos de las partes de la página; el laboratorio muestra qué artefacto saldría de cada versión

**Prácticas**

- Escribe en un editor de texto tres versiones del mismo pedido (una frase, un párrafo, un párrafo con los cuatro ingredientes) y cuenta los datos que cada una deja sin decidir. Qué observar: cuántas decisiones tomaría Claude por ti en cada versión

**La idea clave:** Un buen pedido dice para quién es, con qué datos, qué se mueve y cómo se ve, y usa los nombres exactos de las partes de la página.

### 03. Iterar, versionar, compartir y publicar un artefacto

Cómo se mejora un artefacto con cambios pequeños, cómo se vuelve a una versión anterior, qué es lo que realmente se comparte y qué distingue compartir con un equipo de publicar a todo el mundo.

- El escultor y el cincel: un cambio por vez, probar y seguir
- Cambios pequeños y precisos: «el botón de la tarjeta 3», no «mejora el diseño»
- Las versiones: deshacer un cambio, volver atrás y pedir un artefacto nuevo cuando se quiere otra dirección
- Cuando el artefacto se rompe: el botón para que Claude lo arregle, pegar el mensaje de error y cuándo es mejor volver a empezar
- Descargar, copiar el código y guardar el prompt como la fuente real del artefacto
- Compartir: empieza privado; solo tú, personas invitadas, toda la organización o cualquiera con el enlace; y quién puede ver, comentar o editar
- El enlace abierto y quien no tiene cuenta, lo que decide la organización en los planes de equipo y empresa, y copiar un artefacto ajeno para hacer tu propia versión
- Un registro de cambios del artefacto: qué se pidió, qué se cambió y quién lo aprobó

**Laboratorios**

- Cinco iteraciones: parte de un tablero feo y aplica cinco cambios pequeños por orden; mira el resultado de cada uno y cuál habría roto el artefacto si lo hubieras pedido todo junto
- Máquina del tiempo: mueve un control de versiones de un artefacto de Alimentos Ejemplo y mira qué cambió entre una versión y otra

**Prácticas**

- Abre en el navegador un artefacto de este curso, abre sus herramientas para desarrolladores (F12) y revisa la pestaña de elementos. Qué observar: que el artefacto es una página como las demás y qué partes reconoces de la nomenclatura del curso de anatomía

**La idea clave:** Un artefacto se mejora con un cambio por vez; el prompt que lo produjo vale tanto como el artefacto mismo.

## Parte 2 · Datos y límites

De dónde sacan los datos los artefactos, cuáles se pueden persistir y qué pueden y no pueden hacer.

### 04. Datos para un artefacto: pegados, CSV, Excel y datos que persisten

Las maneras de darle datos a un artefacto, cuándo conviene incrustarlos y cómo se conservan entre una visita y otra, sin poner datos que no deberían salir de la empresa.

- El recetario y los ingredientes: la herramienta sirve si trae los datos correctos
- Datos pegados en el prompt: tablas pequeñas, JSON y texto
- Archivos CSV (*Comma-Separated Values*, valores separados por comas) y Excel: subirlos, pedir que Claude los lea y verificar que los entendió bien
- Datos de ejemplo contra datos reales: ventas sintéticas de Alimentos Ejemplo para probar sin exponer nada
- Datos incrustados en el código: ventajas, caducidad y el riesgo de olvidar que son una foto
- Datos que persisten: almacenamiento personal (cada quien ve lo suyo) y compartido (todos ven lo mismo), sus límites y el cuidado con lo sensible
- Datos que se actualizan: de pegar el CSV de cada mes a leerlos con los conectores de cada persona (los límites, en el capítulo siguiente)
- Limpiar antes de pedir: fechas, decimales, categorías duplicadas y celdas vacías

**Laboratorios**

- Del Excel al tablero: sube un CSV sintético de ventas de Alimentos Ejemplo con defectos (fechas mezcladas, comas decimales, filas vacías) y mira qué hace el tablero con cada uno
- Foto o película: cambia los datos incrustados y mira qué se actualiza solo y qué se queda con la foto vieja

**Prácticas**

- Abre un CSV público pequeño en una hoja de cálculo gratuita en el navegador y revisa las columnas, los tipos y las filas vacías antes de pensar en pegarlo. Qué observar: qué problemas habrías tenido que explicarle a Claude

**La idea clave:** Un artefacto vale lo que valen sus datos: se pegan limpios, se prueban primero con datos de ejemplo y se sabe cuándo son una foto.

### 05. Lo que un artefacto puede y no puede hacer: red, almacenamiento, bibliotecas y límites

Dónde corre un artefacto, qué recursos tiene y a cuáles no accede, por qué algunas ideas se frenan, y cómo lo cambian los conectores y las evoluciones del producto.

- El patio con reja: el artefacto corre aislado dentro de la página, no en tu computador ni en los servidores de la empresa
- Qué puede: calcular, dibujar, reaccionar a los controles, guardar datos, usar bibliotecas de gráficos e interfaz de unos pocos sitios autorizados y llamar a Claude y a los conectores de quien lo usa
- Qué no puede: tocar los archivos del computador, llamar libremente a otros servicios, tener un servidor propio ni identificar por sí mismo a quien lo abre
- Red y APIs (*Application Programming Interfaces*, interfaces de programación de aplicaciones): la reja, los sitios autorizados y el camino por los conectores
- Almacenamiento: lo que se guarda, dónde y por cuánto tiempo, y lo que se pierde al cerrar
- Tamaño y complejidad: un artefacto de 3.000 líneas se rompe más que uno de 300; dividir en piezas
- Artefactos con IA adentro: Claude como parte de la herramienta, sin claves y con el uso a cargo del plan de cada persona
- Cómo cambian las capacidades: leer las notas de versión y reprobar los supuestos de hace seis meses

**Laboratorios**

- ¿Se puede?: veinte ideas de herramientas internas para clasificar en «se puede», «se puede con ayuda» y «no como artefacto»; el laboratorio explica cada acierto y cada error
- El tamaño sí importa: infla un artefacto con más pantallas y mira cómo suben las probabilidades de error y qué estrategia de partirlo funciona mejor

**Prácticas**

- Abre en el navegador las herramientas para desarrolladores (F12) en un laboratorio de este curso, activa el modo sin conexión de la pestaña de red y recarga. Qué observar: qué deja de funcionar y qué mensaje le habría correspondido mostrar a un artefacto que depende de la red

**La idea clave:** Un artefacto es una herramienta aislada y portátil: calcula, dibuja y responde; lo que toca sistemas de la empresa necesita otra solución.

## Parte 3 · La galería de ejemplos completos

Seis familias de artefactos tomadas del trabajo real de una empresa, cada una con su prompt, su resultado, sus iteraciones y sus errores.

### 06. Ejemplo 1: un tablero de indicadores con ritmo y proyección

Tomás Quintero le pide a Claude el tablero de ventas de Alimentos Ejemplo con avance contra la meta, ritmo necesario y proyección al cierre, y lo mejora en seis iteraciones.

- El pedido de Tomás: avance, ritmo y proyección al cierre del mes, en una sola pantalla
- El prompt inicial y la primera versión: qué salió bien y qué no
- Las tarjetas de indicador (*KPI cards*): valor, meta, avance y semáforo con significado, no solo con color
- El ritmo: avance contra meta prorrateada y ritmo necesario por día para cumplir (*run rate*, ritmo de ejecución)
- La proyección lineal y el aviso sobre qué tan confiable es, qué supone y cuándo no vale
- Filtros, periodo y estado vacío, y seis iteraciones: de «hazlo más claro» a pedidos precisos, con el resultado de cada una
- Verificar los cálculos: reproducir tres cifras en una hoja de cálculo antes de compartir
- Dónde está el límite: cuándo el tablero deja de ser artefacto y pasa a una herramienta de BI (el tema a fondo está en «Tableros de indicadores»)

**Laboratorios**

- Tablero en vivo: mueve los datos de ventas de Alimentos Ejemplo día por día y mira cómo se actualizan el avance, el ritmo necesario, el semáforo y la proyección al cierre
- Las seis iteraciones: avanza una por una y mira qué cambia en el tablero y qué fragmento del prompt lo causó
- Caza al error: el tablero trae tres cálculos mal hechos; encuéntralos comparando con la hoja de cálculo de control

**Prácticas**

- Reproduce en una hoja de cálculo gratuita del navegador el avance contra la meta prorrateada de un mes de 30 días con los datos de ejemplo del curso. Qué observar: que tu cifra y la del laboratorio coinciden o dónde difieren

**La idea clave:** Un tablero hecho con IA se pide con sus fórmulas a la vista y se verifica antes de enseñarlo: el ritmo y la proyección son cuentas que se pueden reproducir.

### 07. Ejemplo 2: un árbol de valor navegable

Tomás convierte el árbol de valor de Alimentos Ejemplo en un artefacto donde se expande cada rama, se cambia un inductor y se ve el efecto hasta el EBITDA.

- El pedido: de la hoja de cálculo de Valeria Saavedra a un árbol que se abre y se cierra
- Cómo describir un árbol en un prompt: nodos, relaciones y fórmulas como datos, no como dibujo
- La estructura de datos del árbol: un listado de nodos con padre, fórmula y valor, y por qué importa
- Navegar: expandir y contraer, la ficha lateral (*side panel*) y las migas de pan (*breadcrumbs*) que muestran dónde estás
- Calcular: propagar un cambio hasta el EBITDA y verificar que las ramas reconcilian con el tronco
- Cuándo un árbol hecho con un artefacto es suficiente y cuándo hace falta una plataforma (el modelo completo está en «Árboles de valor: del indicador al EBITDA»)
- Las iteraciones: del árbol estático al navegable, del navegable al simulable
- Mejorar con la nomenclatura: acordeón, pestañas y modal en lugar de «haz que se vea mejor»

**Laboratorios**

- Árbol que se abre: expande las ramas de ingresos, costos y gastos de Alimentos Ejemplo y mira cómo el artefacto reconcilia hasta un EBITDA de 20 millones
- Cambia un inductor: baja el costo de materiales y mira cómo se propaga hasta el EBITDA; compara con el valor que da la hoja de cálculo

**Prácticas**

- Abre el laboratorio de árbol de valor del curso «Árboles de valor» y el de este curso, y compáralos. Qué observar: qué partes son iguales y qué partes pediría cada uno en un prompt

**La idea clave:** Un árbol de valor navegable se pide describiendo los nodos y las fórmulas como datos: la pantalla es solo la vista de ese modelo.

### 08. Ejemplo 3: simuladores y calculadoras financieras

Valeria Saavedra pide una calculadora de escenarios de precio y volumen, un simulador de flujo de caja y una calculadora de retorno, y aprende a revisar sus fórmulas.

- El pedido de Valeria: ¿qué pasa con el EBITDA si sube el precio y baja el volumen?
- La calculadora de escenarios: entradas con deslizadores, resultados que se recalculan y límites razonables en cada control
- El prompt que declara las fórmulas: pedir que el artefacto las muestre en una pestaña «Cómo se calcula»
- El valor del dinero en el tiempo: una calculadora de valor presente neto (VPN) y de tasa interna de retorno (TIR) con flujos editables
- Escenarios lado a lado: optimista, base y pesimista, y el riesgo de leer un solo número
- Redondeo, decimales y formatos: dólares, porcentajes y puntos porcentuales sin confundirse
- Probar los casos extremos: cero, negativos, números enormes y celdas vacías
- Una revisión de las fórmulas por una segunda persona o una segunda herramienta, antes de decidir con ella

**Laboratorios**

- Simulador de precio y volumen: mueve el precio y la elasticidad de la demanda y mira el EBITDA y la contribución cambiar al mismo tiempo
- VPN y TIR en vivo: edita los flujos de una inversión de Alimentos Ejemplo y mira el valor presente neto, la tasa interna y el punto de recuperación
- Pruebas de casos extremos: ingresa valores absurdos y marca los que el artefacto maneja bien y los que rompe

**Prácticas**

- Calcula con una calculadora financiera pública y gratuita del navegador el VPN de tres flujos de ejemplo y compáralo con el del laboratorio. Qué observar: si coinciden y qué supuestos de tasa y de periodo están implícitos

**La idea clave:** Una calculadora hecha con IA se confía solo después de contrastarla: las fórmulas se muestran, los extremos se prueban y el resultado se compara con otra fuente.

### 09. Ejemplo 4: laboratorios interactivos y diagramas

Cómo se pide un laboratorio como los de estos cursos (mueve algo y ve la consecuencia) y cómo se piden diagramas de flujo y de arquitectura que se puedan explorar.

- Un laboratorio es una pregunta que se contesta moviendo algo: elegir la pregunta antes que el control
- Anatomía de un laboratorio: controles, resultado, explicación y el mensaje que dice qué observar
- El prompt del laboratorio: qué se mueve, qué se recalcula y qué debe quedar claro cuando termina
- Dibujar con código: el diagrama como texto (por ejemplo, Mermaid) y como SVG
- Diagramas navegables: clic en un nodo para ver su detalle y resaltar el camino
- Accesibilidad de un diagrama: texto alternativo, no depender solo del color y orden de lectura
- Del laboratorio al curso: cómo estos cursos usan laboratorios de una sola página y qué cambia en un artefacto
- Cinco laboratorios en cinco prompts: del deslizador simple a la simulación con aleatoriedad

**Laboratorios**

- Laboratorio de laboratorios: elige la pregunta, el control y el resultado de un laboratorio de Alimentos Ejemplo y mira el prompt que lo produciría y el artefacto resultante
- Diagrama con clic: haz clic en cada paso del proceso de compras de Alimentos Ejemplo y mira el detalle, el dueño y el indicador asociado

**Prácticas**

- Pega en el editor público de Mermaid, que funciona en el navegador sin registro, el código de un flujo de seis pasos del curso y cámbiale una flecha. Qué observar: cómo cambia el diagrama y qué línea del texto produjo el cambio

**La idea clave:** Un buen laboratorio responde una pregunta concreta: se pide por lo que se mueve y por lo que debe verse cuando se mueve.

### 10. Ejemplo 5: formularios y encuestas

Andrea Salas, de mercadeo y sin formación técnica, pide una encuesta de satisfacción, un formulario de solicitud y un cuestionario con puntaje, y aprende a pedir sus controles, sus errores y su resumen.

- El pedido de Andrea: una encuesta corta para clientes que probaron un producto nuevo
- Las partes de un formulario: etiquetas, campos, ayuda, validación y botón de envío, con sus nombres exactos
- Qué tipo de control para qué pregunta: opción única, opción múltiple, escala, texto libre y lista desplegable
- Los estados que se olvidan: error, campo obligatorio, éxito y vacío
- Cuestionarios con puntaje: sumar, ponderar y mostrar un resultado que se explica
- El resumen para quien responde y para quien analiza: gráficos de las respuestas de ejemplo
- Recoger respuestas de otras personas: el almacenamiento compartido, quién puede ver qué y por qué no es lo mismo que una herramienta de encuestas
- Privacidad y el paso a una herramienta de formularios del mercado: qué preguntas no se hacen, dónde van los datos y cuándo la encuesta deja de ser un artefacto

**Laboratorios**

- Formulario con errores: rellena un formulario de solicitud con datos malos y mira los mensajes de error que pidió Andrea; luego cambia el prompt y mira cómo mejora
- Cuestionario con puntaje: cambia los pesos de las preguntas y mira cómo cambia el puntaje final y su interpretación

**Prácticas**

- Abre un formulario público cualquiera en el navegador y recorre sus campos con la tecla Tab y sin ratón. Qué observar: si el orden es lógico, si el foco se ve y qué le pedirías a Claude para mejorarlo

**La idea clave:** Un formulario se pide con sus controles, sus errores y su privacidad pensados: recoger respuestas reales exige una herramienta pensada para guardarlas.

### 11. Ejemplo 6: presentaciones y pequeñas herramientas internas

Andrea arma una presentación navegable y el equipo de Alimentos Ejemplo crea un comparador de proveedores, una lista de verificación y un generador de fichas de producto, con lo que cada una pide y cuándo dejan de bastar.

- La presentación como página: diapositivas navegables con teclado y sin descargar nada
- El prompt de Andrea: estructura, mensaje por diapositiva, estilo de la marca y datos reales
- Una idea por diapositiva, gráficos que se explican solos y notas del orador
- Presentación interactiva: un deslizador o un filtro que se mueve en vivo frente a la audiencia
- Exportar, imprimir y compartir: qué formatos hay y cuándo es mejor una presentación tradicional
- Pequeñas herramientas internas: un comparador de proveedores, una lista de verificación de lanzamiento y un generador de fichas de producto
- Pedir la herramienta con el flujo completo: entrada, regla y salida, con ejemplos de lo que debe y no debe hacer
- El problema de las herramientas que nadie mantiene: quién es el dueño, dónde vive el prompt y cada cuánto se revisa

**Laboratorios**

- Armador de presentación: arrastra las secciones, cambia el estilo y mira cómo se reconstruye la presentación de Andrea
- Comparador de proveedores: cambia los pesos de precio, plazo y calidad y mira el ranking cambiar; busca el peso en que el primero deja de ganar

**Prácticas**

- Abre dos presentaciones públicas hechas como páginas web y navégalas solo con el teclado. Qué observar: cuál se puede usar sin ratón y qué le pedirías a Claude para corregir la otra

**La idea clave:** Una herramienta interna pequeña se pide con su flujo completo y su dueño: lo que nadie mantiene se convierte en un riesgo.

## Parte 4 · Buenas prácticas y más allá del artefacto

Cómo se hace bien, cómo se pasa de un artefacto a un producto y cómo se combina Claude con otras herramientas.

### 12. Buenas prácticas: accesibilidad, celular, cálculos verificados y datos protegidos

La lista de revisión antes de compartir un artefacto: que se pueda usar con teclado y en celular, que los cálculos sean correctos, que no lleve datos confidenciales y que esté probado.

- La lista del piloto: revisar antes de despegar, siempre, aunque el artefacto parezca perfecto
- Accesibilidad: contraste, tamaño de texto, uso con teclado, foco visible, etiquetas y que no dependa solo del color (WCAG, *Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web)
- En el celular: diseño adaptable (*responsive*), controles táctiles y tablas que no se rompen
- Verificar los cálculos: casos conocidos, una segunda fuente y los extremos
- Datos confidenciales: qué no se pega, cómo anonimizar y qué dicen las políticas de la empresa sobre usar IA
- Textos que se inventan: cifras, fuentes y nombres que Claude puede equivocar, y cómo desconfiar a tiempo
- Probar con una persona nueva: la prueba de los cinco minutos
- Dejar constancia: fecha de los datos, versión del artefacto y quién lo revisó

**Laboratorios**

- Lista de revisión: sube un artefacto de ejemplo con diez defectos escondidos y marca los que encuentras; el laboratorio muestra cuáles faltan y cómo se detectan
- Contraste y color: cambia los colores de un tablero y mira la razón de contraste, el aspecto para daltonismo y el resultado en el celular

**Prácticas**

- Pasa un artefacto de este curso por un verificador público de contraste de color en el navegador y por la auditoría de accesibilidad de las herramientas del navegador. Qué observar: qué problemas encuentra y cuáles le pedirías a Claude que corrija

**La idea clave:** Un artefacto no se comparte hasta que se revisa: que se use con teclado y celular, que sus cuentas cierren y que no lleve datos que no deben salir.

### 13. Del artefacto al producto: repositorio, GitHub Pages y herramientas del equipo

Cuándo un artefacto deja de bastar y se pasa a un repositorio, a una página publicada o a una herramienta que el equipo mantiene, y qué cambia en cada paso.

- Del cuaderno de notas al libro publicado: el mismo contenido, otro nivel de responsabilidad
- Las señales de que ya no basta: más de una persona lo usa, los datos cambian, hay que guardar y hay que cuidarlo
- El repositorio de código (*repository*) y el control de versiones con Git: guardar la historia del artefacto
- GitHub Pages y otros alojamientos estáticos: publicar una página sin servidor
- Cuando hace falta un servidor: datos de usuarios, autenticación, bases de datos y permisos
- Herramientas del mercado que cubren el hueco: BI, formularios, hojas con automatización y plataformas sin código (*no-code*) como ejemplos
- Quién lo mantiene: dueño, revisión periódica, seguridad y fin de vida del artefacto
- El camino del curso: cómo se publican los cursos de esta biblioteca, desde un archivo fuente hasta la página

**Laboratorios**

- El árbol de decisión: responde cinco preguntas sobre tu artefacto (usuarios, datos, cambios, sensibilidad, mantenimiento) y mira el camino recomendado
- Línea de tiempo de un artefacto: avanza de la conversación al repositorio, a la página publicada y a la herramienta del equipo y mira qué responsabilidades aparecen en cada etapa

**Prácticas**

- Abre en el navegador el repositorio público de un proyecto pequeño en GitHub y mira sus archivos y su historial de cambios. Qué observar: qué archivo es la página, qué cambió en cada versión y quién lo hizo

**La idea clave:** Un artefacto sirve para probar la idea; cuando muchas personas dependen de él, se convierte en un producto y necesita dueño, versión y cuidado.

### 14. Claude con otras herramientas: proyectos, conectores y Claude Code

Una visión general de cómo se combinan los artefactos con proyectos, conectores y Claude Code, para saber qué existe y cuándo conviene cada cosa, sin entrar en detalle.

- La caja de herramientas: cada una resuelve un tipo distinto de trabajo
- Proyectos: un espacio con instrucciones y archivos que se reutilizan entre conversaciones
- Conectores: conectar Claude con otras aplicaciones de la empresa y qué cambia cuando los datos llegan solos, también dentro de un artefacto
- Claude Code: el agente que trabaja sobre los archivos y el repositorio desde la terminal, y cuándo conviene pasar a él
- Un mismo pedido en tres herramientas: el tablero de Tomás como artefacto, como proyecto y como código en un repositorio
- Automatización y agentes: del artefacto a un flujo que corre solo (a fondo en «Agentes personales» y «Plataforma agéntica empresarial»)
- Cómo cambia el trabajo con la IA: de escribir código a dirigir, revisar y decidir
- Gobierno: política de uso de IA, datos que salen de la empresa y trazabilidad (la parte de riesgos, en «IA responsable»)

**Laboratorios**

- ¿Cuál herramienta?: describe una tarea de Alimentos Ejemplo con cuatro preguntas (¿se repite?, ¿hay datos externos?, ¿hay archivos de código?, ¿lo usará más gente?) y mira la herramienta recomendada
- Mapa de la caja de herramientas: haz clic en artefacto, proyecto, conector y Claude Code y mira qué entra, qué sale y quién se encarga de qué en cada una

**Prácticas**

- Abre la documentación pública de Anthropic sobre proyectos y sobre Claude Code y la del Model Context Protocol (MCP, *protocolo de contexto de modelos*). Qué observar: qué problema dice resolver cada una y cuál usarías para el tablero de ventas

**La idea clave:** Los artefactos son la puerta de entrada: cuando la tarea se repite, usa datos externos o vive en un repositorio, otra herramienta de Claude se hace cargo.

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

---

# Cómo pedir un artefacto: propósito, datos, interacción y estilo

*Andrea Salas, de mercadeo, le escribe a Claude «hazme un tablero de ventas» y recibe una página llena de cifras que nadie le dio. Tomás Quintero le enseña a pedirlo con cuatro ingredientes: propósito, datos, interacción y estilo. Este capítulo muestra cómo se escribe un pedido que se puede construir, con los nombres exactos de las partes de una página, qué entra y qué sale, qué no debe hacer el artefacto, cómo darle datos y cómo dejar que Claude pregunte antes de construir. Termina con las plantillas de pedido de los ocho ejemplos del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html.

**Andrea Salas** es coordinadora de mercadeo de **Alimentos Ejemplo** y no tiene formación técnica. Quiere ver las ventas de noviembre en su reunión del lunes, así que abre Claude, el asistente de inteligencia artificial (*artificial intelligence*, IA) de Anthropic, y escribe una línea. El *prompt* (el texto que le escribes a la IA; en este curso también «pedido») dice:

### Prompt para la IA: Pedido vago (el que no hay que hacer)

```
Hazme un tablero de ventas.
```

Claude construye un **artefacto** (*artifact*), pero no el que Andrea imaginaba: un tablero azul con un total de US$12,4 millones, una meta de US$10 millones y un indicador de «satisfacción» que nadie pidió. Las cifras son inventadas, porque Andrea no le dio ninguna. **Tomás Quintero**, el analista de inteligencia de negocios (*Business Intelligence*, BI), mira la pantalla y no se sorprende: «No es que Claude se equivoque. Tú no le dijiste nada, y todo lo que no dices lo decide él». Este capítulo es lo que Tomás le explica a Andrea. En el [capítulo 1](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html) viste qué es un artefacto; aquí aprendes a pedirlo.

## El pedido al arquitecto: quién lo usará, para qué decisión y con qué datos, antes de hablar de colores

Cuando alguien contrata a un arquitecto, no empieza por el color de las paredes. El arquitecto pregunta quién va a vivir ahí, para qué la quieren y cómo es el terreno. Solo después se habla de acabados. Con un artefacto pasa lo mismo: lo primero es para quién es, qué decisión se toma con él y con qué cifras.

> **Imagínalo así.** El arquitecto. Un cliente que dice «hágame una casa bonita» recibe la casa que el arquitecto imaginó. Uno que cuenta quién vivirá, para qué y con qué terreno recibe la suya. Claude es el arquitecto: lo que no le cuentas, lo decide él.

Las tres preguntas del arquitecto, para un tablero, son éstas. **¿Quién lo usará?** Tomás y Valeria Saavedra, la directora financiera (*Chief Financial Officer*, CFO), que mira el tablero cada lunes. **¿Qué decisión toma con él?** Si el mes llega a la meta de US$8,5 millones. **¿Con qué datos?** Las ventas acumuladas al 20 de noviembre, US$5,50 millones, en un mes de 30 días. Con esas tres respuestas, Claude ya sabe qué mostrar, cuánto y por qué; los colores son lo de menos.

*Diagrama: **Lo primero que pregunta un arquitecto.** Tres tarjetas, de izquierda a derecha: ¿quién lo usará?, ¿qué decisión toma? y ¿con qué datos?, cada una con su pregunta del arquitecto y su respuesta en el tablero de Tomás. Una flecha baja hacia una barra atenuada: «Solo después: colores, orden de las piezas y estilo».* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-1))

## Los cuatro ingredientes: propósito, datos, interacción y estilo

Todo buen pedido de artefacto se arma con cuatro ingredientes. No hace falta un orden mágico ni palabras especiales: hace falta que estén.

1. **Propósito** (*purpose*): para quién es y qué decisión apoya. «Lo usará Tomás con Valeria Saavedra, la directora financiera, que mira el tablero cada lunes, para saber si noviembre llega a la meta.»
2. **Datos** (*data*): con qué cifras trabaja, y de dónde salen. «Usa datos de ejemplo (sintéticos) y dilo en la pantalla.»
3. **Interacción** (*interaction*): qué mueve la persona y qué se recalcula. «Un selector de Región que recalcule las tarjetas.»
4. **Estilo** (*style*): cómo se ve. «Verde de la marca, números grandes, sin adornos.»

*Diagrama: **Los cuatro ingredientes, con el tablero de Tomás.** Cuatro tarjetas arriba (propósito, datos, interacción y estilo), cada una con su pregunta y su ejemplo. Abajo, dos pedidos lado a lado: el vago («Hazme un tablero de ventas»), que deja las cuatro decisiones a Claude, y el preciso, que las toma todas.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-2))

Antes del pedido, cinco términos que aparecen en él y en los laboratorios. Una **tarjeta de indicador** (*KPI card*, de *Key Performance Indicator*, indicador clave de desempeño) es el recuadro que muestra un valor grande con su rótulo, como «Avance: 97,1 %». La **meta prorrateada** es la parte de la meta del mes que ya debería estar cumplida a la fecha de corte: 8,5 × 20 ÷ 30 = US$5,667 millones. El **ritmo de ejecución** (*run rate*) es la proyección de dónde cerraría el mes si las ventas siguen como van, y el **ritmo necesario** es lo que habría que vender por día en los días que quedan para llegar a la meta; el capítulo [6](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) los calcula, y aquí basta saber que son cifras que se calculan, no que se inventan. El **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*) es la utilidad antes de intereses, impuestos, depreciación y amortización, la cifra de utilidad del simulador de Valeria que verás más abajo.

Así se ve el pedido completo del tablero de ventas. Fíjate en que hay una línea por ingrediente y una quinta de **límites**, de la que se habla más adelante:

### Prompt para la IA: Tablero de ventas de noviembre: pedido completo

```
Constrúyeme un artefacto: un tablero de ventas de Alimentos Ejemplo, una empresa ficticia.

Propósito: lo usará Tomás Quintero, analista de inteligencia de negocios, y lo mira cada lunes Valeria Saavedra, la directora financiera, para saber si el mes llega a la meta de US$8,5 millones.

Datos: usa datos de ejemplo (sintéticos) y dilo en la pantalla con la frase «Datos de ejemplo». El mes tiene 30 días. Al 20 de noviembre, las ventas acumuladas son de US$5,50 millones.

Interacción: un selector de Región (Todas, Norte, Centro y Sur) que recalcule todas las tarjetas. Cuatro tarjetas de indicador: acumulado, avance contra la meta prorrateada, ritmo de ejecución y ritmo necesario por día. Un semáforo con texto, no solo con color: «En ritmo», «Atrasado» o «En riesgo».

Estilo: verde de la marca (#2E6B3A), mostaza (#E0A526) de acento, fondo crema (#FFF8EC), números grandes y sin adornos. Que se vea bien en el celular.

Límites: no guardes datos, no llames a ninguna otra dirección de internet y no agregues indicadores que no pedí. Si tienes que suponer algo, dilo en una nota al pie.
```

El laboratorio siguiente arma ese pedido con selectores y muestra, al lado, el artefacto que saldría. Prueba a **quitar** un ingrediente y mira qué decide Claude por ti.

> **Laboratorio interactivo: Armador de pedidos**
>
> Elige qué pides (tablero, simulador o encuesta) y combina los cuatro ingredientes: propósito, datos, interacción y estilo. El pedido se arma solo y, debajo, se dibuja el artefacto que saldría. Si dejas un ingrediente sin decir, Claude decide por ti: inventa cifras, agrega piezas que nadie pidió o elige colores al azar, y la lectura cuenta cuántas decisiones tomó él.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-lab-1

### Práctica (en el navegador): Tres versiones del mismo pedido

No necesitas Claude para esta práctica: solo un editor de texto (puede ser el bloc de notas, o un documento en el navegador) o una hoja de papel. Elige el tablero de ventas de Alimentos Ejemplo y escribe el mismo pedido en tres versiones: **una frase** («Hazme un tablero de ventas»), **un párrafo** (con lo que se te ocurra, sin orden) y **un párrafo con los cuatro ingredientes**, uno por línea y con sus rótulos. Después, para cada versión, escribe la lista de decisiones que Claude tendría que tomar por ti: quién lo usa, qué cifras muestra, qué se mueve y cómo se ve.

**Qué observar:** cuántas decisiones tomaría Claude por ti en cada versión. La frase debería dejar las cuatro; el párrafo sin orden, alguna; el de los cuatro ingredientes, ninguna. Observa también cuánto tardaste en escribir cada una: la tercera lleva unos minutos más, pero ahorra las rondas de corrección del capítulo 3.

## La nomenclatura que ahorra rondas: encabezado, tarjetas, pestañas, acordeón, ventana modal, deslizador (slider) y estados vacíos

Pedir bien también es nombrar bien. «Pon un menú ahí» puede ser un **menú desplegable** (*dropdown menu*), una barra de navegación o un menú hamburguesa; «una ventana» puede ser una **ventana modal** (*modal*) o una pestaña nueva del navegador. Cada palabra ambigua cuesta una ronda de corrección. Los nombres precisos son los del curso hermano [«Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/), y este capítulo los usa tal cual. Los que más se usan en un artefacto son:

| Parte (español) | En inglés | Qué es | Para qué sirve en un artefacto |
|---|---|---|---|
| **encabezado** | *header* | La franja de arriba, con el título | Dice qué es el tablero y lleva los filtros |
| **tarjeta** | *card* | Un recuadro con un valor y su rótulo | Mostrar un indicador |
| **selector** | *select* | Una lista que se abre para elegir una opción | Elegir la región o el escenario |
| **deslizador** | *slider* | Una barra con un tirador que se arrastra | Mover un valor dentro de un rango |
| **pestañas** | *tabs* | Rótulos que cambian el contenido de la misma zona | Pasar de «Resumen» a «Cómo se calcula» |
| **acordeón** | *accordion* | Filas que se abren y se cierran | Mostrar detalle solo cuando se pide |
| **ventana modal** | *modal* | Un cuadro que tapa la página y obliga a decidir | Confirmar algo importante |
| **panel deslizante** | *drawer* | Un panel que entra por un lado | Ayuda o detalle sin perder la página |
| **aviso emergente** | *toast* | Un mensaje corto que aparece y se va solo | «Datos actualizados» |
| **estado vacío** | *empty state* | Lo que se muestra cuando no hay nada | «Sin ventas para esta región» |
| **etiqueta del campo** | *label* | El texto fijo sobre un campo de texto | Decir qué se escribe ahí |

Para ver cada parte en una maqueta, mira la figura siguiente: un tablero de Alimentos Ejemplo con ocho partes numeradas y su nombre en español y en inglés.

*Diagrama: **Las partes de un tablero, con sus nombres.** Una maqueta de tablero con ocho partes numeradas, y a la derecha la leyenda: 1 encabezado (*header*), 2 selector (*select*), 3 tarjeta de indicador (*KPI card*), 4 deslizador (*slider*), 5 pestañas (*tabs*), 6 acordeón (*accordion*), 7 estado vacío (*empty state*) y 8 aviso emergente (*toast*).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-3))

No hace falta memorizarlas: basta que reconozcas la parte cuando la ves y la nombres cuando pidas. El laboratorio siguiente es el entrenamiento. Tiene diez pedidos vagos, cada uno con tres reescrituras posibles: una vaga, una que casi acierta pero con el nombre equivocado y una exacta. Al elegir una, el laboratorio muestra el artefacto que saldría.

> **Laboratorio interactivo: Vago contra preciso**
>
> Elige uno de los diez pedidos vagos y escoge una de las tres reescrituras. Debajo se dibuja el artefacto que saldría con esa versión, y la lectura te dice qué nombre confundió o qué precisión faltó. Pulsa «Mostrar las tres versiones juntas» para compararlas lado a lado.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-lab-2

Los capítulos del curso hermano explican cada una con detalle: las tarjetas, las pestañas y el acordeón están en el [capítulo 4](https://aaramirez.github.io/anatomia-de-una-pagina-web/04-mostrar-contenido.html); la ventana modal, el panel deslizante y el aviso emergente, en el [5](https://aaramirez.github.io/anatomia-de-una-pagina-web/05-capas-y-avisos.html); los campos, las etiquetas y el deslizador, en el [7](https://aaramirez.github.io/anatomia-de-una-pagina-web/07-formularios.html), y el estado vacío, en el [8](https://aaramirez.github.io/anatomia-de-una-pagina-web/08-los-estados.html).

### Práctica (en el navegador): Aprende los nombres en un catálogo público

Abre el catálogo de componentes del [sistema de diseño del gobierno del Reino Unido](https://design-system.service.gov.uk/components/) (está en inglés). No escribes ni envías nada: solo miras.

1. Busca cuatro de las partes de la tabla anterior (por ejemplo, *accordion*, *tabs*, *select* y *button*) y anota cómo se llama cada una allí.
2. Elige una y mira sus ejemplos: ¿qué se ve cuando está cerrada y qué cuando está abierta?
3. Escribe, para esa pieza, una frase de pedido para Alimentos Ejemplo usando el nombre exacto: componente, dónde va, qué cambia y qué no se toca.

**Qué observar:** que los nombres del catálogo coinciden con los de este curso (en inglés) y que cada pieza se describe con un estado inicial, como «cerrado al inicio». Ese dato es el que suele faltar en un pedido vago.

## Qué entra y qué sale: cuáles son las entradas que mueve la persona y cuáles los resultados que se recalculan

Un artefacto interactivo es, en el fondo, una máquina de tres partes. Las **entradas** (*inputs*) son lo que mueve la persona: un deslizador, un selector, una casilla, un campo de texto. Las **reglas** son las cuentas que el artefacto aplica. Las **salidas** (*outputs*) son los resultados que se recalculan solos: tarjetas, gráficos, un semáforo.

Pensar en esas tres partes ayuda a pedir. Si no dices cuáles son las entradas, Claude elige cuáles mover; si no dices las reglas, las inventa; si no dices las salidas, muestra las que se le ocurren. Veamos el simulador de **Valeria Saavedra**, la directora financiera, que quiere saber qué pasa con el EBITDA si sube el precio. Los datos de Alimentos Ejemplo: 2.000.000 de unidades al año a US$50, un costo variable de US$25,50 por unidad y costos fijos de US$29 millones. La **elasticidad** (*elasticity*) es cuánto cambia el volumen cuando cambia el precio: con −1,5, un aumento de precio de 5 % baja el volumen 7,5 %.

- **Entradas:** un deslizador de precio y un selector de escenario.
- **Reglas:** volumen nuevo = 2,0 millones × (1 + elasticidad × cambio de precio); EBITDA = unidades × (precio − 25,50) − 29 millones.
- **Salidas:** el volumen, la contribución por unidad y el EBITDA.

Con el precio en +5 % (US$52,50) y el escenario base, el volumen es de 1.850.000 unidades y el EBITDA, de US$20,95 millones. Ese número sirve de **control**: si Claude entrega otro, algo está mal en las reglas.

*Diagrama: **Qué entra, qué se aplica y qué sale.** Tres columnas unidas por flechas. Entradas: un deslizador de precio (+5 %, US$52,50), un selector de escenario (base, elasticidad −1,5) y una casilla para mostrar las fórmulas. Reglas: la fórmula del volumen y la del EBITDA. Salidas: volumen de 1.850.000 (−7,5 %), EBITDA de US$20,95 M y contribución por unidad de US$27,00. Debajo, los límites de cada entrada.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-4))

Pedir los **límites razonables** de cada entrada evita resultados absurdos: «el precio entre US$45 y US$55, y la elasticidad entre −2,0 y −1,0». Sin límite, alguien puede escribir un precio negativo y el artefacto lo calcula sin quejarse. El capítulo [8](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html) desarrolla este simulador completo.

## Pedir lo que no se quiere: límites, lo que no debe hacer y los supuestos que Claude debe declarar

Un pedido completo dice también lo que **no** debe pasar. Así como un contrato tiene cláusulas de exclusión, un buen pedido tiene una línea de **límites**. Los que más se usan:

| Quieres evitar… | Escríbelo así |
|---|---|
| Cifras inventadas | «No inventes cifras: si falta un dato, pregúntame» |
| Piezas que no pediste | «No agregues indicadores, gráficos ni secciones que no pedí» |
| Datos guardados sin querer | «No guardes datos entre visitas» |
| Llamadas a otros sitios | «No cargues nada de otras direcciones de internet» |
| Datos sensibles en la pantalla | «No pidas nombre, correo ni documento de identidad» |
| Resultados sin respaldo | «Muestra las fórmulas en una pestaña «Cómo se calcula»» |

Y una cláusula especial: los **supuestos** (*assumptions*). Cuando a Claude le falta información, supone algo y sigue. Pedirle que **declare sus supuestos** convierte esas decisiones silenciosas en una nota que puedes revisar: «Si tienes que suponer algo, lista los supuestos en una nota al pie». Es la diferencia entre descubrir una semana después que el mes se calculó con 31 días, o leerlo en el primer minuto: «Supuesto: noviembre tiene 30 días».

El almacenamiento persistente y las llamadas a otras direcciones tienen reglas propias: se tratan en los capítulos [4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) y [5](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html). Aquí lo que importa es que el pedido los **nombre**.

## Pegar datos, subir archivos y usar datos de ejemplo con la advertencia clara de que son de ejemplo

Un artefacto sin datos inventa los suyos. Hay tres maneras de dárselos:

- **Pegarlos en el pedido**: una tabla pequeña o unas pocas líneas de texto.
- **Subir un archivo**: según la ayuda de Anthropic, se pueden subir imágenes, PDF (*Portable Document Format*, formato de documento portátil) y hojas de cálculo guardadas como CSV (*Comma-Separated Values*, valores separados por comas) (fuente: [qué son los artefactos](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)).
- **Usar datos de ejemplo**: cifras inventadas pero realistas, para probar la herramienta sin exponer nada.

Con datos pegados, el pedido se ve así:

### Prompt para la IA: Datos de ejemplo pegados en el pedido

```
Estos son los datos del tablero. Son de ejemplo (sintéticos), no reales:

Meta del mes de noviembre: 8.500.000 dólares.
Fecha de corte: 20 de noviembre, de un mes de 30 días.
Ventas acumuladas a esa fecha: 5.500.000 dólares.
Reparto por región: Norte 40 %, Centro 35 %, Sur 25 %.

Usa solo estos datos. Muestra en la pantalla la frase «Datos de ejemplo». Si falta algo, pregúntame.
```

Dos reglas valen siempre. Primera: **los datos de ejemplo se llaman de ejemplo**, en el pedido y en la pantalla, para que nadie confunda una cifra inventada con una real. Segunda: **no pegues datos reales de tu empresa** sin saber qué permite su política de uso de IA; los ejemplos de este curso son sintéticos para que puedas practicar sin ese riesgo, y el capítulo [12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) tiene la lista de lo que no se pega. Cómo limpiar y verificar los datos, y cómo se conservan entre una visita y otra, es el tema del capítulo [4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html).

## Dejar que Claude pregunte: pedir primero las dudas, luego el artefacto

Hay pedidos que cuesta completar. Andrea, por ejemplo, quiere una encuesta de satisfacción y no sabe todavía qué preguntarle a los clientes. En ese caso no hace falta adivinar: se le pide a Claude que **pregunte primero**. Es lo que haría un buen arquitecto en la primera reunión.

### Prompt para la IA: Pedir las dudas antes de construir

```
Quiero una encuesta de satisfacción para clientes que probaron las Arvejas en conserva de Alimentos Ejemplo. Antes de construir nada, hazme las preguntas que necesites (máximo cinco): quién la responde, qué decisión quiero tomar con los resultados, qué tipo de preguntas conviene y si usamos datos de ejemplo. Espera mis respuestas y después construye el artefacto. Al construirlo, lista los supuestos que hayas hecho.
```

*Diagrama: **Primero las dudas, luego el artefacto.** Dos participantes, Andrea y Claude, y cuatro mensajes numerados: 1, Andrea pide una encuesta de satisfacción; 2, Claude no construye todavía y hace cuatro preguntas (quién la responde, qué quiere decidir, qué tipo de preguntas, si habrá datos de ejemplo); 3, Andrea responde; 4, Claude declara sus supuestos y construye. Al final, el artefacto listo para probar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html#02-diagrama-5))

La técnica sirve cuando no sabes qué ingrediente falta. Las preguntas de Claude son, en efecto, la lista de ingredientes sin decir. Si tus respuestas son cortas («para clientes, para decidir si lanzamos más sabores, de ejemplo»), el artefacto sale mejor que si hubieras escrito un párrafo largo sin orden. Y es un buen momento para pedir lo que no quieres: «No pidas nombre ni correo».

## Las plantillas de prompt del curso: una por tipo de ejemplo

El tablero ya tiene su plantilla (el pedido completo de arriba). Las siguientes son las de los otros siete ejemplos del curso. Cópialas, cambia los datos de Alimentos Ejemplo por los de ejemplo que quieras y úsalas como punto de partida: cada una tiene las cuatro líneas (propósito, datos, interacción y estilo) y los límites. Se verán completas, con sus iteraciones y sus errores, en los capítulos de la galería.

### Prompt para la IA: Plantilla 2: árbol de valor navegable (capítulo 7)

```
Constrúyeme un artefacto: un árbol de valor de Alimentos Ejemplo, con datos de ejemplo en millones de dólares.

Propósito: lo usará Valeria Saavedra, directora financiera, para ver cómo un cambio en un costo llega al EBITDA.

Datos, como lista de nodos con su nombre, su padre, su fórmula y su valor: EBITDA 20 = Ingresos 100 − COGS (*Cost of Goods Sold*, costo de lo vendido) 60 − OPEX (*Operating Expenses*, gastos operativos) 20. Ingresos = 2,0 millones de unidades × US$50. El costo de lo vendido = variable 51 (material 27 + otros variables 24) + fijo 9. Los gastos operativos = 20.

Interacción: ramas que se expanden y se contraen; al elegir un nodo, un panel deslizante (*drawer*) con su fórmula; un campo con etiqueta para cambiar el costo del material por unidad (US$13,50) y ver el efecto en el EBITDA.

Estilo: verde de la marca, texto grande, el nodo elegido resaltado.

Límites: que las ramas sumen el valor del tronco; no inventes nodos; declara los supuestos.
```

### Prompt para la IA: Plantilla 3: simulador de precio y volumen (capítulo 8)

```
Constrúyeme un artefacto: un simulador de precio y volumen de Alimentos Ejemplo.

Propósito: lo usará Valeria Saavedra para decidir si conviene subir el precio.

Datos de ejemplo: 2.000.000 de unidades a US$50; costo variable de US$25,50 por unidad; costos fijos de US$29 millones; elasticidad −1,5.

Interacción: un deslizador de precio entre US$45 y US$55; un selector de escenario (pesimista −2,0, base −1,5, optimista −1,0); resultados de volumen, contribución por unidad y EBITDA; una pestaña «Cómo se calcula» con las fórmulas.

Control: con el precio en US$52,50 y el escenario base, el EBITDA debe dar US$20,95 millones. Si no da, avísame.

Estilo: verde de la marca, números grandes. Límites: no guardes datos.
```

### Prompt para la IA: Plantilla 4: calculadora de retorno de una inversión (capítulo 8)

```
Constrúyeme un artefacto: una calculadora de valor presente neto (*net present value*, VPN) y tasa interna de retorno (*internal rate of return*, TIR) para una línea de envasado nueva de Alimentos Ejemplo.

Propósito: Valeria Saavedra decidirá si conviene la inversión.

Datos de ejemplo: inversión de US$2,0 millones en el año 0; flujos de 0,6; 0,7; 0,8; 0,8 y 0,7 millones en los años 1 a 5; tasa de descuento de 12 %.

Interacción: una tabla con los flujos editables (campos de texto con etiqueta del campo), la tasa en un deslizador, y resultados de VPN, TIR y años de recuperación.

Control: con esos datos el VPN debe dar US$0,569 millones, la TIR 22,5 % y la recuperación 2,9 años.

Límites: si los flujos no cambian de signo, muestra un aviso en lugar de una TIR; declara los supuestos.
```

### Prompt para la IA: Plantilla 5: diagrama del proceso de compras (capítulo 9)

```
Constrúyeme un artefacto: un diagrama del proceso de compras de Alimentos Ejemplo con seis pasos: solicitud de compra, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago.

Propósito: lo mostrará Sebastián Prieto, gerente de compras, en la reunión del lunes.

Datos: el dueño y el indicador de cada paso; invéntalos como datos de ejemplo y márcalos así.

Interacción: al hacer clic en un paso, un panel deslizante con su dueño y su indicador; el paso elegido resaltado y el camino que lleva hasta él.

Estilo: cajas y flechas, texto grande, sin depender solo del color, con texto alternativo para el lector de pantalla.
```

### Prompt para la IA: Plantilla 6: encuesta de satisfacción (capítulo 10)

```
Constrúyeme un artefacto: una encuesta de satisfacción para clientes que probaron las Arvejas en conserva de Alimentos Ejemplo.

Propósito: la usará Andrea Salas, de mercadeo, para decidir si se lanzan más sabores.

Datos: respuestas de ejemplo (sintéticas); márcalo en la pantalla.

Interacción: sabor del 1 al 5 con botones de opción; «¿Volvería a comprarlas?» con Sí y No; un comentario libre en un campo de texto con etiqueta del campo; un botón principal «Enviar respuestas». Estados: error si falta una respuesta obligatoria y aviso de éxito al enviar.

Límites: no pidas nombre, correo ni edad.
```

### Prompt para la IA: Plantilla 7: presentación navegable (capítulo 11)

```
Constrúyeme un artefacto: una presentación de seis diapositivas, que se recorra con las flechas del teclado, sobre el lanzamiento de las Arvejas en conserva de Alimentos Ejemplo.

Propósito: la presentará Andrea Salas en la reunión de mercadeo.

Datos: usa datos de ejemplo y márcalos así. Una idea por diapositiva y un título que diga la conclusión.

Interacción: flechas del teclado y botones «Anterior» y «Siguiente»; un contador «3 de 6»; notas del orador que se muestren u oculten.

Estilo: verde de la marca, texto grande, fondo crema.
```

### Prompt para la IA: Plantilla 8: comparador de proveedores (capítulo 11)

```
Constrúyeme un artefacto: un comparador de tres proveedores de avena de Alimentos Ejemplo: Granos del Valle, Cereales Andinos y AgroSur.

Propósito: lo usará Sebastián Prieto, gerente de compras, para elegir proveedor.

Datos: una tabla editable con puntajes de 1 a 10 en precio, plazo de entrega y calidad (te los doy yo; si faltan, usa datos de ejemplo y márcalos así).

Interacción: tres deslizadores de peso que siempre sumen 100 % (precio 50 %, plazo 30 %, calidad 20 % al inicio); un ranking que se recalcule al moverlos; una explicación de cómo se calcula el puntaje.

Límites: no inventes proveedores ni cifras; declara los supuestos.
```

Las ocho plantillas tienen la misma forma, y esa es la idea: aprender a pedir una vez y reutilizar el patrón. En el [capítulo 3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) verás qué hacer cuando el resultado no es del todo lo que querías: un cambio pequeño por vez, y guardar el prompt como la fuente real del artefacto.

La idea clave: **Un buen pedido dice para quién es, con qué datos, qué se mueve y cómo se ve, y usa los nombres exactos de las partes de la página.**

### Pruébate

- **Andrea escribe «hazme un tablero de ventas». ¿Qué ingredientes le faltan y qué hace Claude con ellos?**
  Respuesta: Le faltan los cuatro: propósito (quién y para qué decisión), datos (con qué cifras), interacción (qué se mueve) y estilo (cómo se ve). Lo que no se dice, Claude lo decide: por eso salieron cifras inventadas, un indicador que nadie pidió y colores al azar.
- **¿Por qué «una ventana» es una palabra ambigua en un pedido?**
  Respuesta: Puede ser una ventana modal (que tapa la página), un panel deslizante o una pestaña nueva del navegador. Cada una se comporta distinto; el nombre exacto elimina la ronda de corrección.
- **En el simulador de Valeria, ¿cuáles son las entradas, las reglas y las salidas?**
  Respuesta: Entradas: el deslizador de precio y el selector de escenario. Reglas: volumen = 2,0 M × (1 + elasticidad × cambio de precio) y EBITDA = unidades × (precio − 25,50) − 29 M. Salidas: volumen, contribución por unidad y EBITDA. Con +5 % de precio y escenario base, 1.850.000 unidades y EBITDA de US$20,95 M.
- **¿Para qué sirve pedir que Claude declare sus supuestos?**
  Respuesta: Para que las decisiones que toma en silencio queden escritas y se puedan revisar. Así se descubre en el primer minuto, y no una semana después, que el mes se calculó con 31 días o que se supuso un costo que nadie dio.
- **¿Cuándo conviene pedirle a Claude que pregunte antes de construir?**
  Respuesta: Cuando no sabes qué ingrediente falta o el pedido es nuevo, como la encuesta de Andrea. Sus preguntas son la lista de ingredientes sin decir.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿De qué depende que una elasticidad sea −1,5 y no −0,5, y cómo se estima con datos reales?
   Pista: busca «cómo se estima la elasticidad precio de la demanda».
2. ¿Qué es la **tasa de descuento** y por qué con 12 % un dólar de dentro de cinco años vale menos hoy?
   Pista: busca «tasa de descuento valor del dinero en el tiempo».
3. ¿Qué es la **ventana de contexto** (*context window*) de un modelo de lenguaje y por qué un pedido muy largo puede perder detalles?
   Pista: busca «context window de un modelo de lenguaje, explicación».
4. ¿Qué es un **semáforo de indicadores** y por qué se recomienda acompañar el color con una palabra?
   Pista: busca «no depender solo del color, accesibilidad».
5. ¿Qué es un **encargo de diseño** (*design brief*) y qué partes tiene?
   Pista: busca «design brief qué incluye».

### Para saber más

- [Ayuda de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · referencia
- [«Anatomía de una página web»: capítulo 16, pedirle cambios a la IA](https://aaramirez.github.io/anatomia-de-una-pagina-web/16-pedirle-cambios-a-la-ia.html) · curso hermano
- [Sistema de diseño del gobierno del Reino Unido: componentes (inglés)](https://design-system.service.gov.uk/components/) · catálogo
- [«IA generativa»: cómo escribir buenos pedidos](https://aaramirez.github.io/ia-generativa/) · curso hermano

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

---

# Ejemplo 1: un tablero de indicadores con ritmo y proyección

*Es 20 de noviembre y Valeria Saavedra le pregunta a Tomás Quintero si el mes va a cerrar en la meta de US$8,5 millones. Tomás no quiere responder de memoria: le pide a Claude un tablero de ventas con avance contra la meta, ritmo necesario y proyección al cierre, y lo mejora en seis iteraciones. Este capítulo muestra cada prompt, cada resultado y cada error, con las cuentas a la vista para poder verificarlas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html.

Es **20 de noviembre** y **Valeria Saavedra**, la directora financiera de **Alimentos Ejemplo**, le hace a **Tomás Quintero** la pregunta de siempre: «¿Vamos a llegar a la meta del mes?». La meta son US$8,5 millones. Tomás tiene el archivo con las ventas de los primeros 20 días y no quiere responder con una cifra a ojo; quiere una pantalla, un **artefacto** (*artifact*: la página interactiva que Claude construye y que se abre junto a la conversación), que Valeria pueda abrir cuando quiera y que le diga **cuánto llevamos, cuánto deberíamos llevar, a qué ritmo hay que vender y dónde cerraríamos**. Es el momento de poner en práctica lo que viste en los [capítulos 2](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html) (cómo pedir) y [3](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) (cómo iterar) con los datos del [capítulo 4](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html). Todos los datos son sintéticos (inventados), y así se dice en el propio tablero.

## El pedido de Tomás: avance, ritmo y proyección al cierre del mes, en una sola pantalla

Para entender qué le está pidiendo Valeria, piensa en un viaje en carretera. Debes recorrer 8,5 millones de kilómetros (dólares) en 30 días. Hoy es el día 20 y llevas 5,5 millones. ¿Vas bien? Depende de tres preguntas distintas:

- **¿Dónde debería ir ya?** Si vas a velocidad constante, en el día 20 deberías llevar dos tercios del camino: 5,667 millones. Esa es la **meta prorrateada** (*prorated target*): la parte de la meta que corresponde a los días transcurridos.
- **¿A qué velocidad tengo que ir de ahora en adelante?** Te faltan 3,0 millones en 10 días: 300 mil por día. Es el **ritmo necesario** (*required run rate*).
- **¿Dónde llego si sigo igual?** Si mantienes tu promedio de 275 mil por día, llegarás a 8,25 millones. Es el **ritmo de ejecución** (*run rate*) y su resultado es la **proyección al cierre** (*end-of-period projection*).

> **Imagínalo así.** Un tablero de ventas contra una meta mensual es el tablero de un auto en carretera: el kilometraje es lo acumulado, el kilometraje que «deberías llevar» a esta hora es la meta prorrateada, la velocidad que necesitas para llegar a tiempo es el ritmo necesario y la hora estimada de llegada es la proyección. Nadie conduce con un solo indicador.

*Diagrama: **Anatomía del tablero de Tomás.** Una maqueta rotulada de «Ventas · noviembre 2026»: arriba, el encabezado con el título y el filtro Región (Todas, Norte, Centro, Sur) y la línea «Datos al 20 de noviembre». Debajo, una fila de **tarjetas de indicador** (*KPI cards*: recuadros que muestran una cifra importante con su contexto): Acumulado, Meta prorrateada, Avance con su estado en texto, Ritmo necesario y Proyección al cierre. Abajo, el gráfico de barras por día con la línea de la meta, y un pie con «Cómo se calcula» y «Datos de ejemplo». Cada parte lleva un número y su nombre.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-1))

Todo eso cabe en una pantalla si se piensa antes qué decisión apoya: la que Valeria debe tomar es «¿hay que mover algo (promociones, un pedido grande, una campaña de Andrea) para llegar a la meta?». Un buen tablero no responde «¡cuántos datos!», responde «sí, hay que mover algo» o «no, vamos bien».

## El pedido inicial (*prompt*) y la primera versión: qué salió bien y qué no

Tomás sigue la plantilla del capítulo 2: propósito, datos, interacción y estilo, con los nombres de las partes de la página. Sube el archivo **CSV** (*Comma-Separated Values*, valores separados por comas) con 60 filas (20 días por tres regiones), se asegura de que Claude lo entendió (capítulo 4) y pide:

### Prompt para la IA: Prompt inicial: el tablero de ventas

```
Crea un artefacto con un tablero de ventas para Alimentos Ejemplo, titulado «Ventas · noviembre 2026». Lo va a mirar Valeria Saavedra, la directora financiera, para decidir si hay que mover algo para llegar a la meta del mes. Usa el CSV que subí (son datos sintéticos de ejemplo, con las columnas fecha, region y ventas_usd). La meta del mes es US$8,5 millones y el mes tiene 30 días. Muestra una tarjeta de indicador con las ventas acumuladas, la meta y el porcentaje de avance, un gráfico de barras con las ventas por día y un filtro de región (Todas, Norte, Centro, Sur). Debajo del título escribe «Datos de ejemplo, no son cifras reales». Antes de construir, dime cuántas filas leíste y cuánto suman las ventas.
```

Claude responde: «Leí 60 filas, de la región Norte, Centro y Sur, del 1 al 20 de noviembre, y las ventas suman US$5.500.000». Coincide con la cifra de control de Tomás y construye la primera versión. Estas son las cosas que salieron **bien**: el título y la advertencia de datos de ejemplo, el filtro con las cuatro opciones, el gráfico de barras por día y la tarjeta con el acumulado, US$5,50 M.

Y esta es la que salió **mal**, sin que nadie se equivocara: la tarjeta de avance dice **64,7 %** en rojo. Es 5,5 dividido entre 8,5, una cuenta perfecta. El problema es la comparación: se está midiendo lo que llevamos a mitad de camino contra la meta de todo el camino. Si Valeria ve ese 64,7 % en rojo sin más, entra en pánico un 20 de noviembre en que las ventas van a un ritmo razonable. **La cifra es correcta y es engañosa**, que es peor que una cifra equivocada.

Es el aprendizaje más importante del capítulo: Claude hizo lo que se le pidió («el porcentaje de avance»), no lo que Tomás quería («el avance contra lo que correspondía a estas alturas»). Esa diferencia entre lo que se pide y lo que se quiere es la razón de las iteraciones.

## Las tarjetas de indicador (KPI cards): valor, meta, avance y semáforo con significado, no solo con color

Una **tarjeta de indicador**, que ya viste en la maqueta, es un recuadro que muestra un número importante con su contexto. Su nombre en inglés, *KPI card*, viene de *Key Performance Indicator* (indicador clave de desempeño). Una buena tarjeta responde cuatro preguntas sin que nadie tenga que preguntar:

1. **¿Qué es?** La etiqueta («Avance contra la meta prorrateada»).
2. **¿Cuánto vale?** El valor grande («97,1 %»).
3. **¿Contra qué se compara?** La referencia («meta prorrateada: US$5,667 M»).
4. **¿Es bueno o malo?** El estado, escrito («Atrasado») y no solo coloreado.

El **semáforo** debe tener **significado** y **texto**. Las reglas que Tomás fija para el curso son:

| Estado | Condición | Texto de la tarjeta |
|---|---|---|
| Verde | avance ≥ 100 % | **En ritmo** |
| Ámbar | avance entre 95 % y 100 % | **Atrasado** |
| Rojo | avance menor que 95 % | **En riesgo** |

Decir el texto importa por dos razones. La primera: hay personas que no distinguen bien ciertos colores, y cualquiera los ve peor en una pantalla con reflejos o impresa en blanco y negro. La segunda: un color suelto no dice **qué hacer**. «Atrasado» sí lo dice. El [capítulo 13 de «Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) trata el color como único portador de información.

*Diagrama: **El semáforo: así no y así sí.** A la izquierda, «así no»: una tarjeta de avance con un círculo rojo y el número 64,7 %, sin etiqueta ni referencia. A la derecha, «así sí»: la tarjeta con la etiqueta «Avance contra la meta prorrateada», el valor 97,1 %, la referencia «Meta prorrateada US$5,667 M» y un recuadro ámbar con el texto «Atrasado» y un ícono. Debajo, la tabla de reglas: En ritmo con 100 % o más, Atrasado de 95 % a menos de 100 % y En riesgo por debajo de 95 %.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-2))

## El ritmo: avance contra meta prorrateada y ritmo necesario por día para cumplir (run rate, ritmo de ejecución)

Aquí están todas las cuentas del tablero. Los datos de entrada son **cuatro**: el acumulado, los días transcurridos, los días del mes y la meta. De ahí salen todas las cifras:

| Cifra | Cuenta | Resultado el día 20 |
|---|---|---|
| Meta prorrateada | 8,5 M × 20 ÷ 30 | **US$5,667 M** |
| Avance | 5,50 M ÷ 5,667 M | **97,1 %** (vas US$167 mil por debajo) |
| Promedio diario | 5,50 M ÷ 20 | **US$275 mil** |
| Ritmo necesario | (8,5 M − 5,50 M) ÷ 10 días que quedan | **US$300 mil por día** |
| Proyección al cierre | 5,50 M ÷ 20 × 30 | **US$8,25 M** (97,1 % de la meta) |

*Diagrama: **De cuatro datos a cinco cifras.** A la izquierda, cuatro cajas de entrada: acumulado US$5,50 M, días transcurridos 20, días del mes 30 y meta US$8,5 M. Flechas que se ramifican hacia cinco cajas de resultado, cada una con su cuenta: meta prorrateada (meta × transcurridos ÷ mes), avance (acumulado ÷ prorrateada), promedio diario (acumulado ÷ transcurridos), ritmo necesario ((meta − acumulado) ÷ días que quedan) y proyección (promedio diario × días del mes). A la derecha, el estado en texto que sale del avance.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-3))

Lee la tabla con calma: es la que Tomás pegará en su pedido para que Claude no tenga que adivinar ninguna fórmula. Fíjate en que el avance (97,1 %) y la proyección como porcentaje de la meta (97,1 %) son **el mismo número**: no es casualidad. Proyectar con el promedio diario es lo mismo que suponer que lo que falta se vende al ritmo de lo vendido, así que ambos cocientes coinciden.

Una nota sobre «ritmo»: la frase puede significar dos cosas distintas, y por eso el tablero muestra las dos. El **ritmo de ejecución** (*run rate*) es lo que llevas hecho por día; el **ritmo necesario** es lo que **tendrás** que hacer por día. Si el segundo es mayor que el primero (300 mil contra 275 mil), hay que acelerar. Eso es lo que Valeria necesita ver.

> **Laboratorio interactivo: Tablero en vivo**
>
> Mueve el día de corte y los datos de ventas de Alimentos Ejemplo (sintéticos) y mira cómo se actualizan el avance, el ritmo necesario, el semáforo y la proyección al cierre. Cambia el filtro de región y las ventas del último día. En el día 20 deberías ver las cifras de la tabla de arriba.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-lab-1

## La proyección lineal y el aviso sobre qué tan confiable es, qué supone y cuándo no vale

La proyección de la tabla se llama **lineal** porque supone una línea recta: cada día que falta se venderá, en promedio, lo mismo que el promedio de los días ya transcurridos. Es la más simple y la más usada, y sirve como primera respuesta. Pero **no es una predicción**: es una cuenta que depende de un supuesto. El tablero debe decirlo, y Tomás lo pide así: debajo de la tarjeta, en letra pequeña, «Supone que los días que faltan se venderá lo mismo que el promedio de los días transcurridos».

¿Qué tan confiable es? El propio mes de Tomás lo muestra. Mira cómo habría cambiado la proyección según el día en que se calculara:

| Día de corte | Acumulado | Proyección al cierre | Frente a la meta |
|---|---|---|---|
| 5 | US$1,38 M | US$8,28 M | 97,4 % |
| 10 | US$2,71 M | US$8,13 M | 95,6 % |
| 15 | US$4,02 M | US$8,04 M | 94,6 % |
| 20 | US$5,50 M | US$8,25 M | 97,1 % |
| 25 | US$6,91 M | US$8,29 M | 97,5 % |
| 30 (cierre) | US$8,30 M | US$8,30 M | 97,6 % |

La proyección se movió entre 8,04 y 8,30 millones: poco, porque las ventas de este mes son bastante parejas. Aun así, el día 15 el tablero habría mostrado «En riesgo» (94,6 %) y el cierre fue «Atrasado» (97,6 %): el semáforo dependió del día en que se mirara. En un mes con picos, promociones o un cierre fuerte, la diferencia sería mayor.

*Diagrama: **Acumulado, meta prorrateada y proyección.** Un gráfico de líneas del 1 al 30 de noviembre: la línea sólida del acumulado hasta el día 20 (US$5,50 M), la línea punteada de la meta prorrateada (recta hasta US$8,5 M al día 30), una línea de trazos que continúa el acumulado con el promedio diario hasta US$8,25 M (la proyección) y la línea real de los últimos 10 días hasta US$8,30 M. Una marca vertical en el día 20 y una flecha que muestra los US$167 mil de diferencia con la meta prorrateada.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-4))

Los casos en que la proyección lineal **no vale** son los que conviene advertir en el tablero:

- **Pocos días de datos.** Con tres días, cualquier pico se multiplica por diez.
- **Días que no se parecen.** Si los fines de semana se vende menos, un mes que empieza en lunes y otro que termina en sábado se proyectan distinto, aunque vendan igual.
- **Cambios que ya se saben.** Una promoción que empieza el día 25, un cierre de fábrica, un pedido grande que entra o no entra. La línea recta no sabe nada de eso.
- **Un dato malo.** Un día duplicado en el archivo infla el promedio y, con él, la proyección.

Por eso el tablero de Tomás escribe cómo se calcula, rotula la tarjeta como «Proyección lineal» y deja la decisión a Valeria. Es la diferencia entre mostrar un número y entregar una conclusión.

## Filtros, periodo y estado vacío, y seis iteraciones: de «hazlo más claro» a pedidos precisos, con el resultado de cada una

Con la primera versión en la mano, Tomás itera. Es el ciclo del capítulo 3: **un cambio por pedido, mirar, aprobar, seguir**. Estas son las seis iteraciones, con su pedido y su resultado, sin atajos.

*Diagrama: **Las seis iteraciones del tablero.** Una línea de tiempo con siete puntos: la versión 1 (prompt inicial) y las iteraciones 1 a 6. Debajo de cada punto, el cambio pedido y el resultado: 1 «Hazlo más claro» (cambió el estilo, no el problema), 2 meta prorrateada (avance 97,1 %), 3 ritmo necesario (US$300 mil por día), 4 proyección con su aviso (US$8,25 M), 5 semáforo con texto (Atrasado), 6 filtro de región y estado vacío. Una marca roja al principio, en el 64,7 %, y una verde al final.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-5))

**Iteración 1: el pedido vago.** Tomás ve el 64,7 % rojo y escribe lo primero que se le ocurre:

### Prompt para la IA: Iteración 1: «Hazlo más claro»

```
Hazlo más claro.
```

Resultado: Claude agranda las letras, aumenta el espacio entre las tarjetas y cambia un poco la paleta. El 64,7 % en rojo sigue ahí, ahora más legible. Claude interpretó «claro» como un cambio visual, porque eso es lo que la frase dice. Lección (capítulo 2): un pedido vago se cumple con el criterio de otro. Tomás revierte a la versión anterior (capítulo 3) y diagnostica antes de pedir.

**Iteración 2: la meta prorrateada.** Ahora sí, con la cuenta.

### Prompt para la IA: Iteración 2: comparar contra la meta prorrateada

```
La tarjeta de avance compara el acumulado con la meta de todo el mes y sale 64,7 %. Cambia el cálculo: compara el acumulado con la meta prorrateada al día de corte, que es la meta del mes multiplicada por los días transcurridos y dividida entre 30. Muestra la meta prorrateada en una tarjeta de indicador nueva, y deja la meta del mes como dato secundario en letra pequeña. No cambies nada más.
```

Resultado: el avance pasa a **97,1 %** y aparece una tarjeta «Meta prorrateada: US$5,667 M». El rojo se vuelve menos dramático, y el texto de la tarjeta aún no dice nada del estado: queda para la iteración 5.

**Iteración 3: el ritmo necesario.**

### Prompt para la IA: Iteración 3: ritmo necesario

```
Agrega una tarjeta de indicador «Ritmo necesario» que muestre cuánto hay que vender por día en los días que quedan para llegar a la meta del mes: (meta del mes − acumulado) dividido entre los días que quedan. Al lado, muestra el promedio diario hasta hoy para compararlos. Si no quedan días, escribe «Mes cerrado». No cambies nada más.
```

Resultado: «Ritmo necesario: US$300 mil por día» y, al lado, «Promedio diario: US$275 mil». La diferencia salta a la vista: hay que vender 25 mil más por día. La parte «Mes cerrado» es un **estado especial** que Tomás anticipó: el día 30 no quedan días y dividir entre cero daría un error.

**Iteración 4: la proyección y su aviso.**

### Prompt para la IA: Iteración 4: proyección al cierre

```
Agrega una tarjeta de indicador «Proyección al cierre (lineal)»: el promedio diario hasta hoy multiplicado por 30. Muestra también qué porcentaje de la meta del mes representa. Debajo, en letra pequeña, escribe: «Supone que los días que faltan se venderá lo mismo que el promedio de los días transcurridos». Agrega una sección plegable «Cómo se calcula» con las fórmulas de las cuatro tarjetas. No cambies nada más.
```

Resultado: «US$8,25 M · 97,1 % de la meta», con el aviso y un acordeón con las fórmulas. Esta iteración es la que más le sirve a Valeria: no solo ve la cifra, ve **de dónde sale**.

**Iteración 5: el semáforo con texto.**

### Prompt para la IA: Iteración 5: semáforo con texto

```
En la tarjeta de avance, agrega un estado con texto y color: «En ritmo» (verde) si el avance es 100 % o más, «Atrasado» (ámbar) si está entre 95 % y menos de 100 %, y «En riesgo» (rojo) si es menor que 95 %. El texto debe verse siempre, aunque la persona no distinga los colores. No cambies nada más.
```

Resultado: la tarjeta de avance muestra «97,1 % · **Atrasado**» en ámbar. Es la cifra que, con las demás tarjetas, le dice a Valeria lo que Tomás sabe: vamos un poco atrás y hay que acelerar.

**Iteración 6: el filtro de región y el estado vacío.**

### Prompt para la IA: Iteración 6: filtro de región y estado vacío

```
Haz que el filtro de región (Todas, Norte, Centro, Sur) recalcule todas las tarjetas y el gráfico. Supón que la meta de cada región es su parte de los US$8,5 millones: Norte 40 %, Centro 35 % y Sur 25 %, y escríbelo en «Cómo se calcula». Si no hay ventas para la selección, muestra un estado vacío con el mensaje «Aún no hay ventas en este periodo» y un botón «Ver todas las regiones». No cambies nada más.
```

Resultado: el filtro funciona, el tablero declara el supuesto de las metas por región y, si se cambia a un periodo sin ventas, aparece el **estado vacío** (el mensaje y el botón «Ver todas las regiones») en lugar de números en cero que parecerían un desastre. Es el estado que casi nadie pide y que más preguntas ahorra.

Tomás pidió seis cambios y ninguno rompió a los demás porque cada pedido cerraba con «no cambies nada más». Si el filtro hubiera estropeado el semáforo, habría sabido que fue la iteración 6.

> **Laboratorio interactivo: Las seis iteraciones**
>
> Avanza una iteración por vez y mira qué cambia en el tablero y qué frase del prompt lo causó. Retrocede para comparar con la versión anterior. La lectura te dice, en cada paso, qué cifra apareció o cambió y qué cuenta la produce.
>
> Los resultados de Claude son un ejemplo preparado de antemano: una IA real puede responder distinto al mismo pedido. Los tableros se dibujan con datos sintéticos de Alimentos Ejemplo al 20 de noviembre.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-lab-2

## Verificar los cálculos: reproducir tres cifras en una hoja de cálculo antes de compartir

Un tablero hecho por una inteligencia artificial (IA, *artificial intelligence*) **no se comparte sin verificar**. El motivo no es desconfianza: es que un error de cálculo con aspecto profesional es muy convincente. La verificación es una tarea corta: reproducir en una hoja de cálculo tres cifras del tablero con los mismos datos. Tomás elige:

1. La **meta prorrateada** (US$5,667 M).
2. El **avance** (97,1 %).
3. La **proyección al cierre** (US$8,25 M).

Con ellas basta, porque las otras dos (ritmo necesario y promedio) usan los mismos ingredientes. Si una de las tres no coincide, **no se comparte** hasta saber por qué. La pregunta útil es qué ingrediente cambió: los días transcurridos, el total del mes o el acumulado.

### Práctica (en el navegador): Reproduce el avance y la proyección en una hoja de cálculo

Vas a verificar con una hoja de cálculo (la que ya tengas o LibreOffice Calc) las cifras del tablero de Tomás con los mismos datos de ejemplo, sin Claude de por medio. Son ventas sintéticas, no hay datos reales.

1. En una hoja nueva, pega estas 20 ventas diarias totales (días 1 al 20 de noviembre, en dólares) en la columna A, de A1 a A20:

```
189980
312260
301500
307400
268460
267920
231780
202260
324540
303020
302100
294960
288500
231320
193360
317140
284600
305620
282280
291000
```

2. En C1 escribe `=SUM(A1:A20)` (el acumulado). En C2, `=8500000*20/30` (la meta prorrateada). En C3, `=C1/C2` y dale formato de porcentaje (el avance).
3. En C4 escribe `=C1/20*30` (la proyección al cierre) y en C5, `=(8500000-C1)/10` (el ritmo necesario por día).
4. Compara con el laboratorio «Tablero en vivo» en el día 20 y con la tabla de esta sección.

**Qué observar:** que tus cifras coinciden con las del laboratorio (5.500.000; 5.666.667; 97,1 %; 8.250.000; 300.000) o dónde difieren. Si no coinciden, mira primero cuántas filas pegaste (deben ser 20) y si la hoja leyó los números como números y no como texto (capítulo 4).

> **Laboratorio interactivo: Caza al error**
>
> El tablero de esta pantalla trae tres cálculos mal hechos y tres bien hechos. Compáralos con la hoja de control de abajo, marca las tarjetas que sospechas y pulsa «Comprobar». El laboratorio te dice cuáles acertaste, cuáles son falsas alarmas y qué fórmula falló.
>
> Los errores son de los tipos que aparecen en tableros hechos con IA, preparados de antemano. Los datos son sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-lab-3

## Dónde está el límite: cuándo el tablero deja de ser artefacto y pasa a una herramienta de BI (el tema a fondo está en «Tableros de indicadores»)

Este tablero es un buen artefacto porque es **pequeño, de una sola persona y de datos que se suben**. Deja de serlo cuando aparecen otras necesidades:

| Pregunta del mapa | Si la respuesta es no, qué hace falta |
|---|---|
| ¿Lo usan pocas personas? («Lo van a usar 200 personas con permisos distintos») | Control de acceso por persona y por región |
| ¿Los datos caben en un archivo? («Los datos tienen millones de filas») | Un almacén de datos: se excede el límite de almacenamiento del artefacto |
| ¿Alguien puede subirlos cuando cambien? («Quiero que se actualice solo cada día») | Una carga automática de datos, que un artefacto no hace por sí solo (capítulo 5) |
| ¿Basta una versión para un equipo? («Debe ser una sola fuente de verdad en toda la empresa») | Una sola fuente de verdad y un equipo que la cuide |
| ¿Nadie pide saber quién vio qué? («Auditoría pide saber quién vio qué») | Registros de acceso |

*Diagrama: **¿Artefacto o herramienta de BI?** Un mapa de decisión con cinco preguntas en cascada: ¿lo usan pocas personas?, ¿los datos caben en un archivo?, ¿alguien puede subirlos cuando cambien?, ¿basta una versión para un equipo?, ¿nadie pide saber quién vio qué? Si todas son sí, el camino es «Artefacto». Si alguna es no, el camino es una herramienta de BI de la empresa, con la razón al lado: control de acceso, millones de filas, carga automática, una sola fuente de verdad o registros de acceso. Una flecha de retorno: el artefacto sirve de prototipo para pedirle el tablero al área de BI.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html#06-diagrama-6))

El camino más sano, a veces, es **las dos cosas**: el artefacto como prototipo. Tomás construye en una tarde el tablero que Valeria quiere, ella lo prueba, ajusta qué indicadores necesita de verdad, y esa versión, ya validada, es el pedido que se le entrega al equipo que mantiene las herramientas de **BI** (*Business Intelligence*, inteligencia de negocios) de la empresa. Las herramientas del mercado que cumplen ese papel, como Power BI, Tableau o Looker Studio, aparecen aquí solo como ejemplos públicos. El tema a fondo (ritmo, tendencia y proyección, y cómo se gobiernan los indicadores) está en el curso [«Tableros de indicadores»](https://aaramirez.github.io/tableros-de-indicadores/temario.html), en preparación.

> **En la práctica.** Un tablero hecho con ayuda de una IA por alguien que no programa es posible, pero tiene un riesgo: nadie los audita. Una costumbre simple de equipos de datos lo reduce: cada tablero lleva su **dueño**, su **fecha de datos** y su **lista de fórmulas** a la vista. Es lo que hizo Tomás con «Cómo se calcula» y «Datos al…». Si el tablero sobrevive a su dueño, quien lo herede sabrá qué hace.

### Pruébate

- **Las ventas acumuladas al día 20 son US$5,50 M y la meta del mes US$8,5 M. ¿Por qué decir «avance 64,7 %» engaña?**
  Respuesta: Porque compara lo vendido en 20 días con la meta de 30. Hay que compararlo con la meta prorrateada (8,5 × 20/30 = 5,667 M): el avance es 97,1 %.
- **¿Cuál es el ritmo necesario el día 20 y qué significa?**
  Respuesta: (8,5 − 5,5) ÷ 10 = US$300 mil por día. Es lo que hay que vender cada día que queda; como el promedio es 275 mil, hay que acelerar.
- **¿Qué supone la proyección lineal y cuándo no vale?**
  Respuesta: Supone que lo que falta se vende al promedio de lo ya vendido. No vale con pocos días de datos, con días muy desiguales, con cambios conocidos (promociones) o con datos malos.
- **¿Por qué el semáforo lleva texto («Atrasado») y no solo color?**
  Respuesta: Porque el color solo no lo ve toda la gente y no dice qué hacer; el texto es la conclusión.
- **¿Qué tres cifras verifica Tomás antes de compartir y por qué bastan?**
  Respuesta: La meta prorrateada, el avance y la proyección, porque las demás usan los mismos ingredientes. Si alguna no coincide, no se comparte hasta saber por qué.

La idea clave: **Un tablero hecho con IA se pide con sus fórmulas a la vista y se verifica antes de enseñarlo: el ritmo y la proyección son cuentas que se pueden reproducir.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **estacionalidad** en una serie de ventas y por qué rompe la proyección lineal?
   Pista: busca «estacionalidad series de tiempo ventas».
2. ¿Qué es una **media móvil** y cómo suaviza los picos de un indicador diario?
   Pista: busca «media móvil explicación para no estadísticos».
3. ¿Qué es un **intervalo de confianza** y por qué una proyección responsable lo acompaña con un rango?
   Pista: busca «intervalo de confianza qué significa».
4. ¿Qué es un **almacén de datos** (*data warehouse*) y por qué las herramientas de BI lo usan como fuente?
   Pista: busca «qué es un data warehouse».
5. ¿En qué se diferencia un indicador **de resultado** (*lagging*) de uno **adelantado** (*leading*)?
   Pista: busca «leading vs lagging indicators».

### Para saber más

- [Anatomía de una página web: accesibilidad y el color como único portador de información](https://aaramirez.github.io/anatomia-de-una-pagina-web/13-accesibilidad.html) · curso hermano
- [Tableros de indicadores: ritmo, tendencia y proyección (en preparación)](https://aaramirez.github.io/tableros-de-indicadores/temario.html) · curso hermano
- [Qué son los artefactos y cómo usarlos: ayuda oficial de Anthropic (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación del producto
- [WebAIM: verificador de contraste (inglés)](https://webaim.org/resources/contrastchecker/) · herramienta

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

---

# Ejemplo 3: simuladores y calculadoras financieras

*Valeria Saavedra, la directora financiera de Alimentos Ejemplo, quiere responder una pregunta antes de que lo haga el comité: ¿qué pasa con el EBITDA si sube el precio y baja el volumen? Este capítulo muestra cómo se pide una calculadora de escenarios, un simulador de valor presente y una calculadora de retorno, cómo se hace que muestren sus fórmulas y por qué ninguna se usa para decidir sin contrastarla antes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html.

**Valeria Saavedra**, directora financiera de **Alimentos Ejemplo**, tiene una reunión de presupuesto en dos días. Marketing propone subir el precio de la caja de US$50 a US$52,50. Valeria necesita saber, con números y sin esperar una semana, qué pasa con el **EBITDA** (*Earnings Before Interest, Taxes, Depreciation and Amortization*, ganancia antes de intereses, impuestos, depreciación y amortización), que hoy es de US$20,0 M. Además, la gerencia estudia una línea de envasado nueva y quiere saber si la inversión vale la pena. **Tomás Quintero**, el analista de inteligencia de negocios, se lo pide a Claude, con un **pedido** (*prompt*, el texto que se le escribe), como un **artefacto** (*artifact*) que Valeria pueda mover con sus propias manos. Es el tercer ejemplo de la galería, después del [tablero](https://aaramirez.github.io/artefactos-en-claude/06-tablero-con-ritmo-y-proyeccion.html) y del [árbol de valor](https://aaramirez.github.io/artefactos-en-claude/07-arbol-de-valor-navegable.html). Las cifras de la empresa son ficticias.

## El pedido de Valeria: ¿qué pasa con el EBITDA si sube el precio y baja el volumen?

Los pilotos entrenan en un simulador de vuelo antes de tocar un avión real. Mueven los controles, ven cómo reacciona la nave y se equivocan sin costo. Un **simulador** (*simulator*) financiero hace lo mismo con un negocio: se cambia una entrada, el modelo recalcula y se ve el efecto antes de decidir. Una **calculadora** (*calculator*) es el caso más simple, de una sola cuenta; un simulador junta varias.

> **Imagínalo así.** Un simulador financiero es un simulador de vuelo para las decisiones. No predice el futuro: enseña cómo se comporta el modelo cuando mueves los mandos. Si el modelo está mal hecho, el simulador te entrena para volar mal con mucha seguridad. Por eso este capítulo pide, a la vez, la herramienta y la forma de desconfiar de ella.

La cuenta de Valeria usa solo cuatro datos de la empresa: vende 2.000.000 de unidades a US$50; cada unidad cuesta US$25,50 de costos variables (material, producción y logística), de modo que la **contribución por unidad** (*unit contribution*), lo que deja cada unidad después de sus costos propios, es de US$24,50; y los costos fijos suman US$29,0 M. Con eso, el EBITDA es unidades × (precio − 25,50) − 29,0 M. Comprueba: 2.000.000 × 24,50 − 29,0 M = US$20,0 M.

Falta lo que más importa: qué pasa con las unidades cuando el precio cambia. La **elasticidad precio de la demanda** (*price elasticity of demand*) responde eso con un número: si vale −1,5, un precio 1 % más alto hace vender 1,5 % menos. Es un supuesto, no un dato; el curso [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) explica cómo se estima. En el ejemplo base vale **−1,5**.

Con eso, el caso de Valeria se resuelve a mano. El precio sube 5 % (US$52,50); el volumen baja 1,5 × 5 % = 7,5 %, a 1.850.000 unidades; cada unidad deja ahora 52,50 − 25,50 = US$27,00; el EBITDA es 1.850.000 × 27,00 − 29,0 M = **US$20,95 M**, o sea US$0,95 M más que hoy.

*Diagrama: **Anatomía del simulador de Valeria.** Tres columnas de izquierda a derecha. Entradas, que mueve la persona: el precio por unidad (US$52,50) y la elasticidad (−1,5), cada una con su deslizador (*slider*, la barra que se arrastra). Cálculo, con reglas fijas a la vista: la variación del volumen es la elasticidad por la variación del precio, y el EBITDA es unidades por contribución menos costos fijos. Resultados, que se recalculan solos: volumen de 1.850.000 unidades, contribución total de US$49,95 M y EBITDA de US$20,95 M. Debajo, tres pestañas: Resultado, Escenarios y Cómo se calcula.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-1))

## La calculadora de escenarios: entradas con deslizadores, resultados que se recalculan y límites razonables en cada control

Un simulador tiene tres partes, como una receta: **entradas** (lo que mueve la persona), **cálculo** (la regla que no cambia) y **resultados** (lo que se recalcula). Pedirlo bien es decir cuáles son las tres, con sus nombres y sus límites. El **deslizador** es el control ideal para un número dentro de un rango, y por eso conviene fijar el mínimo, el máximo y el paso de cada uno: un precio de US$5 o de US$5.000 no es una entrada «razonable», es un error esperando a pasar. Rara vez el primer pedido queda perfecto: cada vuelta de pedir, mirar y corregir es una **iteración** (*iteration*), y este capítulo hace cuatro.

### Prompt para la IA: Pedido inicial: el simulador de precio y volumen

```
Quiero un artefacto: un simulador de precio y volumen para Alimentos Ejemplo, una empresa ficticia. Los datos son de ejemplo y la página debe decirlo en un aviso. Lo usará Valeria Saavedra, directora financiera, para decidir si sube el precio.

Datos de partida: 2.000.000 de unidades al año a US$50; costo variable de US$25,50 por unidad; costos fijos de US$29.000.000. El EBITDA de partida es US$20.000.000.

Entradas (con deslizadores):
- Precio por unidad: de US$40 a US$65, de 0,50 en 0,50, empieza en US$50.
- Elasticidad de la demanda: de −3,0 a −0,5, de 0,1 en 0,1, empieza en −1,5.

Cálculo: variación del volumen = elasticidad × variación del precio (en porcentaje). Volumen = 2.000.000 × (1 + variación del volumen), y nunca menos de 0. Contribución por unidad = precio − 25,50. EBITDA = volumen × contribución por unidad − 29.000.000.

Resultados (tarjetas de indicador, *KPI cards*): precio, volumen, contribución total y EBITDA, cada una con su cambio frente al punto de partida.

Estilo: fondo crema, verde oscuro para el EBITDA, texto legible a 390 píxeles. Dólares con la forma US$20,95 M, porcentajes con un decimal y coma decimal.

Antes de construir, dime qué supuestos haces.
```

Claude devuelve una primera versión funcional, que Tomás revisa con la cuenta que ya sabe: con el precio en US$52,50 y la elasticidad en −1,5, el artefacto debe mostrar US$20,95 M. Si lo hace, esa es la primera prueba superada; si no, hay un error y se corrige antes de pedir nada más. Pruébalo en el laboratorio.

> **Laboratorio interactivo: Simulador de precio y volumen**
>
> Mueve el precio y la elasticidad y mira cómo cambian el volumen, la contribución y el EBITDA a la vez. La curva muestra el EBITDA a todos los precios con la elasticidad que elegiste; el punto es el precio actual. Prueba «El caso de Valeria: +5 %» (US$20,95 M), mira la pestaña «Escenarios» y cambia la elasticidad a −2,0 para ver cuándo subir el precio deja de convenir.
>
> Esquema simplificado de un artefacto con datos sintéticos de Alimentos Ejemplo. El modelo es lineal (variación del volumen = elasticidad × variación del precio) y solo sirve para cambios moderados de precio.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-lab-1

*Diagrama: **La cuenta del caso de Valeria, paso a paso.** Cinco cajas encadenadas de arriba hacia abajo. Precio: de US$50,00 a US$52,50 (+5 %). Volumen: de 2.000.000 a 1.850.000 unidades (−1,5 × 5 % = −7,5 %). Contribución por unidad: de US$24,50 a US$27,00. Contribución total: 1.850.000 × 27,00 = US$49,95 M. EBITDA: 49,95 M − 29,0 M de costos fijos = US$20,95 M.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-2))

## El prompt que declara las fórmulas: pedir que el artefacto las muestre en una pestaña «Cómo se calcula»

La mayor debilidad de una calculadora hecha con inteligencia artificial (*artificial intelligence*, IA) es que **se ve igual cuando está bien y cuando está mal**. Un número con dos decimales y buen formato no demuestra nada. La defensa es pedir que el artefacto **declare sus fórmulas**: que muestre, con los números de ese momento, cada paso de la cuenta. Así una segunda persona puede revisarlas sin leer código ni confiar en nadie.

### Prompt para la IA: Iteración 2: la pestaña «Cómo se calcula»

```
Mantén todo igual. Agrega unas pestañas encima de los resultados: «Resultado», «Escenarios» y «Cómo se calcula». En «Cómo se calcula» muestra, con los valores actuales de los deslizadores, cada paso con su fórmula en palabras y su resultado: variación del precio, variación del volumen, volumen, contribución por unidad y EBITDA. Debajo, una lista de «Supuestos» con tres líneas: el costo variable por unidad no cambia con el precio, los costos fijos no cambian, y la relación entre precio y volumen es lineal y solo sirve para cambios moderados de precio.
```

La lista de **supuestos** (*assumptions*) es tan importante como las fórmulas. Un simulador no dice «esto va a pasar»; dice «si estos supuestos son ciertos, esto pasa». La lista deja a la vista dónde puede fallar el modelo: aquí, que los costos fijos no cambien aunque el volumen caiga, y que la elasticidad sea la misma en todo el rango.

## El valor del dinero en el tiempo: una calculadora de valor presente neto (VPN) y de tasa interna de retorno (TIR) con flujos editables

La gerencia estudia una línea de envasado nueva: cuesta US$2,0 M hoy y deja US$0,6 M, 0,7 M, 0,8 M, 0,8 M y 0,7 M en los años 1 a 5. La suma de lo que entra es US$3,6 M, así que parece un buen negocio. Pero un dólar de dentro de cinco años no vale lo mismo que uno de hoy: con ese dólar de hoy se podría hacer otra cosa, o dejar de pedir prestado.

Piensa en un cheque posfechado: un cheque por US$100 que solo se puede cobrar dentro de un año vale menos que US$100 en la mano. Cuánto menos lo dice la **tasa de descuento** (*discount rate*), el rendimiento que se le exige al dinero; aquí, 12 % al año. Descontar es dividir cada flujo por 1,12 elevado al año en que llega. Con eso:

- El **valor presente neto** (**VPN**, *net present value*, NPV) es la suma de todos los flujos ya descontados, con la inversión (año 0) restando. Si es positivo, el proyecto rinde más que la tasa exigida. Aquí: **US$0,569 M**.
- La **tasa interna de retorno** (**TIR**, *internal rate of return*, IRR) es la tasa de descuento que haría el VPN igual a cero: el rendimiento propio del proyecto. Aquí: **22,5 %**, mayor que el 12 % exigido, por eso el VPN es positivo.
- El **período de recuperación** (*payback period*) es el tiempo en que los flujos acumulados cubren la inversión. Aquí: **2,9 años** (2 años y unos 10,5 meses).

*Diagrama: **La línea de envasado en una línea de tiempo.** Seis barras, una por año. El año 0 tiene una barra hacia abajo de −2,0 M (la inversión) y los años 1 a 5 tienen barras hacia arriba de 0,6, 0,7, 0,8, 0,8 y 0,7 M. Debajo, el valor presente de cada flujo al 12 %: 0,536, 0,558, 0,569, 0,508 y 0,397 M, que suman 2,569 M. Al restar la inversión de 2,0, el VPN es US$0,569 M. A los lados, la TIR de 22,5 % y la recuperación de 2,9 años.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-3))

Un artefacto de este tipo se pide con los **flujos editables**: un campo por año y un deslizador para la tasa.

### Prompt para la IA: Calculadora de VPN y TIR

```
Quiero un artefacto: una calculadora de valor presente neto (VPN) y tasa interna de retorno (TIR) para una línea de envasado nueva de Alimentos Ejemplo (empresa ficticia, datos de ejemplo).

Entradas: seis campos de texto para los flujos de los años 0 a 5, en millones de dólares (el año 0 es la inversión y va en negativo). Valores de partida: −2,0; 0,6; 0,7; 0,8; 0,8; 0,7. Un deslizador para la tasa de descuento, de 0 % a 30 %, de 0,5 en 0,5, empieza en 12 %.

Resultados: VPN, TIR y período de recuperación. Una tabla año por año con el flujo, el factor de descuento, el valor presente y el acumulado, y un gráfico de barras de los flujos con el acumulado encima.

Reglas: el año 0 no se descuenta. Acepta coma o punto decimal. Si un campo está vacío o no es un número, tómalo como 0 y avísalo en un mensaje visible. Si los flujos no cambian de signo, di «sin TIR». Si la inversión no se recupera, di «no se recupera».

Resultado esperado con los valores de partida: VPN US$0,569 M, TIR 22,5 %, recuperación 2,9 años.
```

Fíjate en la última línea: le dice a Claude la respuesta que debe dar. Es la forma más barata de comprobar su cuenta, y cuando no coincide, el error salta a la vista.

> **Laboratorio interactivo: VPN y TIR en vivo**
>
> Edita los flujos de la línea de envasado y la tasa de descuento, y mira el VPN, la TIR y la recuperación. Prueba el caso base (US$0,569 M, 22,5 %, 2,9 años), baja la tasa hasta 0 % para ver que el VPN es simplemente la suma, y usa «Solo tres años de flujos»: la inversión se recupera en 2,9 años, pero el VPN queda negativo. Recuperar la inversión no es lo mismo que crear valor.
>
> Esquema simplificado de un artefacto con datos sintéticos. Los flujos se escriben en millones de dólares; acepta coma o punto decimal y toma un campo vacío como 0 (y lo avisa). El año 0 se descuenta con factor 1.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-lab-2

### Práctica (en el navegador): Calcula el VPN de tres flujos y compáralo con el laboratorio

Usa la hoja de cálculo que ya tengas (Excel, Google Sheets, LibreOffice Calc) o una calculadora pública de VPN en el navegador, como la de [CalculatorSoup](https://www.calculatorsoup.com/calculators/financial/net-present-value-calculator.php). Los datos son de ejemplo: no uses cifras de tu empresa.

1. Escribe los flujos: año 0, −2,0; año 1, 0,6; año 2, 0,7; año 3, 0,8. Tasa de descuento: 12 %.
2. En la hoja de cálculo, usa la función de VPN (NPV en inglés; VNA o VAN en español, según el programa) sobre los flujos de los años 1 a 3, y luego resta la inversión de 2,0. Si usas la calculadora pública, lee sus instrucciones: algunas piden la inversión inicial aparte y otras la cuentan como el primer flujo.
3. En el laboratorio de arriba, usa «Solo tres años de flujos» y compara.
4. Calcula también la TIR (IRR) con la función de la hoja.

**Qué observar:** el resultado debe ser de unos −US$0,337 M, igual al del laboratorio. Fíjate en el supuesto escondido: la función de VPN de una hoja de cálculo descuenta el primer valor como si llegara al final del año 1, no hoy; por eso la inversión del año 0 se resta aparte. Si la metieras dentro de la función, el resultado saldría distinto, y ese es el tipo de diferencia de supuestos que hay que preguntarle a una calculadora, sea de una hoja, de una página pública o de un artefacto.

## Escenarios lado a lado: optimista, base y pesimista, y el riesgo de leer un solo número

El simulador da un número, y los números dan una sensación de certeza que no merecen. La elasticidad es la parte menos segura del modelo, y moverla un poco cambia la conclusión. Con el precio en US$52,50, hay tres escenarios habituales:

| Escenario | Elasticidad | Volumen | Unidades | EBITDA |
|---|---|---|---|---|
| Pesimista | −2,0 | −10 % | 1.800.000 | US$19,60 M |
| Base | −1,5 | −7,5 % | 1.850.000 | US$20,95 M |
| Optimista | −1,0 | −5 % | 1.900.000 | US$22,30 M |

El pesimista da US$19,60 M, **menos** de los US$20,0 M de partida. Es decir: según qué tan sensibles sean los clientes, subir el precio 5 % puede aumentar o disminuir el EBITDA, y el punto donde cambia la conclusión es una elasticidad de −1,85 aproximadamente. Quien solo lee el escenario base, o solo el optimista, no ve el riesgo.

*Diagrama: **Tres escenarios con el precio a US$52,50.** Tres barras horizontales con el EBITDA a partir de cero: pesimista (elasticidad −2,0, 1.800.000 unidades) US$19,60 M, base (−1,5, 1.850.000) US$20,95 M y optimista (−1,0, 1.900.000) US$22,30 M. Una línea vertical de puntos marca los US$20,0 M de partida: la barra pesimista queda a su izquierda, es decir, por debajo.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-4))

### Prompt para la IA: Iteración 3: los escenarios

```
Mantén todo igual. En la pestaña «Escenarios» muestra una tabla con tres filas (Pesimista, Base y Optimista) para el precio que esté elegido. Las elasticidades son −2,0, −1,5 y −1,0. Cada fila muestra elasticidad, volumen, unidades y EBITDA. Si el EBITDA de algún escenario es menor que el de partida (US$20,0 M), marca esa fila con la palabra «Por debajo de la partida» además del color.
```

La regla de oro es mostrar siempre un rango y decir qué supuesto lo mueve. Las dos cifras que Valeria llevaría a la reunión son el aumento de precio que deja el EBITDA igual que hoy y la elasticidad a partir de la cual subir el precio deja de convenir.

## Redondeo, decimales y formatos: dólares, porcentajes y puntos porcentuales sin confundirse

Una calculadora puede tener las cuentas perfectas y confundir al lector con el formato. Tres cuidados:

- **Redondea al mostrar, no en el medio.** Si el artefacto redondea el volumen a «1,85 M» y luego multiplica, el EBITDA se desvía. Las cuentas se hacen con todos los decimales y solo la pantalla redondea.
- **Una forma para cada unidad.** US$20,95 M (millones) o US$20.950.000, con coma decimal y punto de miles, la misma en todo el artefacto. Mezclar «20,95» con «20.95» en dos tarjetas hace dudar de ambas.
- **Porcentaje contra punto porcentual.** Si el margen bruto pasa de 40 % a 42 %, subió **2 puntos porcentuales** (*percentage points*, pp), y subió 5 % en relación con el valor de antes. Si la rotación de personal baja de 20 % a 15 %, bajó 5 pp, que es un descenso relativo de 25 %. Decir «bajó 5 %» sin aclarar es una trampa.

*Diagrama: **Punto porcentual contra porcentaje.** Dos ejemplos de Alimentos Ejemplo con barras de antes y después. Margen bruto de 40 % a 42 %: +2 puntos porcentuales y +5 % en relación con el valor de antes. Rotación de 20 % a 15 %: −5 puntos porcentuales y −25 % en relación con el valor de antes. Debajo, cuatro reglas de formato que se piden en el prompt: dólares con coma decimal, un decimal en los porcentajes, puntos porcentuales para diferencias de porcentajes y redondear solo al mostrar.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-5))

Estas reglas se piden una vez, al principio, y valen para todo el artefacto:

### Prompt para la IA: Regla de formato para todo el artefacto

```
Usa coma como separador decimal y punto como separador de miles. Muestra los dólares como US$20,95 M (millones) cuando sean más de un millón y como US$24,50 cuando sean valores por unidad. Los porcentajes llevan un decimal y un espacio antes del signo (97,1 %). Cuando compares dos porcentajes entre sí, escribe la diferencia en puntos porcentuales (pp), no en por ciento. Haz todos los cálculos con todos los decimales y redondea solo al mostrar.
```

## Probar los casos extremos: cero, negativos, números enormes y celdas vacías

Una calculadora se prueba con lo que no debería recibir, porque ahí es donde las personas la usan: escriben una coma donde iba un punto, dejan un campo en blanco, escriben cero. La primera versión que entrega Claude suele manejar bien los valores normales, y los extremos los maneja «por accidente». Algunos ejemplos con el simulador de precio:

- **Campo vacío o texto:** la cuenta da «NaN» (*not a number*, no es un número), o peor, un número a medias.
- **Coma decimal:** «52,5» puede leerse como 52, y el EBITDA sale de otro precio sin que nadie lo note.
- **Precio 0 o negativo:** da un EBITDA de −US$156,5 M con cara de resultado serio.
- **Elasticidad positiva:** vende más al subir el precio, contra la experiencia.
- **Un cambio enorme:** con el precio en US$70 y elasticidad −3, el volumen sale negativo.

*Diagrama: **Seis valores raros y lo que hace cada versión.** Una tabla de tres columnas. Campo vacío: la versión 1 muestra NaN; la versión 2 pide escribir un precio. 52,5 con coma: la 1 lo lee como 52; la 2, como 52,5. Precio 0: la 1 muestra −156,5 M sin avisar; la 2 pide un precio mayor que 0. Precio −50: la 1 calcula como si nada; la 2 lo rechaza. Precio 70 con elasticidad −3: la 1 muestra volumen negativo; la 2 usa 0 unidades y avisa. Elasticidad +1,5: la 1 calcula sin avisar; la 2 la rechaza.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-diagrama-6))

La solución es pedirlo. Una vez que la calculadora funciona con valores normales, se le pide a Claude que la pruebe contra lo raro:

### Prompt para la IA: Iteración 4: los casos extremos

```
Prueba el artefacto con estos valores y corrige lo que falle, sin cambiar nada más: campo vacío, texto en vez de número, coma decimal («52,5»), precio 0, precio negativo, precio muy alto, elasticidad positiva y elasticidad 0. Para cada caso inválido, no muestres ningún resultado y escribe un mensaje que diga qué corregir. Si el volumen calculado sale negativo, toma 0 y avisa. Si el precio queda por debajo del costo variable, calcula pero muestra un aviso. Al final, dime qué casos probaste y cómo quedó cada uno.
```

En el laboratorio verás las dos versiones. Antes de mirar el resultado de cada caso, decide: ¿la primera lo maneja bien, o se rompe? Parte del aprendizaje es descubrir que muchas veces se rompe **sin hacer ruido**.

> **Laboratorio interactivo: Pruebas de casos extremos**
>
> Elige un caso, decide si la versión 1 lo maneja bien o se rompe, y compara con la versión 2. También puedes escribir tus propios valores en los dos campos y ver las dos columnas. El marcador cuenta tus aciertos.
>
> La versión 1 es la primera que entregó Claude, sin pedir nada sobre valores raros; la versión 2 es la que sale después de pedir «prueba los casos extremos y avisa». Esquema simplificado con datos sintéticos de Alimentos Ejemplo (2.000.000 de unidades a US$50, costo variable de US$25,50 por unidad y costos fijos de US$29 M).
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html#08-lab-3

## Una revisión de las fórmulas por una segunda persona o una segunda herramienta, antes de decidir con ella

Aun con las fórmulas a la vista y los extremos probados, la calculadora puede tener un error que nadie vio. El último paso, antes de que Valeria lleve un número al comité, es una **revisión independiente** (*independent review*): otra persona o otra herramienta que repite la cuenta por su cuenta. Cuatro comprobaciones, de menos a más trabajo:

1. **Un caso que ya conoces.** Con el precio y la elasticidad de partida, el EBITDA debe ser exactamente US$20,0 M.
2. **Una cuenta a mano.** La del caso de Valeria: US$20,95 M. Si el artefacto da otra cifra, hay un error.
3. **El sentido de los cambios.** Subir el precio con elasticidad −1,5 debe dar menos volumen y más contribución por unidad; ninguna de las dos puede moverse al revés.
4. **Una segunda herramienta.** La misma cuenta en una hoja de cálculo, con las fórmulas escritas por quien revisa.

Una segunda lectura de la IA (pedirle a Claude, en una conversación nueva, que revise las fórmulas del artefacto) puede encontrar errores, y vale la pena hacerla, pero no sustituye a una persona ni a la hoja de cálculo: comparte los puntos ciegos del modelo que escribió la primera versión. El [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) reúne estas comprobaciones en la lista de revisión que se pasa antes de compartir cualquier artefacto, y deja constancia de quién revisó qué y cuándo.

### Práctica (en el navegador): Reproduce el EBITDA de US$20,95 M en una hoja de cálculo

Usa la hoja que ya tengas, con los datos de ejemplo del curso.

1. En celdas separadas escribe: unidades de partida 2000000; precio de partida 50; costo variable por unidad 25,5; costos fijos 29000000; elasticidad −1,5; y el precio nuevo 52,5.
2. Calcula la variación del precio (precio nuevo ÷ precio de partida − 1), la del volumen (elasticidad × variación del precio) y el volumen nuevo.
3. Calcula el EBITDA nuevo: volumen × (precio nuevo − costo variable) − costos fijos.
4. Cambia la elasticidad a −2 y luego a −1, y anota los resultados.

**Qué observar:** con −1,5 debes obtener 20.950.000; con −2, 19.600.000, y con −1, 22.300.000, los tres escenarios del laboratorio. Si tus cifras difieren, revisa si usaste la variación como 5 o como 0,05: es el error de formato más común al reproducir esta cuenta.

> **En la práctica.** Imagina un equipo comercial en el que alguien arma una calculadora de márgenes con IA, la comparte con ventas y funciona hasta que un vendedor escribe el descuento con coma decimal y la calculadora lo lee como un número entero. El margen sale negativo, la cotización se retira y nadie sabe por qué, porque nadie había probado la coma. La costumbre que lo evita cabe en una línea al final de todo pedido de calculadora: «prueba coma decimal, vacío, cero y negativos y dime qué pasó».

### Pruébate

- **Un simulador dice que con precio de US$52,50 y elasticidad −1,5 el EBITDA es US$20,95 M. ¿Cómo lo compruebas a mano?**
  Respuesta: Volumen: 2.000.000 × (1 − 1,5 × 5 %) = 1.850.000. Contribución: 52,50 − 25,50 = 27,00. EBITDA: 1.850.000 × 27,00 − 29,0 M = US$20,95 M.
- **¿Por qué se pide que el artefacto muestre una pestaña «Cómo se calcula»?**
  Respuesta: Porque un número bien formateado se ve igual si está bien o mal. Con las fórmulas y los supuestos a la vista, una segunda persona puede revisarlos sin leer código.
- **La línea de envasado recupera su inversión en 2,9 años, pero con «solo tres años de flujos» su VPN es negativo. ¿Cómo se explica?**
  Respuesta: El período de recuperación ignora la tasa de descuento y lo que llega después: cubre la inversión, pero no rinde lo que se exige (12 %). El VPN sí los considera.
- **El margen bruto pasa de 40 % a 42 %. ¿Cuánto subió?**
  Respuesta: 2 puntos porcentuales, y 5 % en relación con el valor de antes. Hay que decir cuál de los dos se quiere decir.
- **¿Por qué un escenario pesimista con elasticidad −2,0 hace que subir el precio 5 % baje el EBITDA?**
  Respuesta: Porque con esa sensibilidad el volumen que se pierde (−10 %) vale más que lo que se gana por unidad: 1.800.000 × 27,00 − 29,0 M = US$19,60 M, menos que los US$20,0 M de partida.

La idea clave: **Una calculadora hecha con IA se confía solo después de contrastarla: las fórmulas se muestran, los extremos se prueban y el resultado se compara con otra fuente.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los bienes de primera necesidad son menos elásticos que los de lujo?
   Pista: busca «elasticidad precio de la demanda ejemplos».
2. ¿Qué es una **simulación de Monte Carlo** y en qué se diferencia de tres escenarios fijos como pesimista, base y optimista?
   Pista: busca «simulación Monte Carlo qué es».
3. ¿Qué es el **costo promedio ponderado de capital** (*WACC*, *Weighted Average Cost of Capital*) y cómo se estima?
   Pista: busca «costo promedio ponderado de capital WACC explicación».
4. ¿Qué es el **flujo de caja libre** y en qué se diferencia de la utilidad que muestra el estado de resultados?
   Pista: busca «flujo de caja libre qué es».
5. ¿Qué pasa con la TIR cuando los flujos cambian de signo más de una vez?
   Pista: busca «TIR múltiple flujos no convencionales».

### Para saber más

- [Ayuda oficial de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación
- [Valor actual neto (Wikipedia)](https://es.wikipedia.org/wiki/Valor_actual_neto) · referencia
- [Tasa interna de retorno (Wikipedia)](https://es.wikipedia.org/wiki/Tasa_interna_de_retorno) · referencia
- [Elasticidad precio de la demanda (Wikipedia)](https://es.wikipedia.org/wiki/Elasticidad_precio_de_la_demanda) · referencia
- [Función NPV de Google Sheets (inglés)](https://support.google.com/docs/answer/3093184) · documentación
- [Árboles de valor, capítulo 10: sensibilidad y elasticidad](https://aaramirez.github.io/arboles-de-valor/10-sensibilidad-y-elasticidad.html) · curso

---

# Ejemplo 4: laboratorios interactivos y diagramas

*Tomás Quintero quiere que su equipo entienda el margen de Alimentos Ejemplo moviendo una perilla, y Sebastián Prieto, que cada paso del proceso de compras tenga su dueño y su indicador a un clic. Este capítulo muestra cómo se pide un laboratorio como los de estos cursos y un diagrama que se puede explorar: la pregunta antes que el control, el diagrama como texto, el clic en un nodo y la accesibilidad, con cinco laboratorios en cinco prompts.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html.

**Tomás Quintero**, analista de inteligencia de negocios (BI, *Business Intelligence*) de **Alimentos Ejemplo**, tiene un problema de comunicación: su equipo de ventas no «siente» qué le pasa al margen cuando sube el costo del material. Le han mostrado la tabla, le han mostrado el gráfico, y nada. Entonces le pide a Claude, como **artefacto** (*artifact*), algo distinto: una página con un deslizador (*slider*) para mover el costo del material y un número que reacciona. Por su parte, **Sebastián Prieto**, gerente de compras, quiere el proceso de compras dibujado de modo que se pueda hacer clic en cada paso y ver quién es su dueño y qué indicador lo mide. Son dos pedidos (*prompts*, los textos que se le escriben a Claude) del mismo tipo: construir algo con lo que se aprende **haciendo**. Es el cuarto ejemplo de la galería, después del [simulador y las calculadoras](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html). Todas las cifras son de ejemplo.

## Un laboratorio es una pregunta que se contesta moviendo algo: elegir la pregunta antes que el control

En la clase de ciencias, el experimento no era «una cubeta con agua»: era «¿qué pasa con el agua si la caliento?». El termómetro y la estufa eran la manera de contestar. Un **laboratorio** (*lab*), en estos cursos, es eso: una pregunta que el lector contesta moviendo un control y mirando lo que cambia. Los laboratorios de este curso son ejemplos de lo que se pide; los pedidos también se arman así.

> **Imagínalo así.** Un laboratorio es un experimento de ciencias con una sola perilla. Primero va la pregunta («¿qué pasa si…?»), después la perilla que permite probarla y al final el instrumento que mide la respuesta. Quien empieza por la perilla («pon un deslizador») obtiene una pieza bonita que no contesta nada.

Un pedido vago como «hazme algo interactivo con los márgenes» le deja a Claude las decisiones difíciles: qué pregunta, qué se mueve, qué se muestra. Saldrá algo (tal vez cuatro deslizadores y tres gráficos) y Tomás no sabrá qué se supone que debe observar. Un pedido que empieza por la pregunta, en cambio, se puede probar: o el laboratorio la contesta o no.

Buenas preguntas para un laboratorio son las que tienen la forma «¿qué pasa con **X** si cambia **Y**?», con una sola Y y una sola X: «¿Cuánto margen bruto queda si sube el costo del material?», «¿Cuántas unidades cubren los costos fijos según el precio?», «¿Cuántos pedidos llegan a tiempo según los camiones?». Una pregunta que necesita ocho controles es una aplicación, no un laboratorio.

## Anatomía de un laboratorio: controles, resultado, explicación y el mensaje que dice qué observar

Todo laboratorio tiene cuatro partes, y conviene nombrarlas porque son las que se piden y las que se revisan:

1. **La pregunta**: el título, escrito como pregunta. Es lo primero que se lee.
2. **El control** (*control*): lo que mueve la persona (un deslizador, un selector, botones o casillas), con su rango, su paso y un valor inicial que cuente algo.
3. **El resultado** (*result*): lo que se recalcula al mover, con una forma que se lea de un vistazo: un número grande, barras o un semáforo con texto.
4. **La explicación y el mensaje de «qué observar»**: una o dos frases que dicen qué mirar y qué significa. Es la parte que más se omite y la que más enseña: sin ella, el lector mueve la perilla, ve cambiar un número y no sabe qué concluir.

*Diagrama: **Las cuatro partes de un laboratorio.** Un artefacto dibujado como una ventana, con cuatro partes numeradas. 1, la pregunta, en la parte de arriba: «¿Cuánto margen bruto queda si sube el costo del material?». 2, el control, a la izquierda: un deslizador de costo del material, de US$10 a US$20. 3, el resultado, a la derecha: el margen de 37,0 % y unas barras. 4, la explicación, abajo: «Qué observar: cada dólar más de material quita 2 puntos de margen». A la derecha de la ventana, una leyenda con los cuatro nombres.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-1))

Dos detalles distinguen un buen laboratorio de uno mediocre. Primero, el **valor inicial**: que empiece en un caso conocido (el costo del material en US$13,50, con margen de 40 %) para que el lector tenga un punto de comparación. Segundo, los **límites razonables** en el control: un deslizador que va de US$10 a US$20 invita a explorar; uno que va de US$0 a US$1.000 produce resultados absurdos. Ya lo vimos en el [capítulo 8](https://aaramirez.github.io/artefactos-en-claude/08-simuladores-y-calculadoras.html): los extremos se piden, no se improvisan.

## El prompt del laboratorio: qué se mueve, qué se recalcula y qué debe quedar claro cuando termina

El pedido de un laboratorio tiene la misma forma que su anatomía. Tomás lo escribe para el equipo de ventas:

### Prompt para la IA: Pedido: el laboratorio del punto de equilibrio

```
Quiero un laboratorio: una página de una sola pantalla que contesta una pregunta moviendo un control. Los datos son de ejemplo (Alimentos Ejemplo es una empresa ficticia) y la página debe decirlo en un aviso.

Pregunta: ¿cuántas unidades tiene que vender Alimentos Ejemplo para cubrir sus costos fijos, según el precio? Úsala como título.

Qué se mueve: un deslizador de precio por unidad, de US$30 a US$60, de 1 en 1, que empieza en US$50.

Qué se recalcula: las unidades de equilibrio = costos fijos (US$29.000.000) ÷ (precio − costo variable de US$25,50). Muéstralas en un número grande y en un gráfico de barras para todo el rango, con la barra del precio elegido resaltada.

Al terminar debe quedar claro: que el equilibrio sube muy rápido cuando el precio se acerca a US$25,50 y que a US$50 bastan 1.183.673 unidades, casi 60 % de las 2.000.000 que se venden hoy. Escríbelo en un recuadro «Qué observar» que cambie con el precio.

Estilo: fondo crema, verde oscuro para el resultado, legible a 390 píxeles y usable con el teclado.
```

Las cuatro frases del pedido (la pregunta, qué se mueve, qué se recalcula y lo que debe quedar claro) son las que hay que escribir siempre; el estilo es lo único prescindible. Si falta alguna, Claude la decide por ti: puede poner otro control, otro resultado o ningún mensaje.

*Diagrama: **De las cuatro partes al prompt.** Cuatro filas encadenadas, cada una con tres columnas: la parte del laboratorio, el ejemplo del punto de equilibrio y la frase del prompt que la pide. La pregunta («¿cuántas unidades cubren los costos fijos según el precio?», con «La pregunta que contesta es…»); el control (un deslizador de precio de US$30 a US$60, con «Lo que se mueve es…»); el resultado (las unidades de equilibrio, 1.183.673 a US$50, con «Lo que se recalcula es…»); y el mensaje (a US$50 bastan casi 60 % de lo que se vende hoy, con «Debe quedar claro que…»).* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-2))

El laboratorio siguiente arma ese pedido con selectores: eliges la pregunta, el control y el resultado, y ves el prompt que lo produciría y el artefacto que saldría.

> **Laboratorio interactivo: Laboratorio de laboratorios**
>
> Elige una pregunta de Alimentos Ejemplo, el control que la mueve (deslizador, selector o botones) y la forma del resultado (número, barras o semáforo con texto). El laboratorio escribe el prompt completo y muestra el artefacto que resultaría. Prueba la pregunta de los camiones: cada vez que mueves el control o pulsas «Simular de nuevo» sale otro resultado, porque hay azar.
>
> El laboratorio no llama a ninguna IA: combina plantillas y muestra un artefacto ya construido de antemano. La simulación usa una semilla fija: cada pulsación de «Simular de nuevo» da el siguiente resultado de una serie siempre igual.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-lab-1

## Dibujar con código: el diagrama como texto (por ejemplo, Mermaid) y como SVG

Sebastián tiene el proceso de compras en la cabeza: solicitud de compra, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago. Hay dos maneras de pedirle a una inteligencia artificial (*artificial intelligence*, IA) que lo dibuje, y las dos son **texto que se vuelve imagen**.

- **Mermaid**, una herramienta de código abierto, permite describir un diagrama con unas pocas líneas de texto («A va a B, B va a C») y una página lo dibuja. Cambiar una flecha es cambiar una línea.
- **SVG** (*Scalable Vector Graphics*, gráficos vectoriales escalables) es una imagen descrita como texto: cada caja, línea y letra es una instrucción («un rectángulo aquí, de este tamaño»). Da el control completo del aspecto, a costa de más trabajo, y no pierde nitidez al agrandarse. Es el formato de las figuras de este curso.

> **Imagínalo así.** El diagrama como texto es como dictar un plano por teléfono: «un cuadro, una flecha hacia otro cuadro». El otro lado lo dibuja. Si quieres cambiar algo, cambias lo dictado, no el dibujo.

*Diagrama: **El mismo diagrama como texto y como dibujo.** A la izquierda, seis líneas de texto en Mermaid: la primera, «flowchart LR» (un diagrama de izquierda a derecha); las demás unen cada paso con el siguiente con una flecha: de «Solicitud de compra» a «Cotizaciones», a «Evaluación de proveedores», a «Orden de compra», a «Recepción» y a «Pago». A la derecha, los seis pasos dibujados como cajas en dos filas de tres. Debajo, tres ventajas del texto: cambiar una flecha es cambiar una línea, se puede guardar y comparar entre versiones, y se le puede pegar a Claude.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-3))

Es lo que verás escrito por dentro, y no tienes que aprenderlo: se le pide a Claude con palabras y se le puede pedir también que entregue **el texto**, para guardarlo o editarlo. La ayuda oficial de Anthropic lista los diagramas entre lo que Claude puede construir como artefacto; consúltala para saber qué formatos acepta hoy, porque el producto cambia rápido.

### Prompt para la IA: Pedido: el proceso de compras como diagrama

```
Dibuja el proceso de compras de Alimentos Ejemplo (empresa ficticia) como un diagrama de izquierda a derecha con seis pasos: solicitud de compra, cotizaciones, evaluación de proveedores, orden de compra, recepción y pago. Numera los pasos. Además del diagrama, dame el texto en Mermaid que lo produce, en un bloque aparte, para poder guardarlo y editarlo.
```

### Práctica (en el navegador): Cambia una flecha en el editor público de Mermaid

Vas a pegar el texto de un diagrama en una página pública y a cambiar una línea. No necesitas registrarte ni escribir nada que no sea de ejemplo.

1. Abre el [editor de Mermaid](https://mermaid.live/) en tu navegador.
2. Borra el texto que trae el editor y pega este, que es el proceso de compras de seis pasos del curso:

```
flowchart LR
  A[Solicitud de compra] --> B[Cotizaciones]
  B --> C[Evaluación de proveedores]
  C --> D[Orden de compra]
  D --> E[Recepción]
  E --> F[Pago]
```

3. Mira el diagrama que aparece a un lado. Cambia la cuarta línea por `C --> E[Recepción]` y borra la quinta; observa qué pasó.
4. Vuelve al texto original y agrega al final la línea `C -.-> B` (una flecha punteada de vuelta, para «pedir otra cotización»).

**Qué observar:** cada línea del texto produce una flecha o una caja, y cambiar una línea cambia solo esa parte del dibujo. Con el cambio del paso 3, la orden de compra desaparece del camino: así se ve cómo un diagrama puede mostrar un proceso distinto del que Sebastián quería. La flecha punteada del paso 4 muestra cómo un detalle (un retorno) se dice en una línea.

## Diagramas navegables: clic en un nodo para ver su detalle y resaltar el camino

Un diagrama que solo se mira es una imagen. Uno **navegable** (*interactive*) deja que cada paso sea un botón: al hacer clic, se resalta el camino recorrido hasta ahí y se abre un panel con el detalle. Para el proceso de compras, el detalle de cada paso es su **dueño** y su **indicador**, que es lo que Sebastián quiere. En la recepción, por ejemplo, el indicador es el **OTIF** (*On Time In Full*, pedidos entregados completos y a tiempo).

*Diagrama: **Qué pasa con un clic.** Cuatro pasos de arriba hacia abajo. Uno, clic (o Enter) en «Evaluación de proveedores», paso 3. Dos, el artefacto resalta el camino: los pasos 1, 2 y 3 y sus flechas, en verde. Tres, se abre un panel de detalle con el dueño (Sebastián Prieto, gerente de compras) y el indicador (puntaje del proveedor elegido: precio 50 %, plazo 30 %, calidad 20 %). Cuatro, un mensaje en texto repite lo mismo para quien usa un lector de pantalla. Al lado, un diagrama pequeño con los seis pasos y el camino 1-2-3 resaltado.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-4))

El pedido incluye lo que debe pasar en cada clic, no solo «hazlo clicable»:

### Prompt para la IA: Pedido: el diagrama con clic

```
Convierte el diagrama del proceso de compras en un diagrama navegable. Cada paso es un botón (que se pueda elegir con Tab y Enter). Al elegir un paso: (1) resalta ese paso y las flechas del camino desde el paso 1 hasta él; (2) abre debajo un panel de detalle con tres líneas: qué pasa en el paso, su dueño y su indicador; (3) escribe esas mismas tres líneas en un mensaje de texto que un lector de pantalla pueda leer. Si no hay paso elegido, el panel dice «Elige un paso del diagrama». Datos: 1 Solicitud de compra, dueño el área que pide, indicador solicitudes completas a la primera; 2 Cotizaciones, dueño analista de compras, indicador cotizaciones por solicitud (mínimo 3); 3 Evaluación de proveedores, dueño Sebastián Prieto (gerente de compras), indicador puntaje ponderado (precio 50 %, plazo 30 %, calidad 20 %); 4 Orden de compra, dueño analista de compras, indicador órdenes emitidas en menos de 2 días hábiles; 5 Recepción, dueño jefe de bodega, indicador entregas completas y a tiempo (OTIF); 6 Pago, dueño tesorería, indicador facturas pagadas en el plazo pactado.
```

> **Laboratorio interactivo: Diagrama con clic**
>
> Haz clic en cada paso del proceso de compras de Alimentos Ejemplo y mira el camino resaltado, el detalle con su dueño y su indicador, y la línea de texto (en Mermaid) que dibuja ese paso. También puedes llegar a los pasos con la tecla Tab y elegirlos con Enter.
>
> Esquema simplificado de un artefacto con datos de ejemplo. El texto de abajo es Mermaid, una forma de describir diagramas con texto: la línea resaltada es la que dibuja el paso elegido. Los dueños y los indicadores son ejemplos del curso.
>
> Se usa en la página: https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-lab-2

## Accesibilidad de un diagrama: texto alternativo, no depender solo del color y orden de lectura

Un diagrama es una imagen, y una imagen es invisible para quien usa un **lector de pantalla** (*screen reader*), el programa que lee en voz alta lo que hay en pantalla. Tres cuidados hacen que un diagrama sirva a todos, y los tres se piden en el prompt:

- **Texto alternativo** (*alternative text*): una descripción escrita de lo que el diagrama muestra, no solo «diagrama». «Proceso de compras en seis pasos: solicitud, cotizaciones, evaluación, orden, recepción y pago» dice más que «imagen 1». Para diagramas complejos, además, una tabla o una lista al lado con la misma información. Es la pauta de [contenido no textual](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) de las **WCAG** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), y hay una guía del **W3C** (*World Wide Web Consortium*, el consorcio que define los estándares de la web) para [imágenes complejas](https://www.w3.org/WAI/tutorials/images/complex/).
- **No depender solo del color:** si «atrasado» se distingue de «listo» solo porque uno es rojo y el otro verde, una persona daltónica no ve la diferencia. Se agrega un texto («Atrasado») o una forma distinta; es la pauta de [uso del color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).
- **Orden de lectura:** quien recorre el diagrama con Tab o con un lector debe encontrar los pasos en el orden del proceso, del 1 al 6, no en el orden en que se dibujaron.

*Diagrama: **Un diagrama accesible y uno que no.** Tres filas con dos columnas, «Así no» y «Así sí». Color: tres pasos que se distinguen solo por rojo y verde, frente a tres pasos con color, texto («Pendiente», «Listo», «Atrasado») y forma de borde distinta. Descripción: el lector de pantalla dice solo «imagen», frente a una descripción completa más una tabla con los pasos, dueños e indicadores. Orden: con Tab se salta entre pasos sin orden, frente a un recorrido del 1 al 6 donde cada paso es un botón con su nombre.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-5))

### Prompt para la IA: Requisitos de accesibilidad para el diagrama

```
Mantén todo igual y cumple estos requisitos: (1) el diagrama tiene una descripción completa para lectores de pantalla que dice cuántos pasos hay, cuáles son y en qué orden; (2) cada estado se distingue por color, texto y forma de borde, no solo por color; (3) el recorrido con Tab sigue el orden del proceso, del paso 1 al 6, y el paso elegido muestra un contorno de foco visible; (4) debajo del dibujo, una tabla con los seis pasos, sus dueños y sus indicadores; (5) el contraste del texto con su fondo es de al menos 4,5 a 1.
```

### Práctica (en el navegador): Mira cómo está escrita la descripción de una figura de este curso

Vas a mirar, sin cambiar nada, lo que un lector de pantalla encuentra en un diagrama.

1. Abre cualquier capítulo de este curso con figuras, por ejemplo [el capítulo 1](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html).
2. Abre las herramientas del navegador: F12 en Windows y Linux, Cmd + Opción + I en macOS. Pulsa el icono de la flecha en la esquina del panel y haz clic sobre un diagrama.
3. En el panel de elementos busca la fila que empieza con `svg`. Lee sus atributos `role` y `aria-label`.
4. Compara ese texto con lo que ves en el diagrama.

**Qué observar:** el `aria-label` es una descripción completa del diagrama, en una frase o dos, y `role="img"` le dice al lector de pantalla que lo trate como una imagen con ese texto. Es «lo que verás escrito» por dentro y es lo que habría que pedirle a Claude en un diagrama propio. Si el `aria-label` solo dijera «diagrama», la figura sería invisible para quien no la ve.

## Del laboratorio al curso: cómo estos cursos usan laboratorios de una sola página y qué cambia en un artefacto

Los laboratorios de esta biblioteca de cursos son, por dentro, exactamente lo que acabas de pedir: una página pequeña con un control, un resultado y un mensaje: una página web común, como cualquier otra, sin bibliotecas ni red. Por eso Claude puede construir uno igual como artefacto. Lo que cambia es todo lo que rodea al laboratorio:

|  | Un laboratorio de un curso | Un artefacto que pides tú |
|---|---|---|
| Dónde vive | En un repositorio, junto con el texto del capítulo | En tu biblioteca de artefactos |
| Quién lo prueba | Un verificador automático toca cada control y revisa que no desborde a 390 píxeles | Tú, a mano |
| Versiones | Un historial con autor y fecha | Las versiones del artefacto (capítulo 3) |
| Cuánto dura | Años, porque alguien lo mantiene | Lo que dure tu interés |
| Datos | Fijos, de ejemplo | Los que le des (capítulo 4) |
| Quién lo ve | Todo el mundo, en una página pública | Empieza privado: solo tú, quien invites o quien tenga el enlace, según tu plan (capítulo 3) |

Es la diferencia entre una maqueta y un producto, que el [capítulo 13](https://aaramirez.github.io/artefactos-en-claude/13-del-artefacto-al-producto.html) desarrolla, y la lista de revisión del [capítulo 12](https://aaramirez.github.io/artefactos-en-claude/12-buenas-practicas.html) sirve para cerrar esa brecha. Para un laboratorio que va a usar un equipo, vale la pena pedirle a Claude lo mismo que le pide el verificador de estos cursos: «que no desborde a 390 píxeles, que todos los controles se alcancen con el teclado y que no dependa de la red».

> **En la práctica.** Imagina un equipo de formación que empieza con un laboratorio como artefacto para una sola charla (por ejemplo, el de los camiones y los pedidos a tiempo para una reunión de logística) y, si funciona, lo pasa a una página mantenida por alguien. Pedirlo como laboratorio, con su pregunta y su mensaje de «qué observar», hace que esa segunda etapa sea fácil: el prompt ya describe lo que debe hacer la versión definitiva.

## Cinco laboratorios en cinco prompts: del deslizador simple a la simulación con aleatoriedad

Cada laboratorio siguiente agrega una sola idea al anterior. Los cinco son de Alimentos Ejemplo, y cada prompt tiene las mismas cuatro frases: pregunta, qué se mueve, qué se recalcula y qué debe quedar claro.

*Diagrama: **La escalera de cinco laboratorios.** Cinco peldaños, de más simple a más complejo, cada uno un poco más angosto que el anterior. 1, un deslizador: costo del material contra margen bruto. 2, dos controles: precio y costos fijos contra unidades de equilibrio. 3, casillas que suman: ahorros de material, logística y rotación contra el EBITDA. 4, clic en un diagrama: el proceso de compras con dueño e indicador. 5, simulación con azar: camiones contra pedidos a tiempo, con 100 pedidos simulados.* ([ver el diagrama](https://aaramirez.github.io/artefactos-en-claude/09-laboratorios-y-diagramas.html#09-diagrama-6))

### Prompt para la IA: Laboratorio 1: un deslizador

```
Pregunta: ¿cuánto margen bruto queda si sube el costo del material? Se mueve: un deslizador del costo de material por unidad, de US$10 a US$20, de 0,50 en 0,50, que empieza en US$13,50. Se recalcula: el margen bruto = 40 % − 2 puntos por cada dólar sobre US$13,50, en un número grande. Debe quedar claro: que cada dólar más de material quita 2 puntos de margen.
```

### Prompt para la IA: Laboratorio 2: dos controles

```
Pregunta: ¿cuántas unidades cubren los costos fijos? Se mueve: un deslizador de precio (US$30 a US$60) y otro de costos fijos (US$20 M a US$40 M, de 1 M en 1 M, empieza en US$29 M). Se recalcula: unidades de equilibrio = costos fijos ÷ (precio − 25,50), en una curva de barras con el punto elegido resaltado. Debe quedar claro: qué pesa más, bajar los costos fijos o subir el precio.
```

### Prompt para la IA: Laboratorio 3: casillas que suman

```
Pregunta: ¿cuánto EBITDA suman tres ahorros posibles? Se mueve: tres casillas: bajar el material 5 % (suma US$1,35 M), bajar la logística variable 6 % (US$0,36 M) y bajar la rotación de 20 % a 15 % (US$0,50 M). Se recalcula: el EBITDA = US$20,0 M + la suma de lo marcado, en un número grande y una barra apilada. Debe quedar claro: que los ahorros se suman solo si son independientes, y que con las tres marcadas el EBITDA sube a US$22,21 M.
```

### Prompt para la IA: Laboratorio 4: clic en un diagrama

```
Pregunta: ¿quién es dueño de cada paso de las compras y cómo se mide? Se mueve: un clic (o Enter) en uno de los seis pasos del proceso de compras. Se recalcula: el camino resaltado, y un panel con el dueño y el indicador del paso. Debe quedar claro: que cada paso tiene un solo dueño y un solo indicador. Datos de los seis pasos: los del pedido del proceso de compras.
```

### Prompt para la IA: Laboratorio 5: simulación con aleatoriedad

```
Pregunta: ¿cuántos de 100 pedidos llegan a tiempo según los camiones? Se mueve: un deslizador de camiones (2 a 8) y un botón «Simular de nuevo». Se recalcula: cada pedido llega a tiempo con una probabilidad que sube con los camiones (50 % + 9 puntos por camión, máximo 98 %); se simulan 100 pedidos con números al azar de semilla fija, y se muestra cuántos llegan a tiempo, con un semáforo con texto (90 o más, «En ritmo»; 80 a 89, «Atrasado»; menos de 80, «En riesgo»). Debe quedar claro: que repetir la simulación con los mismos camiones da números distintos alrededor de un promedio. Los datos son sintéticos y la página debe decirlo.
```

La palabra clave del último es **semilla fija** (*fixed seed*). Una simulación con azar da números distintos cada vez, lo que está bien para explorar y mal para revisar: si dos personas ejecutan el artefacto, ven resultados diferentes y no pueden comprobarse entre sí. Con una semilla fija, el azar es repetible: la serie de resultados es siempre la misma, y cualquiera puede verificarla. Es el primer detalle que se pide cuando se simula algo.

### Pruébate

- **¿Qué cuatro frases debe tener el pedido de un laboratorio?**
  Respuesta: La pregunta, qué se mueve (el control, con su rango y valor inicial), qué se recalcula (el resultado y cómo se calcula) y qué debe quedar claro al terminar (el mensaje de «qué observar»).
- **¿Por qué se elige primero la pregunta y después el control?**
  Respuesta: Porque el control es solo la forma de probar la pregunta. Si se empieza por el control, el laboratorio puede ser bonito y no contestar nada concreto.
- **¿Qué ventaja tiene pedir un diagrama como texto, por ejemplo en Mermaid?**
  Respuesta: Que cambiar una flecha es cambiar una línea de texto, el diagrama se puede guardar, comparar entre versiones y volver a pegar a Claude.
- **Un diagrama marca «Atrasado» en rojo y «Listo» en verde, sin ninguna palabra. ¿Qué falla y cómo se corrige?**
  Respuesta: Depende solo del color: una persona daltónica no distingue los estados. Se corrige agregando texto («Atrasado», «Listo») o una forma distinta de borde, además del color.
- **¿Para qué sirve la semilla fija en una simulación con azar?**
  Respuesta: Para que la serie de resultados sea siempre la misma: así varias personas pueden comprobar lo mismo y quien revisa puede repetir el resultado.

La idea clave: **Un buen laboratorio responde una pregunta concreta: se pide por lo que se mueve y por lo que debe verse cuando se mueve.**

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo genera un computador números «al azar» y qué es un **generador de números pseudoaleatorios**?
   Pista: busca «generador de números pseudoaleatorios cómo funciona».
2. ¿Cuáles son los niveles A, AA y AAA de las **WCAG** y qué nivel suelen pedir las normas de accesibilidad?
   Pista: busca «WCAG niveles de conformidad A AA AAA».
3. ¿En qué se diferencian el atributo `alt`, el `aria-label` y el `aria-describedby` para describir una imagen?
   Pista: busca «alt vs aria-label vs aria-describedby».
4. Además de los diagramas de flujo, ¿qué otros tipos de diagrama se pueden escribir con texto en Mermaid (secuencia, Gantt, entidad-relación)?
   Pista: busca «Mermaid tipos de diagramas».

### Para saber más

- [Mermaid: documentación oficial (inglés)](https://mermaid.js.org/) · documentación
- [Mermaid: sintaxis de los diagramas de flujo (inglés)](https://mermaid.js.org/syntax/flowchart.html) · referencia
- [Editor público de Mermaid](https://mermaid.live/) · herramienta
- [W3C: imágenes complejas (inglés)](https://www.w3.org/WAI/tutorials/images/complex/) · guía
- [WCAG 2.2: uso del color (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) · referencia
- [WCAG 2.2: contenido no textual (inglés)](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) · referencia
- [Ayuda oficial de Anthropic: qué son los artefactos y cómo usarlos (inglés)](https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them) · documentación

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

---

# Claude con otras herramientas: proyectos, conectores y Claude Code

*Tomás Quintero ya sabe pedir, revisar y compartir artefactos. Ahora le piden el mismo tablero cada mes, con datos que están en otra aplicación y con un historial que se pueda auditar. Este capítulo es el mapa corto de lo que Claude ofrece más allá del artefacto: proyectos, conectores, Claude Code y las tareas que corren solas, con la pregunta de cuándo conviene cada una y qué cambia en el trabajo de quien dirige.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/14-claude-con-otras-herramientas.html.

Durante trece capítulos, **Tomás Quintero** construyó casi todo con una sola herramienta: el **artefacto** (*artifact*, la página que Claude construye en la conversación). Funciona bien para probar y para compartir. Pero **Valeria Saavedra** acaba de pedirle tres cosas que el artefacto solo no hace cómodamente: que el tablero salga cada mes con las mismas reglas sin que él las reexplique, que lea las ventas directo de la hoja de la empresa y que haya un historial de quién cambió qué. Cada una tiene una herramienta. Este capítulo las presenta una por una, en lo justo para saber que existen y cuándo conviene cada una; el detalle de cada función está en otro curso.

> **En la práctica.** Todo lo que sigue es el **mapa corto**. El curso hermano [«Claude de punta a punta»](https://aaramirez.github.io/funcionalidades-de-claude/) recorre cada función, los planes y la administración; aquí solo se ve cómo encajan con los artefactos. El producto cambia rápido: lo que dice cada sección sale de la ayuda y la documentación oficial de Anthropic a diciembre de 2026, y se enlaza para que lo compruebes.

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
- [Claude de punta a punta: todas sus funcionalidades](https://aaramirez.github.io/funcionalidades-de-claude/) · curso
