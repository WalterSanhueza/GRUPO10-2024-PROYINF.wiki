## Resumen
Para el desarrollo del Hito 3 se hizo uso del framework de Python `unittest`. Se trataron las H06 (registro de usuario), HU03(login de usuarios) Y HU10(envio de boletines por correo electronico).   
<br>

## HU06: Registro de usuarios

| Casos de Prueba                   | Entrada (POST data)                                                                                              | Salida esperada                        | Contexto de ejecución                                                                 |
|----------------------------------|------------------------------------------------------------------------------------------------------------------|----------------------------------------|----------------------------------------------------------------------------------------|
| Campos vacíos                    | `{'correo': 'javier@javier_javier', 'nombres': 'Walter', 'rut': '', 'contraseña': '', 'envios': ''}`            | REVISARRRR                             | Al registrarse, el usuario no ingresa todos los campos del formulario, por lo que no se concluye el registro. |
| Usuarios ya registrados          | `{'correo': 'walter.sanhueza@fia.cl', 'nombres': 'Walter Sanhueza', 'rut': '202023564-3', 'contraseña': 'contraseña3', 'envios': 1}` | REVISARRRR                             | Se ingresan datos que coinciden con otro usuario dentro de la base de datos, por lo que el registro no se concluye. |
| Registro exitoso                 | `{'correo': 'nuevo0@correo.com', 'nombres': 'Usuario0', 'rut': '11111-0', 'contraseña': 'clave0', 'envios': 1}` | REVISAR                                | Se ingresan datos válidos para el registro en cuestión, creando un nuevo usuario. |

<br>
Se adjuntan capturas de las pruebas:<br>
![Test registro](https://media.discordapp.net/attachments/1279461942821650498/1373876175755022416/image.png?ex=682dfba5&is=682caa25&hm=dc70fc226016f458d4a9342d14aab93679b5fb2d1abf1d8050058ee53b545f55&=&format=webp&quality=lossless)  
<br>

## HU03: Login de usuarios  
Para esta HU se desarrollaron tres casos:  
1. Usuario inválido (campos vacíos o ingreso de datos erróneos o no registrados).  
2. Usuario válido.  

A continuación, se presentan los casos evaluados:

## H03: Login de usuarios

| Casos de Prueba                   | Entrada (POST data)                                                                 | Salida esperada        | Contexto de ejecución                                                                 |
|----------------------------------|-------------------------------------------------------------------------------------|-------------------------|----------------------------------------------------------------------------------------|
| Campos vacíos                    | `{'correo': 'ana.gomez@example.com', 'contraseña': ''}`                            | REVISARRRR              | El usuario no completa todos los campos requeridos del formulario de login.            |
| Credenciales inválidas           | `{'correo': 'inexistente@correo.com', 'contraseña': 'incorrecta'}`                 | REVISARRRR              | Se ingresan datos erróneos que no coinciden con ningún usuario registrado.            |
| Login exitoso                    | `{'correo': 'walter.sanhueza@fia.cl', 'contraseña': 'contraseña3'}`               | REVISAR                 | Usuario registrado correctamente, se permiten las credenciales y se inicia sesión.     |


Se adjuntan capturas de las pruebas:<br>
![Test login](https://media.discordapp.net/attachments/1279461942821650498/1373876117370310676/image.png?ex=682caa17&is=682b5897&hm=34ba0e45c28eee0b8ac569c890ebbe954224432b86a335f7706f18448aa53e1a&=&format=webp&quality=lossless&width=601&height=259)  
<br>

## HU10: Posibilidad de enviar boletines a través de correo electrónico  
Para esta HU fue necesario modificar la creación de usuarios, agregando un campo booleano que permite al usuario decidir si desea recibir notificaciones relacionadas con nuevos boletines. Se evaluaron dos casos: uno en que el usuario activa el check y otro en que no lo hace.

| Casos de Prueba                     | Entrada (POST data)                              | Salida esperada        | Contexto de ejecución                                                     |
|------------------------------------|--------------------------------------------------|-------------------------|----------------------------------------------------------------------------|
| Boletín subido y check activado    | `correo: minis.terio@minAgri.com, envios: 1`     | Emails enviados…        | Usuario existente con el check de recibir boletines activado              |
| Boletín subido y check desactivado | `correo: minis.terio@minAgri.com, envios: 0`     | (No se envían correos)  | Usuario existente con el check de recibir boletines desactivado           |

Se adjuntan capturas de las pruebas:<br>
![Test envío correos](https://media.discordapp.net/attachments/1279461942821650498/1373876060436824136/image.png?ex=682caa0a&is=682b588a&hm=d3e77768d5f642e79a9b873f50e7a1d9ebbe4a3df3d008d037dda6df37be5253&=&format=webp&quality=lossless&width=557&height=234)
