La inspección se llevo a cabo a traves de Sonarqube, donde se resolvieron 3 quality issues:

## Issues Detectados

![Texto alternativo](https://media.discordapp.net/attachments/1370174713220825088/1385758599174815845/image.png?ex=68573bc4&is=6855ea44&hm=56708139ddc70096db05165cf96a196c1e45a7fe0ffac56e7e8b1a984d4a8365&=&format=webp&quality=lossless&width=1855&height=304)

### Contraseña comprometida

- **Descripción:** SonarQube detecto una contraseña comprometida directamente en el código fuente. Esto representa una vulnerabilidad crítica que puede permitir accesos no autorizados al sistema. 
- **Etiquetas:** Security, Vulnerability, Blocker, Responsibility, CWE
- **Tipo de Issue:** Vulnerabilidad
- **Impacto en Mantenibilidad:** Alto
- **Esfuerzo Estimado para Resolver:** 1 hora
- **Prioridad:** Alta (Bloqueante)
- **Recomendación:** Revocar la contraseña comprometida de forma inmediata y reemplazarla por una gestionada de forma segura (por ejemplo, mediante `.env`, AWS Secrets Manager, Azure Key Vault o HashiCorp Vault). Además, eliminarla del historial del repositorio y aplicar controles automáticos (como validaciones en `pre-commit`) para evitar futuras exposiciones.


### Uso incorrecto de paréntesis en `include`

![Texto alternativo](https://media.discordapp.net/attachments/1370174713220825088/1385759730768543784/image.png?ex=68573cd1&is=6855eb51&hm=1c4553cd81fe243541abebae804a339e85f4cfe9c96b834f86222ce552bda0a0&=&format=webp&quality=lossless&width=1855&height=346)

- **Descripción:** SonarQube sugiere **eliminar los paréntesis** en la llamada a `include`. Aunque no genera un error de ejecución, el uso de paréntesis en esta construcción puede causar confusión, ya que `include` y `require` no son funciones, sino construcciones del lenguaje. Eliminar los paréntesis mejora la legibilidad y evita posibles malentendidos.
- **Etiquetas:** Maintainability, Intentionality, pitfall
- **Tipo de Issue:** Code Smell
- **Impacto en Mantenibilidad:** Crítico
- **Esfuerzo Estimado para Resolver:** 2 minutos
- **Prioridad:** Alta (Crítica)
- **Recomendación:** Eliminar los paréntesis del `include`, siguiendo la sintaxis estándar recomendada:  
  ```php
  include 'archivo.php';  // correcto  
  include('archivo.php'); // menos recomendable


### Reemplazar include con include_once

![Texto alternativo](https://media.discordapp.net/attachments/1370174713220825088/1385759837446737952/image.png?ex=68573ceb&is=6855eb6b&hm=285fb312862174c4401ce690cce3541ba2990de5aff9ebb6092aa156b04b2271&=&format=webp&quality=lossless&width=1855&height=294)

- **Descripción:** SonarQube recomienda reemplazar la sentencia include por include_once para asegurar que el archivo solo sea incluido una vez durante la ejecución del script. Esto previene errores como redefiniciones de funciones, clases o constantes si se incluye accidentalmente más de una vez.
- **Etiquetas:** Reliability, Consistency
- **Tipo de Issue:** Bug
- **Impacto en Mantenibilidad:** Medio
- **Esfuerzo Estimado para Resolver:** 5 minutos
- **Prioridad:** Menor
- **Recomendación:** Sustituir la instrucción include por include_once para mejorar la fiabilidad del código. Ejemplo:
  ```php
  // Recomendado
  include_once 'archivo.php';


## Re-inspección
La reinspección del código se realizó mediante SonarQube, identificando y corrigiendo tres issues clave: una contraseña comprometida en el código (vulnerabilidad crítica), el uso incorrecto de paréntesis en include (code smell) y la necesidad de reemplazar include por include_once (bug). Estas correcciones mejoraron la seguridad, mantenibilidad y fiabilidad del sistema, implementando buenas prácticas como el uso de variables de entorno y el control de duplicaciones.

Estas mejoras impactaron positivamente en varias Historias de Usuario. La HU010 se benefició directamente al proteger el envío de correos mediante PHPMailer; HU011 y HU012 aumentaron su estabilidad al evitar conflictos por múltiples inclusiones; y HU009 y HU014 ganaron en claridad y mantenibilidad del código. En conjunto, estas acciones fortalecen la base técnica del sistema sin afectar negativamente el desempeño funcional.
Se adjuntan las issues dentro de la carpeta ![inspection](https://github.com/WalterSanhueza/GRUPO10-2024-PROYINF/tree/main/inspections).