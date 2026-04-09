## Ecosistema CI/CD y Calidad de Software
Para esta práctica, nuestro grupo ha acordado seleccionar como área temática las Herramientas de Construcción, Testing y Análisis de Cobertura en Java (Ecosistema CI/CD).

Hemos elegido este nicho porque son herramientas fundamentales en el ciclo de vida del desarrollo moderno de software. Analizar proyectos como Ant (construcción), Surefire (ejecución de tests), JaCoCo (cobertura) y AssertJ (aserciones) nos permite comparar métricas en proyectos que, aunque tienen propósitos distintos, trabajan juntos en los pipelines de integración continua de cualquier empresa.

## Proyectos Analizados

### 1. Apache Ant (Analizado por: Nicolás Muñoz Miguel)
* **URL:** https://github.com/apache/ant
* **Descripción de Proyecto:** Apache Ant es una herramienta de automatización de construcción de software y despliegue basada en Java. Fue el estándar de la industria antes de la llegada de Maven, utilizando scripts XML para definir procesos. Al ser un proyecto maduro y masivo, es ideal para contrastar métricas de herencia y acoplamiento.
* **Tamaño (NCLOC):** 147.458 líneas de código.

### 2. Apache Maven Surefire (Analizado por: Josué Granados Hernández)
* **URL:** https://github.com/apache/maven-surefire
* **Descripción de Proyecto:** Apache Maven Surefire es el plugin oficial de Apache Maven encargado de ejecutar los tests unitarios durante la fase de construcción de proyectos Java. Integra frameworks de testing como JUnit y TestNG, gestionando la ejecución en procesos forkeados y la generación de informes. Al ser un componente crítico del ecosistema Maven, es ideal para analizar métricas de acoplamiento entre paquetes y complejidad ciclomática en clases de configuración.
* **Tamaño (NCLOC):** 70.620 líneas de código.

### 3. Jacoco (Analizado por: Alejandro Navas Garcia)
* **URL:** https://github.com/jacoco/jacoco
* **Descripción de Proyecto:** JaCoCo es una herramienta open-source para Java que mide la cobertura de código, analizando qué líneas se ejecutan durante las pruebas para evaluar la calidad y fiabilidad del software. Se integra con Maven y Gradle para generar reportes técnicos de ejecución y complejidad
* **Tamaño (NCLOC):** 43.988 líneas de código.

### 4. AssertJ (Analizado por: Gaspar Campos)
* **URL:** https://github.com/assertj/assertj
* **Descripción de Proyecto:** AssertJ es una librería de código abierto en Java que proporciona una API fluida para la escritura de aserciones en pruebas unitarias. Su principal objetivo es mejorar la legibilidad y expresividad de los tests, permitiendo realizar verificaciones más claras y mantenibles en comparación con frameworks tradicionales. Se integra fácilmente con herramientas como JUnit o TestNG y forma parte del ecosistema de calidad del software. Al tratarse de un framework de testing amplio y modular, resulta adecuado para analizar métricas relacionadas con complejidad, cohesión y tamaño del código.
* **Tamaño (NCLOC):** 227.784 líneas de código.