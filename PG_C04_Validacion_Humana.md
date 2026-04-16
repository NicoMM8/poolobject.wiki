# Validación humana de la identificación

En esta sección hemos analizado la subjetividad de los defectos encontrados, verificando si se tratan de verdaderos positivos (defectos de diseño reales) o falsos positivos (falsas alarmas del proyecto JaCoCo).


### 1. Message Chains en `line_should_provide_corresponding_coverage()`
**Veredicto: Falso Positivo (Código de Testing)**

Al pasar InCode, la herramienta nos marcó una alerta de *Message Chains* (cadena de mensajes) en este método, indicando una salida de texto fuerte. 
Pero al revisar el código a mano, vi que se trata de un falso positivo. 

Como indica su propio nombre (con la palabra `should`), es un método de prueba unitaria. En la línea 114 vemos cosas como `lines.get(0).getCoverage().getInstructionCounter().getMissedCount()`. InCode penaliza esto porque cree que estamos rompiendo la encapsulación encadenando llamadas, pero en el contexto del *testing* esto es normal. El usar llamadas encadenadas en los `assertEquals` o en la preparación de los tests es una buena práctica usada por todos para que el código sea más legible. El problema aquí es que inCode aplica las mismas reglas estrictas tanto al código de producción como al código de pruebas.

### 2. Data Class en `ClassCoverageImpl`
**Veredicto: Verdadero Positivo**

La herramienta inCode marcó esta clase en la categoría de "Data Class". Lo que indica es que hay multitud de métodos de acceso (`accessor methods: many`), una mucha intensidad de entrada (`incoming intensity: strong`, porque muchas clases externas la llaman para pedirle datos) y una cohesión muy débil (`cohesion: weak`).

He revisado el código fuente manualmente, y se puede ver que InCode ha acertado. La clase actúa como un mero contenedor de información para almacenar los datos de la cobertura (identificador de la clase, nombre, firmas, interfaces implementadas). Su código es una lista de atributos privados con sus respectivos *getters* y *setters*. No tiene lógica de negocio o comportamiento complejo propio. Y esto rompe el principio de encapsulación, convirtiéndolo en un verdadero positivo, aunque en Java sea común usar este tipo de estructuras como DTOs (Data Transfer Objects).

### 3. Long Method en `getInverted()`
**Veredicto: Verdadero Positivo**

Durante el análisis con PMD se detectó una advertencia de complejidad ciclomática en el método `getInverted()` de la clase `MethodInstrumenter`. Esta alerta indica que el método presenta múltiples caminos de ejecución debido al uso de una estructura `switch` con numerosos casos.

Al revisar el código manualmente, se confirma que el método contiene una gran cantidad de ramas condicionales, lo que incrementa su complejidad y dificulta su mantenimiento. Este tipo de estructura es propensa a errores y complica su comprensión, especialmente si se añaden nuevos casos en el futuro.

Por tanto, se considera un verdadero positivo, ya que el defecto detectado refleja un problema real en el diseño del método.

### 4. CommentSize y CommentRequired en `RuntimeData`
**Veredicto: Falso Positivo**

Durante el análisis con PMD se detectaron advertencias relacionadas con el tamaño de los comentarios (`CommentSize`) y la ausencia de comentarios (`CommentRequired`) en la clase `RuntimeData` del paquete `org.jacoco.core.runtime`.

Tras revisar manualmente el código, se observa que estos comentarios son necesarios para entender la lógica compleja del sistema, especialmente en la generación de bytecode y gestión de datos de ejecución. En este contexto, el tamaño de los comentarios no representa un problema, sino una mejora en la comprensión del código.

Por tanto, se consideran falsos positivos, ya que PMD detecta problemas de estilo que no afectan al diseño ni a la mantenibilidad del software.