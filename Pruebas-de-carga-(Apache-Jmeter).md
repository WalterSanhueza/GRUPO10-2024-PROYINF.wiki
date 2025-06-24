En el plan de pruebas se diseñaron 3 pruebas de carga: 
1. Prueba de Inicio de Sesión Masivo (login.php)
Objetivo:
Evaluar la capacidad del sistema para autenticar múltiples usuarios al mismo tiempo sin caídas ni rechazos injustificados.

Configuración:

Cantidad de hilos (usuarios simultáneos): 130

Datos de entrada: 130 pares únicos de correo y contraseña previamente registrados.

Método: POST con los parámetros correo y contraseña.

Resultado:

Solicitudes exitosas: 73

Solicitudes fallidas: 57

Tasa de éxito: ~56%

Observaciones:

Se identificó un cuello de botella a nivel de servidor o base de datos que limitó la cantidad de inicios de sesión procesados simultáneamente.

Posible saturación del sistema o bloqueo por sesiones en paralelo.

2. Prueba de Aceptación de Solicitudes (aceptarID.php)
Objetivo:
Probar cómo responde el servidor al intentar procesar en paralelo la aprobación de múltiples borradores de boletines.

Configuración:

Cantidad de hilos (usuarios): 73 bibliotecólogas.

Datos de entrada: 73 IDs únicos de borradores pendientes, previamente generados en la base de datos.

Método: POST con el parámetro id.

Resultado:

Solicitudes exitosas: 42

Solicitudes fallidas o sin efecto: 31

Tasa de éxito: ~57.5%

Observaciones:

Varias solicitudes fueron rechazadas o no surtieron efecto, posiblemente por condiciones de carrera (race conditions), o porque múltiples hilos intentaron aceptar el mismo borrador.

Sugiere necesidad de manejo transaccional o control de concurrencia a nivel de aplicación.

3. Prueba de Registro Masivo de Usuarios (cc.php)
Objetivo:
Testear la capacidad del sistema para crear múltiples cuentas de usuario simultáneamente desde el formulario de registro.

Configuración:

Cantidad de hilos: 130

Datos de entrada: 130 objetos JSON únicos con los campos: correo, nombres, rut, contraseña, y envios.

Método: POST al formulario de cc.php.

Resultado:

Usuarios creados exitosamente: 0

Tasa de éxito: 0%

Observaciones:

El test mostró un fallo sistemático en el registro masivo. Las entradas no se insertaron en la base de datos.

Posibles causas identificadas: errores en el nombre de los parámetros enviados desde JMeter, validaciones fallidas en PHP, o problemas de concurrencia.

Requiere depuración y prueba unitaria funcional antes de reintentar la prueba de carga.
## Ejecución
### Response time
### Explicación