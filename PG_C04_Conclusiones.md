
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


### 5. Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?
