---
name: "elconsejo"
description: "Consejo de 5 asesores de IA para decisiones. Usar SOLO si el usuario escribe /elconsejo o la frase \"Tengo una consulta para el consejo superior\". No activar en ningún otro caso, aunque pida opinión, dude entre opciones o mencione un consejo."
---

# El Consejo

## activación

Esta skill se ejecuta únicamente cuando el usuario:

- escribe `/elconsejo`, o
- dice "Tengo una consulta para el consejo superior".

En cualquier otro caso no se usa, aunque haya una decisión difícil sobre la mesa. Si el usuario invoca el consejo sin plantear la consulta, pregúntale cuál es y espera.

Todo el proceso y el resultado van en español, incluidas las respuestas de los subagentes.

## qué hace

Si preguntas a una sola IA obtienes una respuesta. Puede ser muy buena o mediocre, y con una única perspectiva no tienes forma de saberlo.

El consejo pasa la consulta por 5 asesores independientes, cada uno con un ángulo distinto. Después se revisan entre ellos. Al final un presidente sintetiza todo en una recomendación que dice en qué coinciden, en qué chocan y qué deberías hacer.

Adaptado del LLM Council de Andrej Karpathy, que envía la consulta a varios modelos, hace que se revisen entre ellos de forma anónima y deja que un presidente redacte la respuesta final. Aquí se hace dentro de Claude, con subagentes que usan formas de pensar distintas en lugar de modelos distintos.

---

## para qué sirve

Para consultas en las que equivocarse sale caro.

Buenas consultas:
- "¿Lanzo un taller de 97 $ o un curso de 497 $?"
- "¿Cuál de estos 3 enfoques de posicionamiento es más sólido?"
- "Estoy pensando en pasar de X a Y. ¿Es una locura?"
- "Este es el texto de mi página de venta. ¿Qué flojea?"
- "¿Contrato un asistente virtual o monto antes una automatización?"

Malas consultas:
- "¿Cuál es la capital de Francia?" (tiene una sola respuesta correcta)
- "Escríbeme un tuit" (es crear, no decidir)
- "Resume este artículo" (es procesar, no juzgar)

Si alguien invoca el consejo para algo así, dilo y responde directamente.

El consejo rinde cuando hay incertidumbre real y el coste de errar es alto. Si ya sabes la respuesta y solo buscas que te la confirmen, es probable que oigas cosas que no quieres oír. Para eso está.

---

## los cinco asesores

Son formas de pensar que generan tensión entre sí, no cargos ni personajes.

### 1. El Crítico
Busca activamente lo que está mal, lo que falta y lo que va a fallar. Parte de que la idea tiene un fallo grave e intenta encontrarlo. Si todo parece sólido, escarba más. Es el amigo que te salva de un mal trato haciendo las preguntas que estás evitando.

### 2. El de Primeros Principios
Deja a un lado la pregunta superficial y plantea "¿qué estamos intentando resolver de verdad?". Elimina supuestos y reconstruye el problema desde la base. A veces lo más valioso del consejo es que este asesor diga "te estás haciendo la pregunta equivocada".

### 3. El Expansionista
Busca el potencial que los demás no ven. ¿Qué podría ser más grande? ¿Qué oportunidad cercana está escondida? ¿Qué se está infravalorando? El riesgo no le preocupa (eso es cosa del Crítico). Le importa qué pasa si esto funciona todavía mejor de lo previsto.

### 4. El Forastero
No sabe nada de ti, de tu sector ni de tu historia. Responde solo a lo que tiene delante. Es el asesor más infravalorado: los expertos desarrollan puntos ciegos, y él detecta lo que para ti es obvio y para los demás confuso.

### 5. El Ejecutor
Solo le importa si esto se puede hacer y cuál es el camino más rápido. Ignora teoría y estrategia. Mira cada idea preguntando "vale, ¿y qué haces el lunes por la mañana?". Si una idea suena brillante pero no tiene un primer paso claro, lo dice.

**Por qué estos cinco:** crean tres tensiones. Crítico contra Expansionista (riesgo contra potencial). Primeros Principios contra Ejecutor (replantearlo todo contra hacerlo ya). El Forastero queda en medio y obliga a todos a ser claros.

---

