## Concerns identificados

* **Concern 1: Publicación y distribución**  
  El sistema debe ser capaz de publicar boletines en su página web, con la opción de compartirlos a través de diversos medios, como redes sociales y correo electrónico. Esto requiere la exportación en un formato estándar como PDF. Además, debe contar con un sistema de notificaciones para alertar a los usuarios sobre nuevos boletines o noticias relevantes.

* **Concern 2: Experiencia del usuario y facilidad de uso**  
  El sistema está dirigido a usuarios con distintos niveles técnicos, nacionalidades y posibles discapacidades. Por ello, se exige una interfaz clara, accesible y fácil de navegar. Elementos como una paleta de colores diferenciada según el tipo de usuario, la previsualización del boletín y la traducción automática deben ser intuitivos y fáciles de aprender. Estos aspectos impactan directamente en la usabilidad, accesibilidad y curva de aprendizaje del sistema.

* **Concern 3: Seguridad y protección de datos**  
  Dado que el sistema gestiona información científica y otra de carácter sensible, además de roles con distintos niveles de acceso, es necesario garantizar tanto la seguridad del sistema como la confianza de los usuarios. Esto implica control de acceso con autenticación y roles, respaldo periódico de datos y protección frente a accesos no autorizados. El sistema debe permitir actualizaciones seguras y trazabilidad.

---

## Impacto de las decisiones arquitectónicas

Las decisiones arquitectónicas tomadas en el sistema tienen efectos directos en atributos clave de calidad como la seguridad, la escalabilidad, la usabilidad y el rendimiento. A continuación, se describe su impacto:

* **Seguridad:**  
  La adopción de una arquitectura cliente-servidor con autenticación y autorización centralizadas permite establecer controles de acceso robustos. La inclusión de cifrado de datos en tránsito y la implementación de registros de actividad refuerzan la protección de información sensible. Estas decisiones mitigan riesgos de accesos no autorizados y aseguran la integridad de los datos.

* **Escalabilidad:**  
  La modularización del sistema en componentes independientes, organizados por vistas según el rol del usuario, favorece la escalabilidad horizontal. Esto permite que partes del sistema puedan desplegarse o extenderse de forma independiente, sin afectar el funcionamiento global. Esta separación también facilita la incorporación de nuevas funcionalidades sin comprometer el núcleo del sistema.

* **Usabilidad:**  
  El diseño de una interfaz visual intuitiva simplifica el uso del sistema. Además, la validación en múltiples capas mejora la experiencia de usuario al prevenir errores y ofrecer retroalimentación inmediata. No obstante, la búsqueda de simplicidad puede limitar la personalización de funciones más avanzadas.

* **Rendimiento:**  
  Según la magnitud de las notificaciones enviadas, el sistema puede enfrentar una carga elevada, especialmente si se adjuntan archivos pesados como boletines PDF. Asimismo, una alta frecuencia de notificaciones diarias podría resultar molesta para los usuarios, afectando no solo el rendimiento del sistema sino también la percepción que los usuarios tienen de este.

---

## Análisis sobre el abordaje de los concerns

**Concern 1:**  
El sistema permite generar boletines reutilizables y exportables, incluyendo funciones de previsualización y descarga en formato PDF. En el hito anterior, se implementó el envío de correos electrónicos ante la incorporación de un nuevo boletín. Sin embargo, aún no se ha implementado una forma de compartir boletines en redes sociales. Como se indicó en la sección de rendimiento, también se necesita un control sobre la frecuencia de notificaciones para reducir la carga del sistema y evitar saturar a los usuarios.

**Concern 2:**  
Se ha desarrollado un editor visual funcional y una estructura de navegación jerárquica, basándose en pruebas realizadas en el Hito 3. Estas decisiones mejoran la experiencia de usuarios no técnicos. No obstante, aún se requieren pruebas sistemáticas de accesibilidad, adaptación a dispositivos móviles (teléfonos, tablets, etc.) y mejoras en el flujo de interacción para evitar errores y sobrecarga visual. Aunque la paleta de colores es adecuada, se recomienda incorporar un modo nocturno, según estándares de accesibilidad.

**Concern 3:**  
El sistema incorpora autenticación por roles y control de acceso, y ha comenzado a adoptar prácticas básicas de cifrado. Sin embargo, aún falta implementar respaldos automáticos, así como protocolos de auditoría y trazabilidad. También se recomienda establecer una estrategia activa para la actualización y detección de vulnerabilidades en bibliotecas externas o integraciones.

---

## Trade-offs de los concerns

**Concern 1:**  
Automatizar la publicación en múltiples canales y formatos aporta valor a los usuarios, pero implica complejidad técnica en la integración con plataformas externas (correo, redes sociales). También requiere garantizar compatibilidad con diversos navegadores y establecer reglas claras sobre las notificaciones automáticas, lo que añade complejidad al sistema.

**Concern 2:**  
Una interfaz simplificada y accesible beneficia a los usuarios con menor experiencia técnica, pero puede limitar la personalización avanzada para usuarios más experimentados. El desafío es mantener la sencillez sin restringir funcionalidades clave ni sobrecargar la interfaz. Como se mencionó, aún faltan implementaciones visuales estándar que reduzcan la fatiga ocular, como el modo oscuro o la opción de aumentar el tamaño del texto.

**Concern 3:**  
La incorporación de mecanismos de autenticación, cifrado y control de acceso fortalece la seguridad del sistema, pero también introduce sobrecarga operativa y complejidad de mantenimiento. Si no se automatizan correctamente los respaldos y actualizaciones (lo cual aún no se ha hecho), podrían surgir vulnerabilidades o pérdida de información crítica.



