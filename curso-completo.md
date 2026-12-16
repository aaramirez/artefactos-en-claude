# Artefactos interactivos en Claude

> Qué es un artefacto en Claude (código, documento, página HTML, componente React, SVG o diagrama), dónde se ve, cómo se pide, se itera, se versiona, se comparte y se publica; cómo darle datos y qué puede y no puede hacer; y una galería de ejemplos completos, cada uno con su prompt, su resultado y sus iteraciones: tableros de indicadores con ritmo y proyección, un árbol de valor navegable, simuladores y calculadoras financieras, laboratorios interactivos, diagramas, formularios y encuestas, presentaciones y pequeñas herramientas internas. Termina con las buenas prácticas, el paso del artefacto al producto y cómo se combina Claude con proyectos, conectores y Claude Code.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/artefactos-en-claude/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/artefactos-en-claude/temario.html.

## Parte 1 · Qué es un artefacto y cómo pedirlo

Qué construye Claude cuando construye un artefacto, dónde se ve, cómo se pide con propósito, datos, interacción y estilo, y cómo se mejora con cambios pequeños.

### 01. Qué es un artefacto: de la conversación a la herramienta que se toca

Los tipos de artefacto (código, documento, página HTML, componente React, SVG y diagrama), dónde aparecen junto a la conversación y qué los distingue de una respuesta en texto.

- La cocina y la mesa: la conversación es donde se habla, el artefacto es lo que queda servido para usar
- Qué es un artefacto y qué no: una respuesta en texto, un fragmento de código y un artefacto no son lo mismo
- Los tipos: documento, código, página HTML, componente de React (la biblioteca de interfaces más usada), imagen vectorial SVG (*Scalable Vector Graphics*) y diagrama
- Dónde se ve: la vista previa junto al chat, el código por detrás y la diferencia entre mirarlo y editarlo
- Cuándo conviene un artefacto y cuándo basta una respuesta: la prueba de «¿lo voy a tocar, copiar o reutilizar?»
- Dónde se encuentran y qué plan se necesita: a verificar con la documentación vigente de Anthropic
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
- Las versiones: ver el historial, volver atrás y comparar
- Cuando el artefacto se rompe: pegar el mensaje de error y pedir el arreglo, y cuándo es mejor volver a empezar
- Descargar, copiar el código y guardar el prompt como la fuente real del artefacto
- Compartir: quién lo puede ver, quién lo puede abrir y quién puede editarlo; las opciones concretas, a verificar con la documentación vigente de Anthropic
- Publicar para quien no tiene cuenta y la distinción entre compartir dentro de un equipo y publicar en abierto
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
- Datos que persisten: guardar lo que el usuario escribe entre una visita y otra y las opciones disponibles; a verificar con la documentación vigente de Anthropic
- Datos que se actualizan: de pegar el CSV de cada mes a conectar una fuente (el límite está en el capítulo siguiente)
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
- Qué suele poder: calcular, dibujar, reaccionar a los controles y usar bibliotecas habituales de gráficos e interfaz; la lista vigente, a verificar con la documentación de Anthropic
- Qué suele no poder: tocar los archivos del computador, enviar correos, escribir en el ERP o hacer llamadas libres a otros servicios
- Red y APIs (*Application Programming Interfaces*, interfaces de programación de aplicaciones): qué se puede pedir y qué las restricciones cambian de un momento a otro
- Almacenamiento: lo que se guarda, dónde y por cuánto tiempo, y lo que se pierde al cerrar
- Tamaño y complejidad: un artefacto de 3.000 líneas se rompe más que uno de 300; dividir en piezas
- Artefactos con IA adentro: pedirle a Claude que sea parte de la herramienta, con sus límites y su costo, a verificar con la documentación vigente
- Cómo cambian las capacidades: leer las notas de versión y reprobar los supuestos de hace seis meses

**Laboratorios**

- ¿Se puede?: veinte ideas de herramientas internas para clasificar en «se puede», «se puede con ayuda» y «no como artefacto»; el laboratorio explica cada acierto y cada error
- El tamaño sí importa: infla un artefacto con más pantallas y mira cómo suben las probabilidades de error y qué estrategia de partirlo funciona mejor

**Prácticas**

- Abre en el navegador una página de ejemplo con un fallo de red simulado y mira cómo responde (la de este curso). Qué observar: qué mensaje ve la persona usuaria y qué le habría correspondido decir al artefacto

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
- Lo que un artefacto no hace por sí solo: recoger respuestas de otras personas y guardarlas; las opciones, a verificar con la documentación vigente de Anthropic
- Privacidad y el paso a una herramienta de formularios del mercado: qué preguntas no se hacen, dónde van los datos y cuándo la encuesta deja de ser un artefacto

**Laboratorios**

- Formulario con errores: rellena un formulario de solicitud con datos malos y mira los mensajes de error que pidió Andrea; luego cambia el prompt y mira cómo mejora
- Cuestionario con puntaje: cambia los pesos de las preguntas y mira cómo cambia el puntaje final y su interpretación

**Prácticas**

- Abre un formulario público cualquiera en el navegador y recorre sus campos con la tecla Tab y sin ratón. Qué observar: si el orden es lógico, si el foco se ve y qué le pedirías a Claude para mejorarlo

**La idea clave:** Un formulario se pide con sus controles, sus errores y su privacidad pensados: recoger respuestas reales exige una herramienta pensada para guardarlas.

### 11. Ejemplo 6: presentaciones y pequeñas herramientas internas

Andrea arma una presentación navegable y el equipo de Alimentos Ejemplo crea un comparador de proveedores, un checklist y un generador de fichas, con lo que cada una pide y cuándo dejan de bastar.

- La presentación como página: diapositivas navegables con teclado y sin descargar nada
- El prompt de Andrea: estructura, mensaje por diapositiva, estilo de la marca y datos reales
- Una idea por diapositiva, gráficos que se explican solos y notas del orador
- Presentación interactiva: un deslizador o un filtro que se mueve en vivo frente a la audiencia
- Exportar, imprimir y compartir: qué formatos hay y cuándo es mejor una presentación tradicional
- Pequeñas herramientas internas: un comparador de proveedores, un checklist de lanzamiento y un generador de fichas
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
- Conectores: conectar Claude con otras aplicaciones de la empresa y qué cambia cuando los datos llegan solos; los conectores disponibles, a verificar con la documentación vigente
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
