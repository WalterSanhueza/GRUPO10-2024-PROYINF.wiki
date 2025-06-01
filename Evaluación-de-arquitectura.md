

## Concerns identificados

* **Concern 1: Gestión de errores y validación de datos:** La confiabilidad del sistema depende directamente de una validación rigurosa de los datos ingresados y de un manejo adecuado de errores. Para garantizar un funcionamiento estable, se han incorporado validaciones tanto en el frontend como en el backend, además de pruebas automatizadas para asegurar la robustez ante entradas inválidas o maliciosas. No obstante, este enfoque también introduce mayor complejidad en el código y puede afectar el rendimiento si no se optimiza correctamente.

* **Concern 2: Experiencia del usuario y facilidad de uso:** Dado que el sistema será utilizado por usuarios con distintos niveles técnicos, se ha priorizado una interfaz limpia, intuitiva y accesible. Se rediseñaron flujos y vistas con base en feedback recogido en pruebas anteriores, mejorando la navegación y la presentación de funciones clave. Sin embargo, existe el riesgo de limitar funcionalidades avanzadas en favor de la simplicidad, o generar sobrecarga visual si no se equilibran correctamente las opciones disponibles.

* **Concern 3: Seguridad y protección de datos:** El sistema gestiona información sensible relacionada con condiciones agrícolas, por lo que se han implementado mecanismos de autenticación, autorización y cifrado de datos. También se consideran registros de acceso y detección de actividades anómalas. Aun así, se deben enfrentar riesgos continuos como vulnerabilidades en bibliotecas externas y la necesidad de mantener una estrategia de seguridad activa frente a nuevas amenazas.




## Impacto de las decisiones arquitectónicas

Las decisiones arquitectónicas tomadas en el sistema tienen efectos directos en atributos de calidad clave como la seguridad, la escalabilidad y la usabilidad. A continuación, se describe su impacto:

* **Seguridad:** La adopción de una arquitectura cliente-servidor con autenticación y autorización centralizada ha permitido establecer controles de acceso robustos. La inclusión de cifrado de datos en tránsito, así como la implementación de registros de actividad, refuerzan la protección de información sensible. Estas decisiones mitigan riesgos de accesos no autorizados y aseguran la integridad de los datos. No obstante, requieren mantenimiento constante y revisión de dependencias para prevenir vulnerabilidades.

* **Escalabilidad:** La modularización del sistema en componentes independientes (importación de datos, análisis, editor visual, generación de boletines) favorece la escalabilidad horizontal. Esto permite que partes del sistema puedan ser desplegadas o extendidas de forma separada, según la demanda. Asimismo, la separación de responsabilidades facilita la incorporación futura de nuevas fuentes de datos o funciones sin comprometer el núcleo del sistema. Estas decisiones preparan al sistema para adaptarse a un mayor volumen de usuarios o procesamiento de datos.

* **Usabilidad:** El diseño de una interfaz visual intuitiva y la implementación de un editor WYSIWYG simplifican el uso del sistema por parte de usuarios no técnicos. El flujo de interacción ha sido optimizado con base en pruebas iterativas y retroalimentación de usuarios, lo que mejora la curva de aprendizaje. Además, la validación en múltiples capas contribuye a una experiencia de usuario más fluida, al evitar errores y dar retroalimentación inmediata. Sin embargo, la búsqueda de simplicidad también impone límites en cuanto a la personalización de ciertas funcionalidades más avanzadas.




## Análisis sobre el abordamiento de los concerns

En relación con los tres concerns identificados, el sistema implementado ha abordado parcialmente los desafíos implicados, aunque se requieren mejoras adicionales para consolidar una arquitectura robusta y alineada con los atributos de calidad esperados.

En cuanto a la gestión de errores y validación de datos, se han incorporado mecanismos básicos de validación tanto en el cliente como en el servidor, permitiendo prevenir errores comunes de entrada. Además, algunas pruebas funcionales han sido incluidas para validar el comportamiento ante datos maliciosos o inconsistentes. Sin embargo, aún es necesario fortalecer el manejo de excepciones en el backend y extender la cobertura de pruebas automatizadas para garantizar la confiabilidad del sistema en escenarios más complejos. La implementación de expresiones regulares, validaciones semánticas y mecanismos de logging estructurado serían pasos siguientes recomendados.

Respecto a la experiencia del usuario, se han hecho avances significativos a partir de los aprendizajes del Hito 3, como el rediseño del flujo de interacción del editor visual y la simplificación de la interfaz. Se ha trabajado con un enfoque iterativo, incorporando retroalimentación de usuarios reales y aplicando principios básicos de diseño accesible y jerarquía visual. Sin embargo, todavía es necesario realizar pruebas sistemáticas de usabilidad, considerar aspectos de responsividad en múltiples dispositivos y asegurar que la navegación sea consistente en todas las vistas del sistema.

En el caso de la seguridad y protección de datos, se ha avanzado en la implementación de autenticación y autorización básica, y se han considerado buenas prácticas para el cifrado de datos en tránsito. No obstante, falta incorporar una política clara de control de acceso, establecer registros de auditoría completos y considerar vulnerabilidades en bibliotecas de terceros. Además, se recomienda evaluar mecanismos como la autenticación multifactor (MFA), revisión periódica de dependencias, y pruebas de penetración (pentesting) para reforzar la seguridad del sistema.

---

## Trade-offs de los concerns

La toma de decisiones arquitectónicas para abordar los concerns identificados ha implicado distintos trade-offs que deben ser considerados cuidadosamente.

En el caso de la gestión de errores, mejorar la robustez del sistema mediante validaciones exhaustivas puede derivar en un aumento significativo de la complejidad del código y una mayor carga computacional, afectando el rendimiento general del sistema. Por ello, se debe buscar un balance entre validaciones necesarias y eficiencia, priorizando los puntos más críticos del flujo de datos.

Respecto a la experiencia del usuario, el objetivo de simplificar la interfaz puede generar tensiones con la inclusión de funcionalidades avanzadas. Existe el riesgo de omitir herramientas relevantes para usuarios expertos o agrónomos que requieran mayor control. El desafío está en mantener una UI intuitiva sin sacrificar potencia o flexibilidad, tal vez optando por modos de uso diferenciados o configuración personalizada de la interfaz.

En términos de seguridad, la implementación de protocolos robustos de autenticación y encriptación mejora la protección de los datos, pero también puede introducir sobrecarga operativa y afectar la fluidez del sistema si no se gestiona adecuadamente. Además, la necesidad constante de actualización y monitoreo puede generar una deuda operativa si no se automatizan correctamente los procesos de mantenimiento.

En síntesis, la arquitectura debe encontrar un equilibrio entre calidad, complejidad y recursos disponibles. Cada decisión debe ser evaluada no solo por su beneficio inmediato, sino también por su impacto a largo plazo en la mantenibilidad, escalabilidad y experiencia del usuario.
