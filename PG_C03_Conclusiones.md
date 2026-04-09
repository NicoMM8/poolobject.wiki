## Conclusiones

**1. ¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos?**

Fijándonos en los datos de los 4 proyectos, hemos visto que Q1 y Q3 no convergen igual en 
todas las métricas. En métricas de complejidad como el WMC varían bastante de un proyecto a 
otro (el Q3 va de 6 hasta casi 19), porque cada programa tiene una arquitectura distinta y 
algunos permiten clases más densas. 
Pero por otro lado, en métricas de herencia como DIT o NOC, sí que vemos que convergen casi 
a cero en todos los proyectos. Esto nos demuestra que, por regla general en Java, se suele evitar 
hacer árboles de herencia muy profundos para no complicar el código.

**2. ¿Ocurre lo mismo con la media aritmética y la mediana?**

Con la media y la mediana no hay convergencia casi nunca. De hecho, hay mucha diferencia 
entre las dos. 
La mediana suele salir bastante baja porque la gran mayoría de las clases de un proyecto son 
pequeñitas y normales. Sin embargo, la media aritmética suele salir altísima. Esto pasa porque 
en todos los proyectos hay unas pocas clases gigantes que inflan la media y distorsionan la 
realidad. Por eso mismo, para calcular los umbrales de la práctica, tiene muchísimo más sentido 
usar los cuartiles (Q1 y Q3) que la media normal, ya que los cuartiles ignoran esos valores 
extremos. 

**3. ¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**

Sí, totalmente. De hecho, esa es la utilidad real de sacar cuartiles en la industria. 
Permite configurar herramientas que revisan el código automáticamente. Si alguien del equipo 
sube una clase con una complejidad (WMC) o un acoplamiento (CBO) que se sale del rango 
normal (por encima del Q3), el sistema lanza una alerta indicando que ahí puede haber un mal 
diseño. Te ahorra tener que leer miles de líneas a mano para buscar fallos. 
Eso sí, sirve solo como un primer filtro. La herramienta te avisa de lo que estadísticamente es 
"anómalo", pero al final siempre hace falta que un desarrollador revise si esa clase está 
realmente mal diseñada o si simplemente es compleja porque el proyecto lo requiere. 

**4. ¿Los valores de las métricas pueden depender de los tipos de software?**

Sí, los valores de las métricas dependen claramente del tipo de software. 
En la tabla se observa que cada proyecto pertenece a un tipo distinto dentro del ecosistema 
Java (herramientas de construcción como Apache Ant, plugins como Maven Surefire, 
herramientas de cobertura como JaCoCo y frameworks de testing como AssertJ), y presentan 
valores diferentes en sus métricas. 
Esto demuestra que las métricas no son universales y que dependen del propósito, tamaño y 
arquitectura del software. 

**5. ¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**

Si, creo que el proceso influye bastante en la calidad del producto. Si durante el desarrollo se 
mide de forma continua y no solo al final, es mucho más fácil detectar problemas antes de que 
se acumulen y sean difíciles de corregir. En ese sentido, integrar la medición dentro del propio 
proceso de desarrollo ayuda a que el equipo tome decisiones más informadas sobre el diseño 
del código. 
Respecto a si sería interesante añadir métricas de proceso, personalmente creo que sí, y 
bastante. Las métricas de producto nos dicen cómo está el código en un momento concreto, 
pero no nos dicen nada sobre cómo se ha llegado hasta ahí ni cómo trabaja el equipo. Algunas 
que añadiría al estudio serían la cobertura de tests, porque permite ver si el código está bien 
verificado más allá de su estructura; la tasa de defectos por módulo, que ayudaría a ver si las 
clases con métricas anómalas son también las que más fallos generan en la práctica; la 
frecuencia de cambio de ficheros en el historial de commits, que identifica qué partes del código 
son más inestables; y el tiempo medio de resolución de bugs, que refleja cómo de ágil es el 
equipo respondiendo a los problemas. Combinar todo esto con las métricas estáticas daría una 
visión mucho más real de la calidad del software.  