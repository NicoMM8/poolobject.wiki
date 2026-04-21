# PG_C04_Entidades con defecto

## 1. Selección y Justificación del Proyecto

Para esta práctica hemos decidido analizar el proyecto **JaCoCo** (Java Code Coverage). 

En un principio nuestra intención era trabajar con **Apache Ant**. Sin embargo, nos topamos con un bloqueo técnico: al intentar procesarlo con InCode, nos dimos cuenta de que el repositorio rondaba las 290.000 líneas de código. La versión gratuita de la herramienta (sin licencia comercial) no era capaz de analizar un volumen tan grande correctamente.

Ante esta limitación, decidimos pivotar hacia JaCoCo. Ya teníamos experiencia con este proyecto porque fue una de nuestras elecciones en la práctica anterior (análisis de medidas), así que sabíamos de antemano que su tamaño era inferior a las 100.000 líneas de código. Esto lo hacía perfecto para sortear la restricción de la licencia gratuita de InCode y poder extraer los datos sin problemas.

Además de solucionar este impedimento técnico, JaCoCo sigue cumpliendo con todos los criterios exigidos en el enunciado:
* **Lenguaje y Disponibilidad:** Es código 100% Java alojado en GitHub y cuenta con licencia OpenSource (EPL), permitiendo su estudio sin restricciones legales.
* **Madurez y Relevancia:** Es el estándar actual de la industria para medir la cobertura en Java, siendo un proyecto muy estable e integrado de forma nativa en entornos como Maven, Gradle o SonarQube.

---

## 2. Resultados de Detección

En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:

C1: Nombre del defecto.

C2: Tipo de la entidad [subsistema|clase|método].

C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 

C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  

C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.

C6: Otras consultas aplicadas para la detección.



| C1: Nombre del defecto (Categoría) | C2: Tipo | C3: Nombre cualificado de la entidad | C4: Rango de líneas y Enlace | C5: Métricas e Intervalos | C6: Consultas / Herramienta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *Message Chains* | Método | `org.jacoco.core.test.validation.SourceTest.line_should_provide_corresponding_coverage()` | L101-120.[Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core.test/src/org/jacoco/core/test/validation/SourceTest.java#L101-L120)| Outgoing intensity: strong. Call external accessors: several. Code length: long. | Detectado con InCode |
| *Data Class* | Clase | `org.jacoco.core.internal.analysis.ClassCoverageImpl` | L14-160. [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/internal/analysis/ClassCoverageImpl.java) | Accessor methods: many. Cohesion: weak. Incoming intensity: strong. | Detectado con InCode |
| *Long Method* | Método | `org.jacoco.core.internal.instr.MethodInstrumenter.getInverted()` | L73-109. [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/internal/instr/MethodInstrumenter.java#L73-L110) | Cyclomatic complexity: high. Switch statement with multiple branches. Control flow: complex. | Detectado con PMD |
| *Inappropriate Intimacy* | Método | `org.jacoco.core.runtime.RuntimeData.equals()` | L161-166. [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/runtime/RuntimeData.java#L161-L166) | Equals overridden without hashCode. Contract consistency: broken. | Detectado con PMD |
| *Switch Statements* | Método | `org.jacoco.core.internal.flow.LabelInfo.isSuccessor()` | L106-109. [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/internal/flow/LabelInfo.java#L106-L109) | Conditional logic: simple but repeated. Use of ternary operator. Control flow: fragmented. | Detectado con PMD |
| Feature Envy | Método | `org.jacoco.core.internal.analysis.MethodCoverageImplTest.testApplyFragment()` | L146-165 . [Ver código en GitHub] (https://github.com/jacoco/jacoco/blob/master/org.jacoco.core.test/src/org/jacoco/core/internal/analysis/MethodCoverageImplTest.java#L146-165)| ATFD (Access To Foreign Data): 7. CPFD (Capsules Providing Foreign Data): 2. OCIO (Outgoing Coupling Intensity): 6 ALD (Access to Local Data): 0 LOC (Lines of Code): 24| Detectado con InCode|
| *Refused Bequest* | Clase | `org.jacoco.core.runtime.RuntimeData` | L161 | Violations:1, Violations/KLOC:14.3, Violations/Method:0.1 | PMD:OverrideBothEqualsAndHashcode |
| *Long Method* | Método | `org.jacoco.core.internal.instr.InstrSupport` | [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/internal/instr/InstrSupport.java) | Violations/Method: 4.38 | PMD:ExcessiveMethodLength |
| *Switch Statements* | Método | `org.jacoco.core.runtime.CommandLineSupport` | L86 [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/runtime/CommandLineSupport.java) | SwitchDensity: 1.00 | PMD:Design.SwitchDensity |
| *Complex Logic* | Método | `org.jacoco.core.internal.flow.MethodProbesAdapter` | L125 [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/internal/flow/MethodProbesAdapter.java) | CyclomaticComplexity: 1 | PMD:Design.CyclomaticComplexity |
| *Large Class* | Clase | `org.jacoco.core.internal.instr.ProbeInserter` | [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/internal/instr/ProbeInserter.java) | Violations: 22 | PMD:Design.ExcessiveClassLength |
| *Lazy Class* | Clase | `org.jacoco.core.internal.flow.MethodProbesVisitor` | L77,122,51 | UncommentedEmptyMethod: 5 | PMD:UncommentedEmptyMethodBody |
| *Data Class* | Clase | `org.jacoco.core.internal.data.CRC64` | [Ver código en GitHub](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/internal/data/CRC64.java) | Violations/Method: 3.00 | PMD:Design.DataClass |
| ** | ** | ** | ** | ** | ** |