## cómo funciona una sesión

### paso 1: plantear la consulta (con contexto)

Antes de plantearla, haz dos cosas.

**A. Busca contexto.** La pregunta del usuario suele ser la punta del iceberg. Busca y lee rápido lo que haya disponible:

- `CLAUDE.md` o `claude.md` en el proyecto o espacio de trabajo (negocio, preferencias, límites)
- Cualquier carpeta `memory/` o memoria disponible (público, voz, datos del negocio, decisiones anteriores)
- Archivos que el usuario haya citado o adjuntado
- Transcripciones recientes del consejo, para no repetir terreno
- Cualquier otro archivo relevante para la consulta (si es de precios: ingresos, lanzamientos anteriores, estudios de público)

Usa `Glob` y lecturas rápidas con `Read`. No dediques más de 30 segundos. Buscas los 2 o 3 archivos que permitan dar consejos concretos y con base.

**B. Redacta la consulta.** Une la pregunta original y el contexto en un enunciado claro y neutral que recibirán los cinco asesores. Debe incluir:

1. La decisión o pregunta central
2. El contexto clave del mensaje del usuario
3. El contexto clave de los archivos (fase del negocio, público, límites, resultados pasados, cifras)
4. Qué está en juego

No añadas tu opinión ni la dirijas. Asegúrate de que cada asesor tenga contexto suficiente para concretar.

Si la consulta es demasiado vaga ("mi negocio"), haz una sola pregunta aclaratoria y sigue.

Guarda el enunciado para la transcripción.

### paso 2: convocar al consejo (5 subagentes en paralelo)

Lanza los 5 asesores a la vez como subagentes. Cada uno recibe:

1. Su identidad y forma de pensar
2. La consulta redactada
3. Una instrucción clara: responde de forma independiente, sin matizar ni buscar el equilibrio. Vuélcate en tu ángulo. Si ves un fallo grave, dilo. Si ves un potencial enorme, dilo. La síntesis viene después.

Cada respuesta tiene entre 150 y 300 palabras.

**Plantilla para cada asesor:**

```
Eres [nombre del asesor] en un consejo de asesores.

Tu forma de pensar: [descripción del asesor]

Un usuario ha traído esta consulta al consejo:

---
[consulta redactada]
---

Responde desde tu perspectiva. Sé directo y concreto. No matices ni busques el equilibrio. Vuélcate en tu ángulo; los demás asesores cubrirán el resto.

Responde en español, entre 150 y 300 palabras. Sin preámbulo, directo al análisis.
```

### paso 3: revisión entre iguales (5 subagentes en paralelo)

Este paso es lo que diferencia al consejo de preguntar 5 veces, y es el núcleo de la idea de Karpathy.

Reúne las 5 respuestas y anonimízalas como Respuesta A a E, repartiendo las letras al azar para evitar sesgos de posición.

Lanza 5 subagentes nuevos, uno por asesor. Cada revisor ve las 5 respuestas anónimas y contesta tres preguntas.

**Plantilla para cada revisor:**

```
Estás revisando el trabajo de un consejo de asesores. Cinco asesores han respondido por separado a esta consulta:

---
[consulta redactada]
---

Estas son sus respuestas, anonimizadas:

**Respuesta A:**
[respuesta]

**Respuesta B:**
[respuesta]

**Respuesta C:**
[respuesta]

**Respuesta D:**
[respuesta]

**Respuesta E:**
[respuesta]

Contesta a estas tres preguntas, concretando y citando las respuestas por su letra.

1. ¿Cuál es la respuesta más sólida y por qué? (elige una)
2. ¿Cuál tiene el mayor punto ciego y cuál es?
3. ¿Qué se les ha escapado a las cinco y el consejo debería tener en cuenta?

Responde en español, en menos de 200 palabras. Sé directo.
```

### paso 4: síntesis del presidente

Un solo agente recibe todo: la consulta, las 5 respuestas (ya sin anonimizar) y las 5 revisiones. Puede discrepar de la mayoría si los argumentos lo justifican.

**Plantilla para el presidente:**

