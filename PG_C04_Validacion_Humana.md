# Validación humana de la identificación

En esta sección hemos analizado la subjetividad de los defectos encontrados, verificando si se tratan de verdaderos positivos (defectos de diseño reales) o falsos positivos (falsas alarmas del proyecto JaCoCo).


### 1. Message Chains en `line_should_provide_corresponding_coverage()`
**Veredicto: Falso Positivo (Código de Testing)**

Al pasar InCode, la herramienta nos marcó una alerta de *Message Chains* (cadena de mensajes) en este método, indicando una salida de texto fuerte. 
Pero al revisar el código a mano, vi que se trata de un falso positivo. 

Como indica su propio nombre (con la palabra `should`), es un método de prueba unitaria. En la línea 114 vemos cosas como `lines.get(0).getCoverage().getInstructionCounter().getMissedCount()`. InCode penaliza esto porque cree que estamos rompiendo la encapsulación encadenando llamadas, pero en el contexto del *testing* esto es normal. El usar llamadas encadenadas en los `assertEquals` o en la preparación de los tests es una buena práctica usada por todos para que el código sea más legible. El problema aquí es que inCode aplica las mismas reglas estrictas tanto al código de producción como al código de pruebas.