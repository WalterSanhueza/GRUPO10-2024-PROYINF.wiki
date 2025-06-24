# Reestimación de Historias de Usuario (HU) con Planning Poker

Para este Hito, se realizó una reestimación de las Historias de Usuario (HU) usando el método de Planning Poker y estableciendo una nueva escala de puntos de historia (story points) basada en la experiencia acumulada con los Hitos anteriores. La nueva escala considera valores de 1 a 11 puntos de historia.

## Nueva Escala de Story Points

- **1-3 puntos:** Tareas simples o pequeñas, con baja complejidad y menor tiempo de implementación.  
- **4-6 puntos:** Tareas de complejidad media, que requieren una afinada integración y trabajo de integración.  
- **7-11 puntos:** Tareas complejas, que incluyen decisiones técnicas o una mayor carga de implementación y pruebas.

---

## Reestimación de Historias de Usuario

### HU014 - Navegación por teclado

- **Estimación anterior:** 13 puntos  
- **Nueva Estimación:** 2 puntos  
- **Justificación del Cambio:** Si bien se detectaron detalles relacionados con el foco y etiquetas accesibles, la solución involucra ajustes puntuales en componentes ya desarrollados. Gracias a la modularidad del frontend, la tarea se reduce a una intervención localizada, fácilmente verificable mediante herramientas de accesibilidad automática.

---

### HU013 - Contraste de Colores Adecuado

- **Estimación anterior:** 20 puntos  
- **Nueva Estimación:** 4 puntos  
- **Justificación del Cambio:** La corrección del contraste implica actualizar algunas clases CSS y revisar estilos visuales. Si bien es importante en términos de accesibilidad, la solución no requiere refactorización profunda ni cambios funcionales, por lo que se cataloga como una tarea de complejidad media-baja.

---

### HU012 - Notificaciones de actualizaciones

- **Estimación anterior:** 13 puntos  
- **Nueva Estimación:** 7 puntos  
- **Justificación del Cambio:** La gestión de eventos asincrónicos y el tratamiento de errores requiere una reestructuración del sistema de notificaciones. Además, se deben validar respuestas del backend y considerar pruebas en múltiples escenarios, lo cual implica una tarea compleja y crítica para la experiencia de usuario.

---

### HU011 - Posibilidad de exportar boletines en diferentes formatos

- **Estimación anterior:** 20 puntos  
- **Nueva Estimación:** 5 puntos  
- **Justificación del Cambio:** Si bien la exportación multi-formato es relevante, actualmente se cuenta con bibliotecas de soporte que facilitan la tarea. Se requerirá una configuración adecuada y pruebas de formato, pero sin una reestructuración mayor del sistema.

---

### HU010 - Posibilidad de enviar boletines a través de correo electrónico

- **Estimación anterior:** 8 puntos  
- **Nueva Estimación:** 7 puntos  
- **Justificación del Cambio:** La implementación del envío de boletines por correo electrónico requirió más trabajo del inicialmente previsto. Se utilizó PHPMailer, lo que implicó integrar una librería externa, configurar correctamente los parámetros SMTP, y resolver temas de autenticación como la generación de contraseñas específicas de aplicación. También fue necesario crear y validar una cuenta de correo institucional para las pruebas, además de manejar y arreglar detalles para el correcto funcionamiento de la API (como credenciales inválidas, modificación de la BDD, puertos bloqueados o restricciones de spam). Este conjunto de tareas técnicas, más las pruebas funcionales necesarias y lo poco relacionados que estábamos con la misma API, justifican una estimación alta dentro de la escala.

---

### HU009 - Interfaz del sistema en varios lenguajes

- **Estimación anterior:** 20 puntos  
- **Nueva Estimación:** 9 puntos  
- **Justificación del Cambio:** La implementación implico varios problemas al momento de realizar la interfaz multilenguaje. Se ocuparon en un inicio herramientas API para esta tarea pero existían problemas para mantener estas en el tiempo, por lo que se decidió de manera unánime realizar un diccionario manual con las palabras ocupadas en la interfaz de la pagina, esta tarea resulto en una carga de trabajo mas alta a la esperada en un inicio.

---

## Análisis de la Reestimación

La nueva estimación se ajusta a una mejor comprensión del alcance real de cada historia de usuario. Gracias a la experiencia previa y la inspección detallada del código con herramientas como SonarQube, fue posible identificar qué tareas requerían menos esfuerzo del estimado inicial, y cuáles implican una mayor intervención técnica. Esto permite una planificación más precisa para próximos hitos, enfocada en calidad, eficiencia y sostenibilidad del sistema.