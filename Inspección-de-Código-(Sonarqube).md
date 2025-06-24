La inspección se llevo a cabo a traves de Sonarqube, donde se resolvieron 3 quality issues:
* *Security:*
    - Descripción:
    - Prioridad:
    - Recomendación:
## 🛡️ Issue de Seguridad Detectado por SonarQube

**🔒 Descripción:**  
Revoke and change this password, as it is compromised.  
> Se ha detectado una contraseña comprometida o expuesta directamente en el código fuente. Esta situación representa una vulnerabilidad crítica que podría permitir accesos no autorizados al sistema.

---

### 🏷️ Etiquetas
- `Security`
- `Vulnerability`
- `Blocker`
- `Responsibility`
- `cwe` (posiblemente relacionado a [CWE-798: Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html))

---

### 🛠️ Tipo de Issue
- **Vulnerabilidad** (`Vulnerability`)
- Categoría: **Seguridad**

---

### 🧩 Impacto en la Mantenibilidad
- **Alto**  
Este tipo de malas prácticas compromete la seguridad del sistema y dificulta su mantenimiento. Las credenciales deberían manejarse de forma segura y externa al código fuente.

---

### ⏱️ Esfuerzo Estimado para Resolver
- `1h effort` (una hora estimada)

---

### ⚠️ Prioridad
- 🛑 **Blocker**  
(Es decir, **debe resolverse antes de liberar o continuar el desarrollo del sistema**)

---

### ✅ Recomendación
1. **Revocar inmediatamente** la contraseña expuesta.
2. **Eliminarla del código fuente** y del historial de versiones (`git`).
3. **Reemplazar** el acceso por un mecanismo seguro usando un gestor de secretos, como:
   - `.env` + `.gitignore`
   - AWS Secrets Manager
   - Azure Key Vault
   - HashiCorp Vault
4. **Revisar y auditar** el repositorio para asegurarse de que no hay otras credenciales expuestas.
5. **Agregar validaciones automáticas** para prevenir futuros commits con datos sensibles (ej: pre-commit hooks, GitGuardian, etc).

---

> ℹ️ Se recomienda establecer una política interna de manejo de credenciales y capacitación en seguridad para el equipo.


![Texto alternativo](https://media.discordapp.net/attachments/1370174713220825088/1385758599174815845/image.png?ex=68573bc4&is=6855ea44&hm=56708139ddc70096db05165cf96a196c1e45a7fe0ffac56e7e8b1a984d4a8365&=&format=webp&quality=lossless&width=1855&height=304)
* *Maintainability:*
    - Descripción:
    - Prioridad:
    - Recomendación:
![Texto alternativo](https://media.discordapp.net/attachments/1370174713220825088/1385759730768543784/image.png?ex=68573cd1&is=6855eb51&hm=1c4553cd81fe243541abebae804a339e85f4cfe9c96b834f86222ce552bda0a0&=&format=webp&quality=lossless&width=1855&height=346)
* *Reliability:*
    - Descripción:
    - Prioridad:
    - Recomendación:
![Texto alternativo](https://media.discordapp.net/attachments/1370174713220825088/1385759837446737952/image.png?ex=68573ceb&is=6855eb6b&hm=285fb312862174c4401ce690cce3541ba2990de5aff9ebb6092aa156b04b2271&=&format=webp&quality=lossless&width=1855&height=294)
