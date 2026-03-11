# Conclusiones y Elección de Herramienta

## DesigniteJava 
Durante la práctica se evaluó la herramienta DesigniteJava para analizar la calidad del código del repositorio poolobject. Esta herramienta permite realizar análisis estático de proyectos Java y detectar diferentes tipos de problemas conocidos como *code smells*, relacionados con la arquitectura, el diseño y la implementación del software.

En el análisis realizado se evaluaron un total de 133 líneas de código, organizadas en 1 paquete, 6 clases y 13 métodos. Los resultados obtenidos muestran que no se detectaron problemas de arquitectura ni de diseño en el proyecto analizado, lo que indica que la estructura del código es adecuada para el tamaño y complejidad del sistema.

Una de las principales ventajas de DesigniteJava es que está especialmente orientada a proyectos Java y permite identificar problemas de diseño que pueden afectar a la mantenibilidad del software. Además, su integración con GitHub mediante GitHub Actions facilita su uso dentro de procesos de integración continua.

Sin embargo, en comparación con otras herramientas analizadas como SonarQube o Codacy, DesigniteJava ofrece menos funcionalidades relacionadas con visualización de métricas, gestión de deuda técnica o análisis de múltiples lenguajes de programación.

En conclusión, DesigniteJava resulta una herramienta adecuada para analizar proyectos Java y detectar problemas de diseño de forma automática. No obstante, para proyectos más grandes o con múltiples lenguajes, herramientas más completas como SonarQube pueden ofrecer un análisis más global de la calidad del software.

## SonarQube
Después de estar probando SonarCloud con mi proyecto poolobject,lo que más me ha gustado es que no se queda solo en decirte si el código está bien escrito, sino que te da una visión muy real de cómo está el proyecto gracias a que se integra con los tests que ya tenía hechos.

Una de las mayores ventajas es cómo mide la deuda técnica. Te dice directamente el tiempo que te llevaría arreglar los fallos, lo cual es mucho más útil que simplemente ver una lista de errores. Además, al usarlo junto con JaCoCo, he podido ver exactamente qué líneas de mi código se están quedando sin probar. Esto es clave porque me ha permitido ver que tengo un setenta y dos por ciento de cobertura, ayudándome a localizar ese veintiocho por ciento restante que suele ser donde aparecen los fallos inesperados.

Por supuesto, no todo es perfecto. La parte más pesada ha sido la configuración inicial, ya que he tenido que modificar el pom.xml y pelearme un poco con los secretos de GitHub para que la conexión manual funcionara bien. También es verdad que los análisis hacen que el flujo de trabajo en GitHub Actions tarde un poco más en completarse cada vez que subo algo al repositorio.

Al final SonarCloud me parece la herramienta más profesional. Mientras que otras opciones solo te dan un análisis estático por encima, esta me da datos reales sobre la seguridad y la robustez del código, dándome mucha más confianza a la hora de seguir desarrollando el proyecto.


## Codacy
Durante la evaluación de Codacy sobre nuestro repositorio `poolobject`, lo que más me ha sorprendido ha sido su tremenda facilidad de configuración. A diferencia de otras herramientas más pesadas, la integración con GitHub fue casi instantánea y no requirió modificar archivos de configuración complejos en el proyecto.

En el análisis, Codacy le dió a nuestro código una calificación global de "B". Fue capaz de detectar 3 *issues* o problemas abiertos muy concretos y útiles. Por un lado, detectó problemas de diseño en el código original de Java, como el uso de la clase `Vector` (penalizando el rendimiento) y la falta de seguridad en hilos (*thread safety*) al implementar el patrón Singleton. Por otro lado, incluso analizó nuestro archivo `.yml` de GitHub Actions advirtiendo de una mejora de seguridad al importar dependencias.

Una característica muy potente de Codacy es lo visual que resulta su panel central (*Dashboard*). Te permite ver de un vistazo el porcentaje de duplicidad del código, la complejidad y gestionar la Deuda Técnica indicándote la severidad de cada fallo. Además, te da total libertad para marcar alertas como falsos positivos e ignorarlas con un solo clic para mantener el panel limpio.

En conclusión, Codacy me parece una opción fantástica si buscas una herramienta *Cloud* rápida, multipropósito (soporta más de 40 lenguajes) y con una curva de aprendizaje mínima. Aunque quizá para profundizar exclusivamente en Java a nivel hiper-técnico SonarQube sea más estándar, la interfaz amigable de Codacy y su rapidez de escaneo la hacen ideal para empezar a integrar calidad continua sin frustraciones.



## Veredicto Final del Equipo
Tras ver las cuatro herramientas evaluadas, **el equipo ha decidido elegir SonarQube** como la mejor opción global para un proyecto Java. Aunque Codacy destaca por su facilidad de uso y DesigniteJava por su análisis arquitectónico, SonarQube ofrece el equilibrio más robusto y profesional entre integración profunda (con JaCoCo y Maven), gestión detallada de la deuda técnica y control de métricas CI/CD en el ecosistema Java.