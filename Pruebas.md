## Resumen
Para el desarrollo del Hito 3 se hizo uso del framework de Python `unittest`. Se trataron las H06 (registro de usuario), HU03(login de usuarios) Y HU10(envio de boletines por correo electronico).   
<br>

## HU06: Registro de usuarios
A la hora de registrarse los errores más frecuentes van desde el no ingreso en alguno o varios de los campos pedidos o cuando los datos ingresados coinciden a los de la base de datos. Asi nos encontramos con los siguientes casos:


| Casos de Prueba                   | Entrada (POST data)                                                                                              | Salida esperada               | Contexto de ejecución                                                                 |
|----------------------------------|------------------------------------------------------------------------------------------------------------------|-------------------------------|----------------------------------------------------------------------------------------|
| Campos vacíos                    | `{'correo': 'javier@javier_javier', 'nombres': 'Walter', 'rut': '', 'contraseña': '', 'envios': ''}`            | "Debe llenar todos los campos" | El usuario no ingresa todos los campos del formulario, por lo que no se concluye el registro. |
| Usuarios ya registrados          | `{'correo': 'walter.sanhueza@fia.cl', 'nombres': 'Walter Sanhueza', 'rut': '202023564-3', 'contraseña': 'contraseña3', 'envios': 1}` | "Error: el usuario ya existe" | Se ingresan datos que coinciden con otro usuario dentro de la base de datos, por lo que el registro no se concluye. |
| Registro exitoso                 | `{'correo': 'nuevo0@correo.com', 'nombres': 'Usuario0', 'rut': '11111-0', 'contraseña': 'clave0', 'envios': 1}` | "Usuario creado exitosamente." | Se ingresan datos válidos para el registro en cuestión, creando un nuevo usuario. |
<br>
Se adjuntan capturas de las pruebas:<br>
![Test registro](https://media.discordapp.net/attachments/1279461942821650498/1374460406848032899/image.png?ex=682e2181&is=682cd001&hm=7335e69405e2e148629067ec47b602de03b4f5900ac3df0e97a98ed610917715&=&format=webp&quality=lossless)  
<br>

## HU03: Login de usuarios  
Para la eleccion de casos se trato los errores más comunes como puede ser el no ingreso de todos los datos, o la no existencia del usuario en la base de datos. Con lo anterior tenemos los siguientes casos:

A continuación, se presentan los casos evaluados:

## H03: Login de usuarios

| Casos de Prueba                   | Entrada (POST data)                                                                 | Salida esperada                    | Contexto de ejecución                                                                 |
|----------------------------------|-------------------------------------------------------------------------------------|------------------------------------|----------------------------------------------------------------------------------------|
| Campos vacíos                    | `{'correo': 'ana.gomez@example.com', 'contraseña': ''}`                            | "Debe llenar todos los campos"     | El usuario no completa todos los campos requeridos del formulario de login.            |
| Credenciales inválidas           | `{'correo': 'inexistente@correo.com', 'contraseña': 'incorrecta'}`                 | "Cuenta inexistente"               | Se ingresan datos erróneos que no coinciden con ningún usuario registrado.             |
| Login exitoso                    | `{'correo': 'walter.sanhueza@fia.cl', 'contraseña': 'contraseña3'}`               | "Sesión iniciada correctamente"    | Usuario registrado correctamente, se permiten las credenciales y se inicia sesión.     |


Se adjuntan capturas de las pruebas:<br>
![Test login](https://media.discordapp.net/attachments/1279461942821650498/1373876117370310676/image.png?ex=682caa17&is=682b5897&hm=34ba0e45c28eee0b8ac569c890ebbe954224432b86a335f7706f18448aa53e1a&=&format=webp&quality=lossless&width=601&height=259)  
<br>

## HU10: Posibilidad de enviar boletines a través de correo electrónico  
Para esta HU fue necesario modificar la creación de usuarios, agregando un campo booleano que permite al usuario decidir si desea recibir notificaciones relacionadas con nuevos boletines. Se evaluaron dos casos: uno en que el usuario activa el check y otro en que no lo hace.

| Casos de Prueba                     | Entrada (POST data)                              | Salida esperada        | Contexto de ejecución                                                     |
|------------------------------------|--------------------------------------------------|-------------------------|----------------------------------------------------------------------------|
| Boletín subido y check activado    | `correo: minis.terio@minAgri.com, envios: 1`     | Emails enviado        | Usuario existente con el check de recibir boletines activado              |
| Boletín subido y check desactivado | `correo: minis.terio@minAgri.com, envios: 0`     | No se envían correos  | Usuario existente con el check de recibir boletines desactivado           |

Se adjuntan capturas de las pruebas:<br>
![Test envío correos](https://media.discordapp.net/attachments/1279461942821650498/1373876060436824136/image.png?ex=682caa0a&is=682b588a&hm=d3e77768d5f642e79a9b873f50e7a1d9ebbe4a3df3d008d037dda6df37be5253&=&format=webp&quality=lossless&width=557&height=234)
