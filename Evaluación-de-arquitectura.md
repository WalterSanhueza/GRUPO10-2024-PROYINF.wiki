# Evaluación de Arquitectura - Hito 4

## 1. Introducción

En este documento se presenta una evaluación de la arquitectura actual del sistema desarrollado por el Grupo 10, utilizando como base el método ATAM (Architecture Trade-Off Analysis Method) y el artículo “Toward Agile Architecture” (Bellomo et al., 2015).

---

## 2. Identificación de Concerns

### Concern 1: Adaptabilidad ante cambios funcionales frecuentes

- **Stakeholder:** Cliente y equipo de desarrollo.
- **Atributo de calidad impactado:** Modificabilidad.
- **Descripción:** Se espera que el sistema soporte la incorporación de nuevos sensores, reglas y algoritmos de forma sencilla.
- **Impacto arquitectónico:** Uso de arquitectura modular, diseño desacoplado, patrones de diseño para flexibilidad.

---

### Concern 2: Tiempo de respuesta ante eventos del sistema

- **Stakeholder:** Usuarios finales (agricultores, técnicos).
- **Atributo de calidad impactado:** Rendimiento (latencia).
- **Descripción:** El sistema debe responder en tiempo real ante situaciones críticas.
- **Impacto arquitectónico:** Procesamiento asincrónico, reducción de latencia en capas críticas, uso de WebSockets.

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