# Evaluación de Herramientas QA

En esta sección comparamos las herramientas analizadas. 

## 1. Tabla Comparativa

| Métrica / Característica | Codacy | DesigniteJava Action | DeepSource | SonarQube |
| :--- | :--- | :--- | :--- | :--- |
| **Lenguajes soportados** | Java, Python, JS, C++, Go, etc(https://docs.codacy.com/getting-started/supported-languages-and-tools/) | Java | Java, Go, Python, JS/TS, Ruby, PHP, Scala, Rust, C#, C/C++, Kotlin, Swift, Docker, Terraform, SQL… | Java, C++, Python, Go, Js ... |
| **Integración repositorios** | GitHub, GitLab, Bitbucket | GitHub (GitHub Actions) | GitHub  | GitHub, GitLab, Azure, DevOps |
| **Cloud / Independiente** | Cloud (SaaS) y Self-hosted (Enterprise) | GitHub Action (Cl/CD) | Solo Cloud | GitHub Action (Cl/CD) |
| **Métricas que calcula** | Issues de calidad, Seguridad, Cobertura, Duplicidad, Complejidad | LOC, clases, métodos, architecture smells, design smells, implementation smells | Issues, Anti-patterns, Bug Risk, Security, Style, Performance, Duplicate code | Bugs, Vulnerabilidades, Cobertura, Duplicados, Complejidad, Duda |
| **Analiza Deuda Técnica** | Sí | Si | Sí  | Si |
| **Falsos positivos** | Sí | No | Sí | Si (permite marcarlos) |
| **Licencia** | Gratis para repos públicos / Comercial | Comercial/Trial | Free para repos públicos | Gratis para repos publicos |

## 2. Enlaces en Vídeo

A continuación se enlazan los vídeos demostrativos de cada herramienta analizando nuestro repositorio `poolobject`:

* **Codacy:** [<https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/nmm1020_alu_ubu_es/IQDPlMDH1_EhTqNyWa5GTOk0AWlXlz10MjNN2DaLU9qpZvc?e=ANdgJc>]
* **DesigniteJava Action:** [<https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/gcf1006_alu_ubu_es/IQC2hbyzHuVTQ5qJ-PMkyIZTAVnuCF2Ns6FKFIkdQcABqKw?email=clopezno%40ubu.es&e=524y1x>]
* **DeepSource:** [<https://universidaddeburgos-my.sharepoint.com/:v:/r/personal/jgh1006_alu_ubu_es/Documents/DeepSource-Josu%C3%A9Granados.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=1cXwXB>]
* **SonarQube:** [<https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/ang1007_alu_ubu_es/IQBHlcJarJq-Q5g81Y81BF2nAQIo4qi3gXJmpggld9jZDQo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=k7zP4M>]