# Reestimación de Historias de Usuario (HU) con Planning Poker

Para este Hito, se realizó una reestimación de las Historias de Usuario (HU) usando el método de Planning Poker y estableciendo una nueva escala de puntos de historia (story points) basada en la experiencia acumulada con los Hitos anteriores. La nueva escala considera valores de 1 a 11 puntos de historia.

## Nueva Escala de Story Points

- **1-3 puntos:** Tareas simples o pequeñas, con baja complejidad y menor tiempo de implementación.  
- **4-6 puntos:** Tareas de complejidad media, que requieren una afinada integración y trabajo de integración.  
- **7-11 puntos:** Tareas complejas, que incluyen decisiones técnicas o una mayor carga de implementación y pruebas.

---

## Reestimación de Historias de Usuario

### HU014 - Navegación por teclado

- **Estimación Original (Hito 2):** 5 puntos  
- **Nueva Estimación:** 8 puntos  
- **Justificación del Cambio:** La inspección de accesibilidad evidenció deficiencias en la navegación por teclado, como etiquetas no asociadas a elementos interactivos (`label` sin `for`) y manejo incompleto del foco. Estos ajustes requieren refactorización de varios componentes y pruebas exhaustivas, justificando un alza en la estimación.

---

### HU013 - Contraste de Colores Adecuado

- **Estimación Original (Hito 2):** 3 puntos  
- **Nueva Estimación:** 5 puntos  
- **Justificación del Cambio:** Se detectaron problemas relacionados al uso de colores poco accesibles y elementos sin distinción clara para usuarios con baja visión. Aumenta la estimación por la necesidad de revisar estilos, aplicar herramientas de verificación (como Lighthouse) y ajustar CSS con criterios de accesibilidad.

---

### HU012 - Notificaciones de actualizaciones

- **Estimación Original (Hito 2):** 4 puntos  
- **Nueva Estimación:** 6 puntos  
- **Justificación del Cambio:** El análisis de código mostró funciones sin manejo adecuado de errores ni validación de respuestas de red al recibir cambios del sistema. Esto implica mejorar el sistema de notificaciones para evitar fallos silenciosos, así como validar los datos y eventos asíncronos.

---

### HU011 - Posibilidad de exportar boletines en diferentes formatos

- **Estimación Original (Hito 2):** 6 puntos  
- **Nueva Estimación:** 8 puntos  
- **Justificación del Cambio:** La exportación en múltiples formatos (PDF, DOCX, etc.) requiere una correcta estructuración del contenido y conversión entre formatos. Se detectaron problemas en el manejo de archivos y en la generación de contenido dinámico. Esto requiere integración de librerías adicionales, validación de datos exportables y pruebas de compatibilidad.

---

### HU010 - Posibilidad de enviar boletines a través de correo electrónico

- **Estimación Original (Hito 2):** 5 puntos  
- **Nueva Estimación:** 7 puntos  
- **Justificación del Cambio:** El envío de boletines implicó desafíos no considerados inicialmente: integración con servicios de correo, validación de destinatarios y gestión de errores. Además, la inspección identificó código duplicado y lógica acoplada que afecta la mantenibilidad del módulo de envío.

---

### HU009 - Interfaz del sistema en varios lenguajes

- **Estimación Original (Hito 2):** 4 puntos  
- **Nueva Estimación:** 7 puntos  
- **Justificación del Cambio:** Aunque se planteó como una simple traducción de textos, la implementación de i18n mostró ser más compleja por la estructura actual del código. SonarQube reportó cadenas de texto hardcodeadas que requieren reemplazo por referencias a archivos de localización, lo cual implica refactorizar varios componentes y rehacer pruebas.

---

## Análisis de la Reestimación

La reestimación reflejó una mayor complejidad técnica y de integración que la considerada originalmente. La inspección de código permitió evidenciar malas prácticas como duplicación de lógica, errores de accesibilidad y problemas de mantenibilidad que afectan directamente el esfuerzo necesario. Esta evaluación permitirá una mejor planificación y priorización en futuros hitos, elevando la calidad y robustez del sistema.