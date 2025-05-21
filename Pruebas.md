## Resumen
Para el desarrollo del Hito 3 se utilizó el framework de pruebas `unittest` en Python. Se abordaron las historias de usuario HU06 (registro de usuario), HU03 (login de usuarios) y HU10 (envío de boletines por correo electrónico).  
<br>

## HU06: Registro de usuarios
Durante el proceso de registro, los errores más frecuentes corresponden al ingreso incompleto de los campos requeridos o a la duplicidad de datos ya existentes en la base de datos. A continuación, se presentan los casos evaluados:

| Casos de Prueba           | Entrada (POST data)                                                                                              | Salida esperada               | Contexto de ejecución                                                                 |
|--------------------------|------------------------------------------------------------------------------------------------------------------|-------------------------------|----------------------------------------------------------------------------------------|
| Campos vacíos            | `{'correo': 'javier@javier_javier', 'nombres': 'Walter', 'rut': '', 'contraseña': '', 'envios': ''}`            | "Debe llenar todos los campos" | El usuario no completa todos los campos del formulario, por lo que no se concluye el registro. |
| Usuario ya registrado    | `{'correo': 'walter.sanhueza@fia.cl', 'nombres': 'Walter Sanhueza', 'rut': '202023564-3', 'contraseña': 'contraseña3', 'envios': 1}` | "Error: el usuario ya existe" | Se ingresan datos que coinciden con un usuario existente en la base de datos, impidiendo el registro. |
| Registro exitoso         | `{'correo': 'nuevo0@correo.com', 'nombres': 'Usuario0', 'rut': '11111-0', 'contraseña': 'clave0', 'envios': 1}` | "Usuario creado exitosamente." | Se ingresan datos válidos, permitiendo la creación de un nuevo usuario. |

<br>
Se adjuntan capturas de las pruebas:  

![Test registro](https://cdn.discordapp.com/attachments/1279461942821650498/1374460406848032899/image.png?ex=682e2181&is=682cd001&hm=7335e69405e2e148629067ec47b602de03b4f5900ac3df0e97a98ed610917715&)  
<br>

## HU03: Login de usuarios
En esta historia de usuario se consideraron los errores más comunes: el ingreso incompleto de datos y el intento de inicio de sesión con credenciales incorrectas o con una cuenta inexistente. Los casos evaluados son los siguientes:

| Casos de Prueba         | Entrada (POST data)                                                                 | Salida esperada                 | Contexto de ejecución                                                                 |
|------------------------|-------------------------------------------------------------------------------------|----------------------------------|----------------------------------------------------------------------------------------|
| Campos vacíos          | `{'correo': 'ana.gomez@example.com', 'contraseña': ''}`                            | "Debe llenar todos los campos"   | El usuario no completa todos los campos requeridos del formulario de login.            |
| Cuenta inexistente     | `{'correo': 'inexistente@correo.com', 'contraseña': 'incorrecta'}`                 | "Cuenta inexistente"             | Se ingresan datos erróneos que no coinciden con ningún usuario registrado.             |
| Login exitoso          | `{'correo': 'walter.sanhueza@fia.cl', 'contraseña': 'contraseña3'}`               | "Sesión iniciada correctamente"  | Usuario registrado correctamente; se permite el acceso con las credenciales ingresadas. |

<br>
Se adjuntan capturas de las pruebas:  

![Test login](https://media.discordapp.net/attachments/1279461942821650498/1373876117370310676/image.png?ex=682caa17&is=682b5897&hm=34ba0e45c28eee0b8ac569c890ebbe954224432b86a335f7706f18448aa53e1a&=&format=webp&quality=lossless&width=601&height=259)  
<br>

## HU10: Posibilidad de enviar boletines por correo electrónico
Para implementar esta funcionalidad, fue necesario modificar el modelo de usuario, agregando un campo booleano que permite indicar si desea recibir notificaciones sobre nuevos boletines. Se consideraron dos escenarios:

| Casos de Prueba                     | Entrada (POST data)                              | Salida esperada             | Contexto de ejecución                                                     |
|------------------------------------|--------------------------------------------------|------------------------------|----------------------------------------------------------------------------|
| Boletín subido y check activado    | `correo: minis.terio@minAgri.com, envios: 1`     | "Emails enviados"            | Usuario existente con el check de recibir boletines activado.             |
| Boletín subido y check desactivado | `correo: minis.terio@minAgri.com, envios: 0`     | "No se envían correos"       | Usuario existente con el check de recibir boletines desactivado.          |

<br>
Se adjuntan capturas de las pruebas:  

![Test envío correos](https://media.discordapp.net/attachments/1279461942821650498/1373876060436824136/image.png?ex=682caa0a&is=682b588a&hm=d3e77768d5f642e79a9b873f50e7a1d9ebbe4a3df3d008d037dda6df37be5253&=&format=webp&quality=lossless&width=557&height=234)
