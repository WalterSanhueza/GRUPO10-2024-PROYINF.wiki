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

## Ejecución de las prueba de Inicio de sesión Masivo:
* Solicitudes exitosas: ~5200
* Solicitudes fallidas: ~2800
* Tasa de éxito: ~65%
* Observaciones: 
Se identificó un cuello de botella a nivel de servidor o base de datos que limitó la cantidad de inicios de sesión procesados simultáneamente.

### Response time
![imagen](https://cdn.discordapp.com/attachments/1370174713220825088/1386912054878932992/image.png?ex=685b6e01&is=685a1c81&hm=2272d35138d2d485cd94c12be6ea6b54dba468793db9af3222fb2d47190783d9&)
### Explicación