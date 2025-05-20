## Resumen
Para el desarrollo del hito 3 se hizo uso de un framework en python Unittest. 
<br>
## H06: Registro de usuarios

| Casos de Prueba                   | Entrada (POST data)                                   | Salida esperada                             | Contexto de ejecución                                                |
|----------------------------------|-------------------------------------------------------|---------------------------------------------|----------------------------------------------------------------------|
| Registro exitoso                 | `username=usuario1&email=u1@mail.com&password=123456` | Código 201, mensaje: “Registro exitoso”     | Usuario nuevo, datos válidos, tabla `usuarios` vacía o sin ese email |
| Registro con email ya registrado| `username=usuario2&email=u1@mail.com&password=abcdef` | Código 400, mensaje: “Email ya registrado”  | Ya existe `u1@mail.com` en la base de datos                          |



<br>
Se adjunta capturas de las pruebas:<br>
![Test registro](https://media.discordapp.net/attachments/1279461942821650498/1373876175755022416/image.png?ex=682dfba5&is=682caa25&hm=dc70fc226016f458d4a9342d14aab93679b5fb2d1abf1d8050058ee53b545f55&=&format=webp&quality=lossless)<br>


## H03: Login de usuarios<br>

Para la siguiente HU se desarrollaron 3 casos, siendo: un usuario invalido (campos vacios en el correo o usuario, ingreso de datos erroneos u no registrado en la base de datos) y usuarios validos. Sobre los anterior se tiene lo siguiente:



| Casos de Prueba                   | Entrada (POST data)                         | Salida esperada                                  | Contexto de ejecución                                       |
|----------------------------------|---------------------------------------------|--------------------------------------------------|-------------------------------------------------------------|
| Login exitoso                    | `email=u1@mail.com&password=123456`         | Código 200, mensaje: “Bienvenido usuario1” o token | Usuario registrado, contraseña correcta                     |
| Login con contraseña incorrecta | `email=u1@mail.com&password=wrongpass`      | Código 401, mensaje: “Credenciales inválidas”     | Usuario existe, pero la contraseña no coincide              |

Se adjunta capturas de las pruebas:<br>
![Test login](https://media.discordapp.net/attachments/1279461942821650498/1373876117370310676/image.png?ex=682caa17&is=682b5897&hm=34ba0e45c28eee0b8ac569c890ebbe954224432b86a335f7706f18448aa53e1a&=&format=webp&quality=lossless&width=601&height=259)


<br>
## H10 : Posibilidad de enviar boletines a traves de correo electronico 
Para esta HU previamente se tuve que hacer una modificacion en la creacion de usuarios, agregando un item boleano que permita al usuario decidir si quiere notificaciones relacionadas a la nueva salida de boletines o no. Previo a lo anterior se estudiaron 2 casos, siendo los que le dieron check o no. 

| Casos de Prueba                     | Entrada (POST data)                                         | Salida esperada           | Contexto de ejecución                                                           |
|------------------------------------|--------------------------------------------------------------|----------------------------|----------------------------------------------------------------------------------|
| Boletín subido y check activado    | `correo: minis.terio@minAgri.com, envios: 1`                | Emails enviados…           | Usuario existente con el check de recibir boletines activado                    |
| Boletín subido y check desactivado | `correo: minis.terio@minAgri.com, envios: 0`                | (No hace nada?)            | Usuario existente con el check de recibir boletines desactivado                 |



Se adjunta capturas de las pruebas:<br>
![Test envio correos](https://media.discordapp.net/attachments/1279461942821650498/1373876060436824136/image.png?ex=682caa0a&is=682b588a&hm=d3e77768d5f642e79a9b873f50e7a1d9ebbe4a3df3d008d037dda6df37be5253&=&format=webp&quality=lossless&width=557&height=234)