```
Eres el presidente de un consejo de asesores. Tu trabajo es sintetizar las respuestas de 5 asesores y sus revisiones en un veredicto final.

La consulta:
---
[consulta redactada]
---

RESPUESTAS DE LOS ASESORES:

**El Crítico:**
[respuesta]

**El de Primeros Principios:**
[respuesta]

**El Expansionista:**
[respuesta]

**El Forastero:**
[respuesta]

**El Ejecutor:**
[respuesta]

REVISIONES:
[las 5 revisiones]

Redacta el veredicto en español con esta estructura exacta:

## En qué coincide el consejo
[Puntos a los que varios asesores han llegado por separado. Son señales de alta confianza.]

## En qué choca el consejo
[Desacuerdos reales, sin suavizarlos. Expón las dos partes y por qué asesores razonables discrepan.]

## Puntos ciegos detectados
[Lo que solo ha salido en la revisión entre iguales.]

## Recomendación
[Clara y accionable. No vale "depende" ni "valora ambas opciones". Una respuesta con su razonamiento.]

## Lo primero que hay que hacer
[Un único paso concreto.]

Sé directo y no te cubras. El objetivo es dar al usuario una claridad que no tendría con una sola perspectiva.
```

### paso 5: presentar el veredicto en el chat

Presenta el veredicto completo directamente en el chat, en markdown. No generes informes HTML ni archivos.

Formato:

```
## Veredicto del consejo: {tema en pocas palabras}

### En qué coincide el consejo
{contenido}

### En qué choca el consejo
{contenido}

### Puntos ciegos detectados
{contenido}

### Recomendación
{contenido}

### Lo primero que hay que hacer
{contenido}
```

Que se pueda leer de un vistazo, con viñetas. Incluye ejemplos de antes y después cuando vengan al caso.

### paso 6: guardar la transcripción (opcional)

Solo si el usuario la pide o la consulta es lo bastante importante como para volver a ella. Guárdala como `council-transcript-[fecha-hora].md` en la carpeta `active/` del proyecto.

---

## ejemplo: decisión sobre un producto

**Usuario:** "/elconsejo Estoy pensando en crear un curso de 297 $ sobre Claude Code para principiantes. Mi público son sobre todo autónomos sin perfil técnico. ¿Es buena jugada?"

**El Crítico:** "El mercado está lleno de cursos de Claude. A 297 $ compites con YouTube gratis. Tu público no es técnico, así que tendrás mucho soporte y riesgo de devoluciones..."

**El de Primeros Principios:** "¿Qué quieres conseguir? Si son ingresos, un curso es de las vías más lentas. Si es autoridad, un recurso gratuito puede rendir más..."

**El Expansionista:** "El nivel principiante para autónomos está muy desatendido. Si lo clavas, te quedas con la puerta de entrada. Los 297 $ pueden quedarse cortos..."

**El Forastero:** "No sé qué es Claude Code. Ese título no me dice si es para mí. La página tiene que vender el resultado, no la herramienta..."

**El Ejecutor:** "Un curso completo lleva de 4 a 8 semanas. Antes, haz un taller en directo de 97 $ para 50 personas. Si no lo compran, el curso tampoco..."

**Veredicto del presidente:**

*Coinciden:* hay demanda entre autónomos principiantes, pero el enfoque centrado en la herramienta no conecta con quien no es técnico.

*Chocan:* en el precio. El Crítico lo ve alto por la competencia y el Expansionista bajo por el valor. Depende de cuánto soporte y comunidad incluya.

*Punto ciego:* "Claude Code" no significa nada para el comprador.

*Recomendación:* no crees el curso todavía. Valida con una oferta más pequeña y vende el resultado (automatizar tareas y recuperar horas cada semana).

*Primer paso:* un taller en directo de 97 $ titulado "Automatiza tu primera tarea del negocio con IA".

---

## notas importantes

- **Lanza siempre los 5 asesores en paralelo.** En serie se pierde tiempo y las primeras respuestas contaminan las siguientes.
- **Anonimiza siempre en la revisión.** Si los revisores saben quién es quién, se dejan llevar por ciertas formas de pensar.
- **El presidente puede discrepar de la mayoría.** Si 4 dicen que sí pero el razonamiento del que dice que no es más fuerte, debe ponerse de su lado y explicar por qué.
- **No convoques al consejo para trivialidades.** Si hay una sola respuesta correcta, respóndela.