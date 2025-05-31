

## Identificación de Concerns

## ⚠️ Concern 1: Gestión de errores y validación de datos

La gestión de errores y la validación de datos es un aspecto fundamental en el sistema, especialmente considerando los requisitos levantados a partir de los historiales de usuario. Este ítem involucra principalmente a los testers funcionales, el equipo de QA (aseguramiento de calidad) y al personal de soporte técnico, quienes deben asegurarse de que el sistema se comporte de forma estable. La confiabilidad es directamente impactada cuando un sistema no maneja adecuadamente errores de datos mal ingresados, por lo que es esencial que estos sean detectados y comunicados de forma clara. Se deben considerar las validaciones tanto en el frontend como en el backend, el manejo adecuado de excepciones en tiempo de ejecución y la presentación de mensajes de error útiles, que orienten al usuario en caso de ocurrir un problema.

Para responder a estas necesidades, el sistema debe admitir entradas desde ambos lados del sistema (cliente y servidor), lo que garantiza mayor robustez ante entradas inválidas o maliciosas. Además, se ha identificado como práctica recomendada el manejo de errores de datos mediante expresiones de forma consistente, facilitando el mantenimiento y el análisis posterior. También se han incorporado pruebas automatizadas que evalúan la robustez del sistema ante diferentes escenarios de uso, lo que refuerza la confiabilidad del software.

Sin embargo, este desafío técnico no está exento de consecuencias: se requiere coordinar los esfuerzos en la complejidad del código ante la necesidad de gestionar múltiples casos de error, los cuales pueden ir desde una sobrecarga en el rendimiento del sistema si no se optimizan correctamente las rutinas de validación y manejo de errores.

---

## ⚠️ Concern 2: Experiencia del usuario y facilidad de uso de la aplicación web

La experiencia de usuario es un concern crítico, especialmente porque la aplicación está dirigida a personas con distintos niveles de conocimientos técnicos, incluyendo agricultores, técnicos de terreno y encargados de monitoreo. El atributo de calidad afectado aquí es la usabilidad, ya que se busca que la interfaz sea clara, intuitiva y fácil de usar para cualquier usuario. Esto implica que la navegación del sistema debe ser fluida, que las tareas estén claramente explicadas y que las funciones principales sean accesibles en pocos clics.

Uno de los concerns más recurrentes fue las pruebas de Hito 3, donde los usuarios detectaron oportunidades de diseño que no eran la forma en que se presentaba la información. Para abordarlo, se eligió un diseño visual limpio y simplificado, con navegación jerárquica y flujos claros, lo cual mejora la curva de aprendizaje y mejora la interacción con la plataforma.

Asimismo, la arquitectura cliente-servidor contempla validaciones tanto en el frontend como en el backend, lo que mejora la experiencia del usuario y también la integridad de los datos que se procesan. Como parte del proceso iterativo del desarrollo, se han utilizado métodos activamente tales como test de usabilidad y feedback de usuarios reales, lo que permite mejorar continuamente la interfaz y ajustar aspectos específicos del diseño.

Entre los riesgos asociados, se encuentra la posibilidad de que al buscar simplicidad en el diseño, se sacrifiquen funcionalidades avanzadas que podrían resultar clave para algunos usuarios también. En este sentido, el riesgo de sobrecargar visualmente la interfaz si se intentan incluir demasiadas opciones en una sola vista. Además, si no se asegura la correcta responsividad, la experiencia podría variar significativamente entre distintos dispositivos, afectando negativamente la percepción del sistema.

---

## ⚠️ Concern 3: Seguridad y protección de datos

Un concern fundamental es la seguridad y protección de datos. Es de alta prioridad debido a que el sistema gestiona información sensible asociada a operaciones agrícolas, incluyendo condiciones del clima, alertas críticas, y posiblemente ubicaciones de unidades y sensores. Este aspecto incluye la confidencialidad para el cliente, los usuarios finales y el equipo de desarrollo.

El atributo de calidad afectado es la seguridad, ya que se busca garantizar la confidencialidad, integridad y disponibilidad de los datos manejados por el sistema. Para ello, se establece proteger los canales de acceso a usuarios autorizados mediante autenticación y autorización, así como aplicar protocolos claros sobre el acceso a la información. Como parte de las decisiones arquitectónicas, se han implementado protocolos robustos de autenticación y autorización, asegurando que solo los usuarios con permisos adecuados puedan acceder a funcionalidades específicas del sistema.

Además, se tiene en cuenta la persistencia de los datos en backend (tanto en comunicación como en reposo) mediante encriptación, lo que refuerza la protección ante ataques externos. También se han incluido mecanismos de detección y registros de acceso que permiten analizar y monitorear actividades sospechosas, facilitando el análisis posterior en caso de brechas de seguridad.

Entre los riesgos asociados, se encuentran posibles vulnerabilidades en el sistema, debido a errores en el diseño o fallos del entorno, o el uso de dependencias de terceros que pueden aumentar la latencia en algunos componentes, lo que podría afectar la experiencia de usuario. Además, la seguridad requiere actualizaciones frecuentes para protegerse de nuevas amenazas, lo cual demanda un monitoreo continuo y una estrategia activa de mantenimiento por parte del equipo de desarrollo.


---

## 3. Evaluación del diseño actual

Se analiza cómo la arquitectura aborda los concerns identificados:

| Concern | ¿Se aborda actualmente? | ¿Cómo? | ¿Qué falta? |
|--------|-------------------------|--------|-------------|
| Modificabilidad | Sí, parcialmente | Arquitectura modular, separación de responsabilidades | Falta definir interfaces más claras y pruebas de integración de nuevos módulos |
| Rendimiento | En progreso | Uso de colas, WebSockets en pruebas | Falta monitoreo real de tiempos de respuesta |
| Disponibilidad | Parcialmente | Contenedores y monitoreo básico | Falta tolerancia a fallos real y pruebas de recuperación |

---

## 4. Trade-offs identificados

- **Flexibilidad vs. Complejidad:** El uso de patrones para modificabilidad aumenta la carga de diseño.
- **Rendimiento vs. Trazabilidad:** Procesamiento asíncrono dificulta el debugging.
- **Disponibilidad vs. Costos:** Infraestructura de alta disponibilidad puede ser costosa.

---

## 5. Recomendaciones

- Mejorar la documentación de interfaces para facilitar la extensibilidad.
- Incorporar herramientas de monitoreo y logging más robustas.
- Realizar pruebas de carga y simulaciones de fallos para verificar disponibilidad real.

---

## 6. Conclusión

La arquitectura actual responde adecuadamente a varios de los *concerns* prioritarios del cliente. Sin embargo, es necesario continuar iterando para minimizar riesgos y validar las decisiones arquitectónicas tomadas.