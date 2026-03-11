# Definición de Métricas (Plantilla ISO/IEC 9126)

A continuación definimos las métricas que hemos utilizado para caracterizar y evaluar las herramientas QA, siguiendo los campos que pide el estándar ISO/IEC 9126:

## 1. Lenguajes de programación que soporta
* **Nombre:** Variedad de lenguajes soportados.
* **Propósito:** Ver si la herramienta nos sirve para proyectos donde se usen varios lenguajes distintos, no solo Java.
* **Método de aplicación:** Revisar la documentación oficial de cada herramienta.
* **Medición / Fórmula:** Contar el número total de lenguajes que soporta.
* **Interpretación:** Cuantos más lenguajes soporte, más útil será la herramienta para futuros proyectos.
* **Tipo de escala:** Absoluta.
* **Tipo de medida:** Cuantitativa.
* **Fuente de medición:** La página web oficial de la herramienta.

## 2. Integración con repositorios
* **Nombre:** Capacidad de integración CI/CD.
* **Propósito:** Comprobar si es fácil conectar la herramienta con nuestros repositorios habituales para automatizar el análisis.
* **Método de aplicación:** Mirar en los ajustes de la herramienta qué plataformas permite conectar.
* **Medición / Fórmula:** Lista de plataformas compatibles (como GitHub, GitLab o Bitbucket).
* **Interpretación:** Si se integra con las principales plataformas, facilita mucho el trabajo del equipo.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Cualitativa.
* **Fuente de medición:** Panel de configuración de la propia herramienta.

## 3. Cantidad de métricas calculadas
* **Nombre:** Volumen de métricas de calidad.
* **Propósito:** Saber hasta qué punto profundiza la herramienta al analizar el código.
* **Método de aplicación:** Contar qué cosas analiza (por ejemplo: Bugs, Vulnerabilidades, Code Smells, Cobertura...).
* **Medición / Fórmula:** Número total de categorías o tipos de fallos que es capaz de detectar.
* **Interpretación:** A mayor número, el análisis de calidad será mucho más completo.
* **Tipo de escala:** Absoluta.
* **Tipo de medida:** Cuantitativa.
* **Fuente de medición:** El dashboard o panel principal de resultados.

## 4. Deuda Técnica
* **Nombre:** Análisis de Deuda Técnica.
* **Propósito:** Comprobar si la herramienta solo te dice el fallo, o si también te calcula cuánto tiempo te va a costar arreglarlo.
* **Método de aplicación:** Buscar en el panel de resultados si existe un indicador de tiempo o esfuerzo.
* **Medición / Fórmula:** Sí / No.
* **Interpretación:** Si la respuesta es Sí, es un gran punto a favor para planificar el trabajo del equipo.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Cualitativa.
* **Fuente de medición:** La interfaz de evaluación de la herramienta.

## 5. Gestión de falsos positivos
* **Nombre:** Revisión manual de Issues.
* **Propósito:** Ver si podemos decirle a la herramienta que ignore un fallo concreto porque en nuestro código sí tiene sentido hacerlo así.
* **Método de aplicación:** Intentar marcar un error detectado como ignorado o falso positivo.
* **Medición / Fórmula:** Sí / No (Booleano).
* **Interpretación:** Si permite hacerlo, nos ahorra tener el panel lleno de alertas.
* **Tipo de escala:** Nominal.
* **Tipo de medida:** Cualitativa.
* **Fuente de medición:** El panel de gestión de issues de la herramienta.