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