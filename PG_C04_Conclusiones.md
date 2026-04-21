
# Conclusiones de la Práctica

Respuesta a las preguntas de la Práctica:

### 1. ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de detección puede identificar falsos positivos en las entidades de código?

No, la identificación de defectos mediante reglas no es del todo objetiva. Herramientas como PMD o InCode se basan en heurísticas y patrones predefinidos por lo que analizan el código sin tener en cuenta el 100% del contexto en el que se utiliza.
Lo que provoca esto es que en muchos casos se generen falsos positivos, que son situaciones en las que la herramienta detecta un supuesto defecto que en realidad no lo es.

Por tanto, aunque estas herramientas son útiles para detectar posibles problemas siempre es necesaria una evaluación humana para determinar si es real o no.

### 2. ¿Ayudan las métricas a localizar defectos de código?

Si, las métricas de código son una herramienta muy útil para localizar posibles defectos, ya que permiten identificar zonas problemáticas de forma objetiva, como métodos muy largos o clases con demasiadas responsabilidades o código de alta complejidad.
Por ejemplo, métricas como NLOC o VG permiten detectar defectos como Long Method o código difícil de mantener.

Sin embargo, las métricas por sí solas no son suficientes para identificar todos los defectos ya que existen problemas más complejos que requieren un análisis contextual y comprensión del diseño del sistema.

En conclusión, ayudan a localizar defectos pero deben combinarse con análisis manual para obtener resultados fiables.

### 3. ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica.

No, no todos los defectos pueden localizarse exclusivamente mediante métricas numéricas. Existen defectos de naturaleza semántica o lógica que requieren entender la intención del programador o el contrato entre clases, algo que una métrica cuantitativa no siempre captura.


### 4. Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

*Fortalezas que le hemos visto:*

A diferencia de otras herramientas que solo se dedican a contar líneas o mirar sintaxis, InCode comprende de verdad cómo se relacionan las clases entre sí (acoplamiento, herencia...). Por eso es tan bueno sacando defectos de diseño puro basados en el catálogo de Martin Fowler, como el Feature Envy o las Data Class.

No se queda en la complejidad de siempre. Utiliza métricas más profundas (como ATFD o CPFD) que vienen genial para justificar técnicamente por qué un diseño es pobre.

Su interfaz agrupa directamente los fallos por tipo de defecto de diseño. Esto nos ha ahorrado bastante tiempo a la hora de buscar y clasificar.

*Debilidades que nos hemos encontrado:*

El mayor problema de la práctica ha sido que se vuelve loco con los tests. InCode evalúa los tests unitarios con las mismas reglas estrictas que el código de producción. Por eso nos sacó tantos falsos positivos en los métodos de prueba (los que llevan test o should). En un test es normalísimo encadenar llamadas o usar datos de clases externas para comprobar cosas, pero la herramienta te lo marca automáticamente como Message Chains o Feature Envy.

Al ser tan cuadriculada con las reglas y no dejar excluir los paquetes de pruebas fácilmente, te obliga a ir revisando a mano casi todo lo que saca para descartar las falsas alarmas.

PMD es comodísimo porque lo metes como plugin en Eclipse y te avisa al vuelo mientras programas. InCode requiere una ejecución independiente y es algo más pesado de configurar y usar en el día a día.

### 5. Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

Fortalezas:

PMD es muy bueno encontrando métodos que son demasiado complicados o enrevesados. Gracias a que mide la "Complejidad Ciclomática"

Tiene una función específica (CPD) que es genial para encontrar trozos de código repetidos en todo el proyecto, algo que a mano sería imposible de ver.

Lo mejor es que no solo te dice que algo está mal, sino que te da el número exacto (ej. "este método tiene 15 líneas de más")

Debilidades:

A veces es un poco pesado porque salta por cosas de estilo que no son fallos de verdad. Por ejemplo, en RuntimeData nos daba avisos por el tamaño de los comentarios, cuando en realidad esos comentarios eran necesarios para entender el código.

Como nos pasó al principio, el menú de "Check Code" no siempre sale a la primera y puede ser un poco frustrante configurar el plugin en Eclipse hasta que consigues que funcione.

A diferencia de InCode, PMD se fija mucho en fallos sueltos dentro de un método, pero le cuesta más ver problemas de diseño más generales que afectan a cómo se relacionan las clases entre sí.
