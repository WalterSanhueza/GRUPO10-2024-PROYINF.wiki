En el plan de pruebas se diseñaron 3 pruebas de carga: 
## 1. Prueba de Inicio de sesión Masivo (login.php)
* **Objetivo:** Evaluar la capacidad del sistema para autenticar múltiples usuarios al mismo tiempo sin caídas ni rechazos injustificados.
* **Cantidad de hilos (usuarios simultáneos):** 4000 
* **Datos de entrada:** 4000 pares únicos de correo y contraseña previamente registrados.
* **Método:** POST con los parámetros correo y contraseña.

## 2. Prueba de Aceptación de Borradores (mc.php):
* **Objetivo:** Probar cómo responde el servidor al intentar procesar en paralelo la aprobación de múltiples borradores de boletines.
* **Cantidad de hilos (usuarios simultáneos):** 73 bibliotecólogas. 
* **Datos de entrada:** 73 ID's únicos de borradores pendientes, previamente generados en la base de datos.
* **Método:** POST con el parámetro id.
## 3. Prueba de Registro Masivo de Usuarios (cc.php):
* **Objetivo:** Testear la capacidad del sistema para crear múltiples cuentas de usuario simultáneamente desde el formulario de registro.
* **Cantidad de hilos (usuarios simultáneos):** 130. 
* **Datos de entrada:** 130 objetos JSON únicos con los campos: correo, nombres, rut, contraseña y envios.
* **Método:** POST al formulario de cc.php.

## Evaluación de Prueba de Carga: Inicio de Sesión Masivo (`login.php`)

### Resultado esperado

Se esperaba que el sistema pudiera:
- Procesar correctamente todas las solicitudes de autenticación.
- Mantener una alta tasa de éxito (idealmente cercana al 100%).
- Presentar tiempos de respuesta razonables y estables bajo carga.

---

### Resultado obtenido

- Solicitudes exitosas: ~5200  
- Solicitudes fallidas: ~2800  
- Tasa de éxito: ~65%  
- Gráfico de tiempos de respuesta: valores decrecientes desde 24 ms hasta 9 ms.

---

### Análisis

El sistema no alcanzó completamente el resultado esperado:

- A pesar de los tiempos de respuesta bajos, una tasa de éxito del 65% indica un número considerable de fallos (~35%).
- Esto sugiere que el sistema no pudo gestionar eficientemente la carga de 4000 usuarios simultáneos.
- Se identificó un cuello de botella a nivel de servidor o base de datos, posiblemente debido a:
  - Saturación del pool de conexiones a base de datos.
  - Limitación de recursos (CPU, RAM, I/O).
  - Bloqueos en la lógica de autenticación concurrente.

---

### Response time
[inspection](https://github.com/WalterSanhueza/GRUPO10-2024-PROYINF/tree/main/loadtests)
<br>
![imagen](https://cdn.discordapp.com/attachments/1370174713220825088/1386915131560296579/image.png?ex=685b70df&is=685a1f5f&hm=bbabfe137572eea2d3ca0b48648588f1a26621250b0cfe273b49bf8b111938a2&)