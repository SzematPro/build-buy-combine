<p align="center"><a href="https://szemat.pro/es/resources/build-buy-combine/"><img src="assets/cover-es.jpg" alt="Maqueta sobre hormigón: un camino con una línea de luz verde se divide en tres, hacia una casa en construcción, un módulo prefabricado recién entregado y un módulo con una extensión de madera." width="100%"></a></p>
<p align="center"><sub>Imagen generada con IA.</sub></p>

# Construir, comprar o combinar: mapa de decisión

**Un manual para comités ejecutivos. Qué cambió con la IA y qué no.**

Edición 1.0 · Diciembre de 2026 · 62 páginas · Español e inglés · Lectura gratuita

[Descargar el PDF](pdf/build-buy-combine-ed1.0-es.pdf) · [Leer el artículo](https://szemat.pro/es/writing/build-buy-combine/) · [Página del manual](https://szemat.pro/es/resources/build-buy-combine/) · [Read in English](README.md)

No elija un camino para todo el sistema. Compre lo que es igual en toda la industria y construya solo lo que distingue a su empresa, y solo si hay quién lo sostenga. En cada pieza se decide de quién queda dependiendo el negocio y cuánto cuesta esa dependencia con los años. La IA abarató la primera versión; no cambió las decisiones que vienen después.

## Descarga

| Idioma | Archivo | Páginas | Tamaño | SHA-256 |
|---|---|---|---|---|
| Español | [build-buy-combine-ed1.0-es.pdf](pdf/build-buy-combine-ed1.0-es.pdf) | 62 | 3,1 MB | `067517cbf0f74603087bef06a719e424f27c159ca3f417340b8c1f1c2ecbfe17` |
| Inglés | [build-buy-combine-ed1.0-en.pdf](pdf/build-buy-combine-ed1.0-en.pdf) | 62 | 3,1 MB | `08b0bc7512e90d9820c7e80737fbef46c36e5b304c6af166d28f4fa376219293` |

<p align="center"><a href="pdf/build-buy-combine-ed1.0-es.pdf"><img src="assets/manual-cover-es.jpg" alt="Portada del manual Construir, comprar o combinar" width="260"></a>&nbsp;&nbsp;<a href="pdf/build-buy-combine-ed1.0-en.pdf"><img src="assets/manual-cover-en.jpg" alt="Portada del manual Build, buy or combine" width="260"></a></p>
<p align="center"><sub>Portadas del manual, ediciones en español y en inglés. Imágenes generadas con IA.</sub></p>

Son los mismos archivos, byte por byte, que sirve [la página del manual en szemat.pro](https://szemat.pro/es/resources/build-buy-combine/). Para comprobar una copia:

```bash
sha256sum -c SHA256SUMS
```

## La versión corta

### Tres caminos, decididos pieza por pieza

En la práctica, la decisión toma tres formas: comprar y ajustar lo contratado, combinar con una capa propia o construirlo todo. Combinar significa comprar el sistema de registro y construir encima solo lo que distingue a la empresa. La capa propia lee lo que necesita y escribe poco. Construirlo todo puede ser correcto cuando el uso es acotado o el proceso es realmente distinto, siempre que se trate como un producto con dueño y no como un proyecto que se cierra.

| Criterio | Construir | Comprar | Combinar |
|---|---|---|---|
| Encaja cuando | El proceso distingue a la empresa o el uso es acotado | La capacidad es igual en toda la industria | El núcleo es estándar y hay lógica propia sobre datos propios |
| Señal de alerta | Cambios que llegan a producción sin que nadie los explique | Pagar por funciones que nadie usa | Integraciones o agentes que escriben en el sistema sin dueño |
| Pregunta clave | ¿Quién más lo entiende, además de quien lo construyó? | ¿Podemos exportar hoy los datos completos y cargarlos en otro sistema? | ¿Qué es nuestro y qué es del proveedor, por escrito? |

*Marco del manual, en versión compacta; el criterio de comprar lo que es igual en toda la industria y adaptar el proceso al software se adapta de Martin Fowler [1].*

### Tres modos de construir con IA

Si una pieza se construye, el manual distingue tres modos de hacerlo con IA. Cada uno deja el costo y el riesgo en un lugar distinto.

| Criterio | Vibe coding | Desarrollo acelerado con IA | Fábrica de software agéntica |
|---|---|---|---|
| Quién escribe | El modelo | Personas y agentes; una persona responde por cada cambio | Agentes, contra una especificación escrita por personas |
| Quién revisa | Nadie | Una persona revisa y prueba cada cambio | Evaluaciones automáticas; una persona decide los cambios riesgosos |
| Dónde está el costo | Después, en código que nadie entiende | Antes, en revisión, pruebas y un responsable | En especificar, evaluar, auditar y pagar tokens |
| Pregunta de control | ¿Está separado de los procesos críticos? | ¿Alguien lo revisó, lo probó y puede explicarlo? | ¿Se reconstruye especificación, aceptación y evaluación del cambio? |

*Marco del manual, elaborado con base en Simon Willison (2025 y 2026) [2] [3], Dan Shapiro (2026) [4], el Technology Radar de Thoughtworks (2026) [5] [6] y las fuentes citadas en la sección siguiente [7] [8] [9].*

La diferencia entre los dos primeros modos es si alguien puede explicar el código antes de que llegue a producción. Andrej Karpathy acuñó «vibe coding» en febrero de 2025, según recoge Simon Willison [2]. Willison lo precisó como construir software con un LLM sin revisar el código que escribe [2]. También dejó una prueba: si un modelo escribió el código y alguien lo revisó, lo probó a fondo y puede explicarle a otra persona cómo funciona, eso ya es desarrollo de software [2].

Usada al revés, la prueba sirve de alarma. Si nadie puede explicar un cambio antes de producción, es vibe coding, aunque lo haga un equipo de ingeniería.

### Qué dice la evidencia hasta ahora

La evidencia todavía es parcial. Lo más consistente es que la velocidad llega pronto y la calidad depende de la disciplina que ya existía.

- **DORA 2025.** Según el anuncio del informe de Google, la IA no corrige por sí sola a un equipo: amplifica lo que ya existe en él [10]. Con cerca de 5.000 profesionales encuestados (4.867 respuestas), el 90 % de quienes respondieron ya usa IA en su trabajo; la adopción se asocia con más ritmo de entrega y sigue asociada con menos estabilidad [10] [11]. Es una encuesta, así que muestra asociaciones.
- **He y otros (MSR 2026).** En 806 proyectos open source que adoptaron Cursor, la velocidad subió solo los dos primeros meses [12]. Las advertencias de análisis estático (+30 %) y la complejidad del código (+42 % según la tabla principal del estudio), en cambio, subieron de forma persistente [12].
- **Becker y otros (METR, 2025).** En un ensayo aleatorizado con 16 desarrolladores open source experimentados y 246 tareas, permitir el uso de IA alargó las tareas un 19 %, aunque ellos estimaron después haber sido un 20 % más rápidos [13]. En febrero de 2026, METR informó que la repetición del estudio no dio una señal confiable, por sesgo de selección [13].

### La prueba de la cadena

Una fábrica de software agéntica es una forma de construir en la que agentes de IA escriben el código contra especificaciones escritas por personas, con evaluaciones automáticas y una persona que decide los cambios riesgosos. Traslada la supervisión humana desde cada línea de código hacia el sistema que produce el código, como lo describe Simon Willison [7]. En la industria empieza a llamarse así, con ese nombre en un artículo de BCG Platinion [8] y en un artículo de Gergely Orosz [9].

Una fábrica de software agéntica se sostiene si, para cada cambio, cualquiera del equipo puede reconstruir tres eslabones. Es la prueba de la cadena.

1. Qué especificación pidió el cambio.
2. Quién decidió aceptarlo: una persona o, en los cambios de bajo riesgo, la regla que una persona aprobó.
3. Qué evaluación lo validó.

Puede que nadie haya leído cada línea; aun así, la cadena tiene que estar completa. Si se corta en cualquiera de sus tres puntos, el resultado se comporta como vibe coding con más volumen. La prueba es necesaria, no suficiente: dice quién respondió por el cambio, no que la especificación fuera correcta ni la evaluación exigente. Es una formulación propia del manual, adaptada de la prueba de Willison [2] y de su pregunta sobre cómo probar que el software funciona [7].

### Qué protege en cualquier camino

Tres cosas protegen se compre o se construya: documentación al día, una salida probada al menos una vez y casos de prueba propios antes de cada cambio de modelo.

## Trece preguntas antes de aprobar

Trece preguntas para hacer antes de aprobar construir, renovar o reemplazar.

1. ¿Esta capacidad nos diferencia o es igual en toda la industria?
2. ¿Quién es el dueño con nombre, en producto y en ingeniería, y quién más entiende el sistema?
3. ¿Cuánto cuesta cada camino a tres años, con las horas de las personas, los tokens, el costo de salida, los impuestos y un rango de tipo de cambio?
4. ¿Podemos exportar hoy los datos completos y cargarlos en otro sistema? ¿Lo probamos alguna vez?
5. ¿Qué integraciones o agentes de IA leen o escriben en el sistema, con qué permisos, qué contenido externo leen, quién aprueba lo irreversible y quién puede detenerlos?
6. ¿Qué proveedores y agentes tratan datos de nuestros clientes, en qué países, con qué contrato, y alguno puede usarlos para entrenar sus modelos?
7. Si construimos con agentes, ¿podemos reconstruir para cada cambio qué especificación lo pidió, quién lo aceptó y qué evaluación lo validó?
8. Si usamos IA para construir, ¿tenemos el texto contractual de la cobertura del proveedor ante reclamos de copyright y un registro de qué partes escribió o revisó una persona?
9. ¿Qué pasa con esta pieza si el proveedor retira el modelo de IA que usa, sube el precio o cambia de dueño, y hasta qué fecha podemos avisar que no renovamos?
10. ¿Tenemos una postura sobre IA que el equipo conozca, y un inventario que incluya lo que se usa sin aprobación?
11. ¿Cuánto tiempo y capacitación necesita el equipo que adopta el cambio?
12. ¿Qué fecha y qué eventos nos obligan a revisar esta decisión, con qué métricas medidas antes y después, y quién los vigila?
13. ¿Qué criterio de éxito, con qué umbral, acordamos por escrito antes de decidir, y qué resultado nos haría volver atrás?

La IA abarató la primera versión. No abarató ninguna de estas decisiones. A una app interna conviene pedirle lo mismo que a una suscripción: un dueño con nombre, un costo visible en el mismo inventario y una fecha en que se revisa si sigue valiendo la pena.

## Qué desarrolla el manual completo

Esta página es una versión corta del artículo. El manual desarrolla cada apartado para comités ejecutivos, con el tratamiento contable y tributario, las cláusulas que conviene pedir al comprar, la operación con agentes y un glosario.

1. Mapa de decisión
2. La pregunta de decisión
3. Tres modos de construir con IA
4. Gobernanza y seguridad de IA
5. Dueño, know-how y talento
6. Costos en el tiempo
7. Datos, contratos y propiedad intelectual
8. Migraciones, proveedor del modelo y continuidad
9. Cómo saber si la decisión funcionó
10. Checklist para el comité

Abre con un resumen ejecutivo y una guía de lectura por rol, y cierra con preguntas frecuentes, un glosario y la lista completa de fuentes.

## Para seguir leyendo

- [¿Construir, comprar o combinar software con IA?](https://szemat.pro/es/writing/build-buy-combine/): el artículo completo, con sus 33 fuentes.
- [La página del manual](https://szemat.pro/es/resources/build-buy-combine/): descarga, licencia y correcciones.
- [El AI Discovery Sprint](https://szemat.pro/es/discovery/): para organizaciones que necesitan tomar esta decisión con un criterio escrito antes de construir o comprar.
- [La página del método](https://szemat.pro/es/method/): el método de trabajo del autor, Production Gate.

## Licencia

© 2026 Waldemar Szemat. Todos los derechos reservados. Este no es un repositorio de código abierto: el manual, este resumen y las imágenes los publica aquí su autor y siguen sujetos a la licencia impresa en las páginas 2 y 3 del manual y reproducida en [LICENCIA.md](LICENCIA.md) (versión en inglés en [LICENSE.md](LICENSE.md); prevalece la versión en español).

En breve: usted puede leer el manual, guardarlo, imprimirlo, usarlo y compartirlo dentro de su organización, citar fragmentos breves con mención de la fuente y compartir el enlace a la página del manual. Republicar el archivo o entregarlo a personas ajenas a su organización requiere autorización escrita del autor. Rige el texto de la licencia; este párrafo es solo un resumen.

Los Términos de Servicio de GitHub permiten a sus usuarios ver y bifurcar (fork) los repositorios públicos dentro de GitHub. Ese permiso proviene de los términos de GitHub y se limita a GitHub; no amplía la licencia.

## Correcciones

Si encuentra un error, repórtelo desde el formulario de contacto de [la página del manual](https://szemat.pro/es/resources/build-buy-combine/). Las correcciones se publican en esa página. En este repositorio los issues están desactivados para que las erratas tengan un solo lugar.

## Cómo citar

Waldemar Szemat, *Construir, comprar o combinar: mapa de decisión*, edición 1.0, diciembre de 2026, <https://szemat.pro/es/resources/build-buy-combine/>.

El botón «Cite this repository» de GitHub lee [CITATION.cff](CITATION.cff).

## Fuentes

Todas las fuentes se consultaron el 4 de diciembre de 2026. La numeración sigue el orden de primera aparición en esta página. El artículo y el manual tienen sus propias listas completas.

1. Martin Fowler, "UtilityVsStrategicDichotomy", martinfowler.com, 29 de julio de 2010 (actualizado el 7 de abril de 2016), párrafos 7 y 9, <https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html>.
2. Simon Willison, "Not all AI-assisted programming is vibe coding (but vibe coding rocks)", simonwillison.net, 19 de marzo de 2025, introducción (publicación de Andrej Karpathy de febrero de 2025, reproducida en cita, y definición) y sección "Using LLMs for code responsibly is not vibe coding", párrafo 5, <https://simonwillison.net/2025/Mar/19/vibe-coding/>. La publicación original de Karpathy en X no se abrió.
3. Simon Willison, "Writing about Agentic Engineering Patterns", simonwillison.net, 23 de febrero de 2026, párrafo 4, <https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/>.
4. Dan Shapiro, "The Five Levels: from Spicy Autocomplete to the Dark Factory", danshapiro.com, 23 de enero de 2026, descripción del nivel 4 y del nivel 5 (párrafo que empieza "Why Dark?"), <https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/>.
5. Thoughtworks, "Codebase cognitive debt", Technology Radar, 15 de abril de 2026, entrada "Apr 2026 / Caution", párrafo 1, <https://www.thoughtworks.com/en-us/radar/techniques/codebase-cognitive-debt>.
6. Thoughtworks, "AI-accelerated shadow IT", Technology Radar, actualizada el 4 de noviembre de 2026, entradas "Apr 2026 / Caution" (párrafo 2) y "Nov 2026 / Caution", e historial de la entrada (desde "Apr 2025 / Hold"), <https://www.thoughtworks.com/en-us/radar/techniques/ai-accelerated-shadow-it>.
7. Simon Willison, "How StrongDM's AI team build serious software without even looking at the code", simonwillison.net, 7 de febrero de 2026, párrafo 1, párrafos que preceden a "A glimpse of the future?" y sección "Wait, $1,000/day per engineer?", párrafo 2, <https://simonwillison.net/2026/Feb/7/software-factory/>.
8. J. Engesser, A. Griewel, S. Ley y otros (BCG Platinion), "The Agentic Software Factory", 26 de marzo de 2026, sección "Engineering Trust: How the Factory Addresses Its Own Risks", viñeta "Accountability by design", <https://www.bcgplatinion.com/insights/the-agentic-software-factory>. Contenido comercial.
9. Gergely Orosz, "Inside OpenAI's agentic software factory", The Pragmatic Engineer, 15 de septiembre de 2026, sección "3. OpenAI's agentic software factory", pasos 5 y 6 (parte de acceso libre), <https://newsletter.pragmaticengineer.com/p/openai-software-factory>.
10. Nathen Harvey y Derek DeBellis, "Announcing the 2025 DORA Report: State of AI-Assisted Software Development", Google Cloud Blog, 23 de septiembre de 2025, párrafos 1 y 2 y sección "AI, the great amplifier", <https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report>.
11. DORA (Google Cloud), "State of AI-assisted Software Development 2025", informe, v. 2025.2, septiembre de 2025, p. 3 (resumen ejecutivo), p. 4 (hallazgos clave), p. 50 (modelo de capacidades de IA) y p. 103 (datos demográficos de la muestra), <https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf>.
12. Hao He, Courtney Miller, Shyam Agarwal, Christian Kästner y Bogdan Vasilescu, "Speed at the Cost of Quality: How Cursor AI Increases Short-Term Velocity and Long-Term Complexity in Open-Source Projects", MSR 2026, arXiv:2511.04427v3, 26 de enero de 2026, p. 2 (sección 1), p. 7 (tabla 2) y p. 8 (secciones 4.1.1 y 4.1.2), <https://arxiv.org/abs/2511.04427>.
13. Joel Becker, Nate Rush, Elizabeth Barnes y David Rein (METR), "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity", preprint, arXiv:2507.09089v2, 25 de julio de 2025, resumen (16 desarrolladores, 246 tareas, 19 % más de tiempo con IA y estimación posterior de los desarrolladores de 20 % menos), <https://arxiv.org/abs/2507.09089>. Actualización: Joel Becker, Nate Rush, Tom Cunningham, David Rein y Khalid Mahamud, "We are Changing our Developer Productivity Experiment Design", METR, 24 de febrero de 2026, resumen inicial, <https://metr.org/blog/2026-02-24-uplift-update/>; allí METR califica los datos de su nuevo experimento como una señal poco fiable ("an unreliable signal") por efectos de selección.

*Esta página contiene información general y opiniones personales, con fines informativos; no es asesoría legal, contable, tributaria, financiera ni de seguridad para un caso concreto. Información vigente al 4 de diciembre de 2026.*
