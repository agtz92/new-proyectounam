---
title: 'Conectivos lógicos: negación, conjunción y disyunción'
date: '2026-12-03T14:09:00.446Z'
featuredimage: /assets/evergreen/conectivos-logicos-negacion-conjuncion-disyuncion.jpg
categoria: Preguntas de Examen
tags:
  - logica
  - conectivos
  - tablas
  - examen
  - admision
short-description: >-
  Aprende los conectivos lógicos con tablas de verdad sencillas, ejemplos
  cotidianos y trampas de examen: negación, conjunción, disyunción y De Morgan.
dificultad: Preparatoria / Universidad
mk1: >-
  Si ya viste tablas de verdad en clase pero todavía te cuesta leer una fórmula
  como ¬(p ∧ q) sin dudar, este artículo es para ti. Los conectivos lógicos son
  los operadores que unen proposiciones simples para formar proposiciones
  compuestas, y de ellos depende el valor de verdad final de toda la expresión.


  La respuesta corta: los tres conectivos básicos son la negación (¬, «no»), la
  conjunción (∧, «y») y la disyunción (∨, «o» en sentido inclusivo). La negación
  invierte el valor de verdad; la conjunción es verdadera solo si sus dos partes
  lo son; la disyunción es falsa solo si ambas partes son falsas.


  En el examen de lógica, los reactivos rara vez piden solo definir un símbolo.
  Lo común es que te den una fórmula con valores para sus variables y te pidan
  el resultado, o que te pregunten cuándo es falsa una expresión. Por eso
  conviene entender la lógica de cada operador y no solo memorizar su tabla.


  Más abajo encontrarás la tabla de cada conectivo, un método de llenado en tres
  pasos, ejemplos de la vida diaria, las trampas típicas del lenguaje natural y
  un mini-quiz con respuestas. Antes de estudiar, revisa la guía oficial de tu
  convocatoria de admisión (UNAM, IPN o COMIPEMS, según tu caso) para confirmar
  qué temas de lógica se evalúan.


  ## Qué son los conectivos lógicos y para qué sirven


  **Frase de enfoque: un conectivo combina o transforma valores de verdad, no el
  contenido de las frases.**


  Una proposición es una oración que puede ser verdadera o falsa. «Hoy llueve en
  la CDMX» es una proposición; «¡Qué bonito día!» no lo es, porque no tiene
  valor de verdad. Un conectivo toma una o dos proposiciones y devuelve una
  proposición compuesta cuyo valor depende de los valores de las partes.


  No todos los textos listan el mismo número de conectivos. El [curso de
  Stanford
  CS103](https://web.stanford.edu/class/archive/cs/cs103/cs103.1232/lectures/03/Condensed%20Slides.pdf)
  trabaja con siete conectivos proposicionales, mientras que otros materiales
  mencionan cinco, porque algunos se pueden definir a partir de otros. Para tu
  examen, lo importante es dominar los tres básicos: ¬, ∧ y ∨. De hecho, con
  ellos se puede expresar, en lo esencial, toda la lógica proposicional clásica,
  según la [Stanford Encyclopedia of
  Philosophy](https://plato.stanford.edu/entries/logic-propositional/).


  Una forma sencilla de reconocer un conectivo es leer el símbolo como una
  palabra: ¬ se lee «no», ∧ se lee «y» y ∨ se lee «o». Ese es el punto de
  partida, pero el significado exacto lo define la tabla de verdad, no el uso
  cotidiano de la palabra.
mk2: >-
  ## Negación (¬): invertir el valor


  **Frase de enfoque: la negación siempre produce el valor contrario al de la
  proposición original.**


  Si p es verdadera, ¬p es falsa; si p es falsa, ¬p es verdadera. Su tabla es:


  <table>

  <thead><tr><th>p</th><th>¬p</th></tr></thead>

  <tbody><tr><td>V</td><td>F</td></tr><tr><td>F</td><td>V</td></tr></tbody>

  </table>


  Ejemplo: sea p = «Hay clase de lógica hoy». Si la clase sí se da (p = V),
  entonces ¬p = «No hay clase de lógica hoy» es falsa. Un error frecuente es
  creer que la negación de «Hay clase» es «Hoy es sábado». Eso no es la
  negación; la negación solo cambia el valor de verdad de la misma proposición.


  **Pregunta tipo:** si p = V, ¿cuál es el valor de ¬(¬p)?


  **Respuesta:** V. Dos negaciones se cancelan, así que ¬(¬p) tiene siempre el
  mismo valor que p. Este tipo de reactivo revisa si entiendes que la negación
  es una operación que, aplicada dos veces, regresa al valor original.


  ## Conjunción (∧): las dos partes deben cumplirse


  **Frase de enfoque: la conjunción exige que ambas proposiciones sean
  verdaderas al mismo tiempo.**


  p ∧ q se lee «p y q». Solo es verdadera cuando p y q son verdaderas. Con dos
  variables, la tabla tiene cuatro filas:


  <table>

  <thead><tr><th>p</th><th>q</th><th>p ∧ q</th></tr></thead>

  <tbody><tr><td>V</td><td>V</td><td>V</td></tr><tr><td>V</td><td>F</td><td>F</td></tr><tr><td>F</td><td>V</td><td>F</td></tr><tr><td>F</td><td>F</td><td>F</td></tr></tbody>

  </table>


  Ejemplo cotidiano: imagina que para pasar el torniquete del Metro debes tener
  boleto válido y saldo suficiente en tu tarjeta. Sea p = «Tienes boleto válido»
  y q = «Tienes saldo suficiente». La regla es p ∧ q. Si tienes boleto pero el
  saldo se agotó (p = V, q = F), la conjunción es falsa: basta una parte falsa
  para que todo falle.


  **Pregunta tipo:** sean p = V, q = F y r = V. ¿Cuál es el valor de (p ∧ q) ∧
  r?


  **Respuesta:** p ∧ q = F, y después F ∧ V = F. Con un solo componente falso,
  toda la conjunción falla, sin importar cuántas partes verdaderas haya.
mk3: >-
  ## Disyunción (∨): cuándo basta con una


  **Frase de enfoque: la disyunción inclusiva es falsa solo cuando ambas partes
  son falsas.**


  p ∨ q se lee «p o q» en sentido inclusivo: basta que una parte sea verdadera,
  o que lo sean las dos. Su tabla es:


  <table>

  <thead><tr><th>p</th><th>q</th><th>p ∨ q</th></tr></thead>

  <tbody><tr><td>V</td><td>V</td><td>V</td></tr><tr><td>V</td><td>F</td><td>V</td></tr><tr><td>F</td><td>V</td><td>V</td></tr><tr><td>F</td><td>F</td><td>F</td></tr></tbody>

  </table>


  Ejemplo de calificaciones: imagina un reglamento que dice «Tienes derecho a
  repetir el examen si faltaste a una sesión o si tu promedio está por debajo
  del mínimo». Sea p = «Faltaste a una sesión» y q = «Tu promedio está por
  debajo del mínimo». Si ambas cosas son ciertas, la condición sigue siendo
  verdadera, porque el «o» no excluye el otro caso. Solo es falsa cuando no
  faltaste y tu promedio no está bajo.


  **Pregunta tipo:** ¿cuál es el valor de (p ∨ q) ∧ ¬p si p = F y q = F?


  **Respuesta:** p ∨ q = F, ¬p = V, y F ∧ V = F. La expresión es falsa. Observa
  que primero se resuelve el paréntesis y después se aplica la conjunción.


  ## Trampas de examen: el «o» ambiguo y la Ley de De Morgan


  **Frase de enfoque: en el lenguaje natural el «o» puede cambiar de sentido, y
  al negar un conectivo compuesto el error más común es olvidar cambiar el
  operador.**


  ### El «o» inclusivo frente al «o bien… o bien» exclusivo


  En español cotidiano, el «o» puede significar «uno u otro, o ambos» o «uno u
  otro, pero no los dos». Cuando la frase dice «o bien… o bien», casi siempre se
  entiende como exclusiva: «O bien pagas en efectivo, o bien pagas con tarjeta»
  implica que eliges una sola opción. Esa operación se llama disyunción
  exclusiva y es verdadera solo cuando los valores de p y q son distintos.


  En la lógica proposicional estándar, el símbolo ∨ es inclusivo. Si el reactivo
  no especifica lo contrario, usa la tabla inclusiva. Si ves «o bien… o bien»,
  piensa en la exclusiva. Esa diferencia suele ser fuente de errores en los
  exámenes.


  ### Negar conjunciones y disyunciones con De Morgan


  La Ley de De Morgan indica cómo negar una conjunción o una disyunción:


  - ¬(p ∧ q) equivale a ¬p ∨ ¬q

  - ¬(p ∨ q) equivale a ¬p ∧ ¬q


  En palabras: al negar, cambias el operador («y» por «o», o «o» por «y») y
  niegas cada parte. La misma regla aparece en programación: en código, «not (a
  and b)» equivale a «(not a) or (not b)». Puedes practicarla con los
  [ejercicios resueltos de
  Mathbasics](https://mathbasics.com.mx/tablas-de-verdad).


  Un ejemplo hablado: «Compré tortillas y salsa» es p ∧ q. Su negación no es «No
  compré tortillas y no compré salsa», sino «No compré tortillas o no compré
  salsa», que es ¬p ∨ ¬q. En cambio, «Llueve o hace frío» es p ∨ q, y su
  negación es «No llueve y no hace frío», o dicho de otra forma, «ni llueve ni
  hace frío». La comparación de los errores típicos es:


  <table>

  <thead><tr><th>Expresión</th><th>Negación correcta</th><th>Error
  común</th></tr></thead>

  <tbody><tr><td>¬(p ∧ q)</td><td>¬p ∨ ¬q</td><td>¬p ∧ ¬q</td></tr><tr><td>¬(p ∨
  q)</td><td>¬p ∧ ¬q</td><td>¬p ∨ ¬q</td></tr></tbody>

  </table>
mk4: >-
  ## Método en tres pasos para llenar una tabla de verdad


  **Frase de enfoque: cuenta las filas, llena las columnas base y resuelve por
  niveles de paréntesis.**


  **Paso 1. Cuenta las filas.** Con dos variables hay cuatro combinaciones; con
  tres, ocho. El número de filas es 2 elevado al número de variables. Un ejemplo
  de tabla de ocho filas aparece en [Trasteando en la
  escuela](https://trasteandoenlaescuela.com/tablas-de-verdad/).


  **Paso 2. Llena las columnas base por mitades.** La primera variable empieza
  con la mitad de V y la mitad de F. La segunda alterna en bloques de la mitad
  del tamaño anterior, y así sucesivamente. Con tres variables p, q y r quedan
  así:


  - p: V V V V F F F F

  - q: V V F F V V F F

  - r: V F V F V F V F


  Este método de llenado por mitades es el que describe
  [Wikilibros](https://es.wikibooks.org/wiki/Matem%C3%A1ticas/L%C3%B3gica/Conectivos_L%C3%B3gicos_y_tablas)
  para construir tablas de forma ordenada.


  **Paso 3. Resuelve por niveles.** Empieza con lo que está dentro de los
  paréntesis y avanza hacia afuera. Por ejemplo, para (p ∧ q) ∨ ¬r:


  <table>

  <thead><tr><th>p</th><th>q</th><th>r</th><th>p ∧ q</th><th>¬r</th><th>(p ∧ q)
  ∨ ¬r</th></tr></thead>

  <tbody><tr><td>V</td><td>V</td><td>V</td><td>V</td><td>F</td><td>V</td></tr><tr><td>V</td><td>V</td><td>F</td><td>V</td><td>V</td><td>V</td></tr><tr><td>V</td><td>F</td><td>V</td><td>F</td><td>F</td><td>F</td></tr><tr><td>V</td><td>F</td><td>F</td><td>F</td><td>V</td><td>V</td></tr><tr><td>F</td><td>V</td><td>V</td><td>F</td><td>F</td><td>F</td></tr><tr><td>F</td><td>V</td><td>F</td><td>F</td><td>V</td><td>V</td></tr><tr><td>F</td><td>F</td><td>V</td><td>F</td><td>F</td><td>F</td></tr><tr><td>F</td><td>F</td><td>F</td><td>F</td><td>V</td><td>V</td></tr></tbody>

  </table>


  Si el resultado de una fila no coincide con tu cálculo, revisa de izquierda a
  derecha las columnas intermedias antes de corregir la final.


  ## Mini-quiz con respuestas


  **Frase de enfoque: resuelve cada reactivo antes de leer la respuesta.**


  1. Si p = F y q = V, ¿cuánto vale p ∨ q?

  2. Si p = V y q = F, ¿cuánto vale ¬(p ∧ q)?

  3. ¿Cuál es la negación correcta de «Estudio lógica o repaso química»?

  4. Con p = V, q = V y r = F, ¿cuánto vale (p ∧ ¬q) ∨ r?


  **Respuestas:**


  1. V. Basta una parte verdadera en la disyunción inclusiva.

  2. V. Como p ∧ q = F, su negación es V. Comprobación con ¬p ∨ ¬q: F ∨ V = V.

  3. «No estudio lógica y no repaso química». Se cambia el «o» por «y» y se
  niega cada parte.

  4. F. ¬q = F, así que p ∧ ¬q = F; luego F ∨ r = F ∨ F = F.
mk5: >-
  ## Repaso práctico antes del examen


  **Frase de enfoque: estas son las ideas que conviene dominar sin pensarlo dos
  veces.**


  - La negación invierte el valor de verdad.

  - La conjunción es verdadera solo si ambas partes son verdaderas.

  - La disyunción inclusiva es falsa solo si ambas partes son falsas.

  - Con dos variables hay 4 filas; con tres, 8.

  - Al negar una conjunción o una disyunción, cambia el operador y niega cada
  parte (De Morgan).

  - El «o bien… o bien» es exclusivo; el ∨ de la lógica estándar es inclusivo.

  - Si tu examen incluye la condicional, recuerda que es falsa solo cuando el
  antecedente es verdadero y el consecuente es falso.


  Puedes seguir practicando con más guías de lógica en AntesdelExamen, sobre
  todo si quieres reforzar tablas y ejercicios antes de tu examen de admisión.


  ## Referencias


  - Stanford Encyclopedia of Philosophy, «Propositional Logic»:
  https://plato.stanford.edu/entries/logic-propositional/

  - Stanford CS103, «Propositional Logic» (diapositivas en inglés):
  https://web.stanford.edu/class/archive/cs/cs103/cs103.1232/lectures/03/Condensed%20Slides.pdf

  - Wikilibros, «Matemáticas/Lógica/Conectivos Lógicos y tablas»:
  https://es.wikibooks.org/wiki/Matem%C3%A1ticas/L%C3%B3gica/Conectivos_L%C3%B3gicos_y_tablas

  - Mathbasics, «Tablas de Verdad: Conectivos Lógicos y Ejercicios Resueltos»:
  https://mathbasics.com.mx/tablas-de-verdad

  - Trasteando en la escuela, «Tablas de verdad: conectores lógicos»:
  https://trasteandoenlaescuela.com/tablas-de-verdad/


  ## Preguntas frecuentes


  ### ¿Qué es un conectivo lógico?


  Es un operador que combina o modifica una o dos proposiciones para formar una
  proposición compuesta. Su valor de verdad se calcula con una tabla.


  ### ¿Cuántas filas tiene una tabla de verdad con tres variables?


  Tiene ocho filas, porque cada variable duplica las combinaciones posibles (2 ×
  2 × 2 = 8).


  ### ¿Qué significa «ni… ni» en lógica?


  Significa que ambas proposiciones son falsas. «Ni p ni q» se escribe ¬p ∧ ¬q,
  que equivale a ¬(p ∨ q) según De Morgan.


  ### ¿Para qué sirven estos operadores en programación?


  Los lenguajes de programación usan operadores como and, or y not con las
  mismas tablas. Por eso entender De Morgan ayuda a simplificar condiciones en
  código.


  ## Conclusión


  Negación, conjunción y disyunción son la base de casi cualquier reactivo de
  lógica. Si entiendes qué hace cada tabla, identificas el «o» correcto según el
  contexto y practicas la Ley de De Morgan con ejemplos, llegarás mejor
  preparado al examen. Empieza por resolver el mini-quiz sin mirar las
  respuestas y repite las tablas hasta completarlas de memoria.
---

