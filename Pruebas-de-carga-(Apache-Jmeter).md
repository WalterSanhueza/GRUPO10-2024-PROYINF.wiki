En el plan de pruebas se diseñaron 3 pruebas de carga: 
## 1. Prueba de Inicio de sesión Masivo (login.php)
* **Objetivo:** Evaluar la capacidad del sistema para autenticar múltiples usuarios al mismo tiempo sin caídas ni rechazos injustificados.
<br> Configuración: 
* **Cantidad de hilos (usuarios simultáneos):** 130 
* **Datos de entrada:** 130 pares únicos de correo y contraseña previamente registrados.
* **Método:** POST con los parámetros correo y contraseña.

## 2. Prueba de Aceptación de Borradores (mc.php):
* **Objetivo:** Probar cómo responde el servidor al intentar procesar en paralelo la aprobación de múltiples borradores de boletines.
Configuración: 
* **Cantidad de hilos (usuarios simultáneos):** 73 bibliotecólogas. 
* **Datos de entrada:** 73 ID's únicos de borradores pendientes, previamente generados en la base de datos.
* **Método:** POST con el parámetro id.
## 3. Prueba de Registro Masivo de Usuarios (cc.php):
* **Objetivo:** Testear la capacidad del sistema para crear múltiples cuentas de usuario simultáneamente desde el formulario de registro.
Configuración:
* **Cantidad de hilos (usuarios simultáneos):** 130. 
* **Datos de entrada:** 130 objetos JSON únicos con los campos: correo, nombres, rut, contraseña y envios.
* **Método:** POST al formulario de cc.php.

## Resultados tras la Ejecución de las pruebas de inicio de sesión masivo y aceptación de Borradores
### Inicio de sesión: 
* Solicitudes exitosas: 73
* Solicitudes fallidas: 57
* Tasa de éxito: ~56%
Observaciones: 
Se identificó un cuello de botella a nivel de servidor o base de datos que limitó la cantidad de inicios de sesión procesados simultáneamente.
### Aceptación de borradores: 
* Solicitudes exitosas: 42
* Solicitudes fallidas: 31
* Tasa de éxito: ~57.5%
Observaciones: 
Varias solicitudes fueron rechazadas o no surtieron efecto, posiblemente por condiciones de carrera, o porque múltiples hilos intentaron aceptar el mismo borrador.
### Response time
### Explicación