## Conclusiones

Para rematar la práctica, hemos comparado nuestra media final con los umbrales que trae SourceMeter por defecto. 

En general, se nota que los 4 proyectos (Ant, Surefire, JaCoCo y AssertJ) tienen muy buena salud. Nuestra media ponderada se queda bastante lejos de los límites de peligro (por ejemplo, nos sale un WMC de 9,55 y el límite crítico para que pite la herramienta es 115). 

Esto tiene sentido porque son proyectos Open Source muy maduros y con mucho mantenimiento detrás.

Aún así, gracias a usar los cuartiles hemos podido ver que siempre hay "clases rebeldes". 

Por ejemplo, en Apache Ant hemos detectado que hay clases que se disparan en el Q3 por encima de 18 en complejidad. Esas son justo las "entidades anómalas" de las que habla el enunciado y que un equipo tendría que revisar a mano o refactorizar.

Por último, nos hemos dado cuenta de que hacer la media ponderada por tamaño (NCLOC) era súper necesario. Si hubiéramos hecho una media normal, el tamaño gigante de AssertJ habría arrastrado todos los números, pero al ponderarlo nos ha quedado un umbral general bastante realista para evaluar otras herramientas Java en el futuro.

Hemos usado para calcular la medida NCLOC el archivo Component.csv, la medida TLLOC.