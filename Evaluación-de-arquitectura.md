

## Identificación de Concerns

### Concern 1: Adaptabilidad ante cambios funcionales frecuentes

- **Stakeholder:** Cliente y equipo de desarrollo.
- **Atributo de calidad impactado:** Modificabilidad.
- **Descripción:** Se espera que el sistema soporte la incorporación de nuevos sensores, reglas y algoritmos de forma sencilla.
- **Impacto arquitectónico:** Uso de arquitectura modular, diseño desacoplado, patrones de diseño para flexibilidad.

---

### Concern 2 - Experiencia del usuario y facilidad de uso de la aplicación web:

Otro de los concern que tenemos en consideración, es que la misma página web sea intuitiva y fácil de usar. Ahora, lo anterior tiene un gran impacto con respecto a la misma arquitectura, ya que nos impulsa a desarrollar un diseño simple y claro para el mismo usuario, lo que también nos lleva a desarrollar ciertos tipos de pruebas para verificar que todo funcione de manera correcta.


---

### Concern 3: Alta disponibilidad del sistema

- **Stakeholder:** Cliente.
- **Atributo de calidad impactado:** Disponibilidad.
- **Descripción:** El sistema debe operar continuamente, incluso ante fallas parciales.
- **Impacto arquitectónico:** Redundancia, recuperación ante fallos, monitoreo.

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