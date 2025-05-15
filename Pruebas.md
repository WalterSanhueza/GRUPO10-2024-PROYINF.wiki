## Resumen
Para el desarrollo del hito 3 se hizo uso de un framework en python Unittest. 
<br>
## H06: Registro de usuarios

| Casos de Prueba                   | Entrada (POST data)                                   | Salida esperada                             | Contexto de ejecución                                                |
|----------------------------------|-------------------------------------------------------|---------------------------------------------|----------------------------------------------------------------------|
| Registro exitoso                 | `username=usuario1&email=u1@mail.com&password=123456` | Código 201, mensaje: “Registro exitoso”     | Usuario nuevo, datos válidos, tabla `usuarios` vacía o sin ese email |
| Registro con email ya registrado| `username=usuario2&email=u1@mail.com&password=abcdef` | Código 400, mensaje: “Email ya registrado”  | Ya existe `u1@mail.com` en la base de datos                          |

<br>


## H03: Login de usuarios<br>




| Casos de Prueba                   | Entrada (POST data)                         | Salida esperada                                  | Contexto de ejecución                                       |
|----------------------------------|---------------------------------------------|--------------------------------------------------|-------------------------------------------------------------|
| Login exitoso                    | `email=u1@mail.com&password=123456`         | Código 200, mensaje: “Bienvenido usuario1” o token | Usuario registrado, contraseña correcta                     |
| Login con contraseña incorrecta | `email=u1@mail.com&password=wrongpass`      | Código 401, mensaje: “Credenciales inválidas”     | Usuario existe, pero la contraseña no coincide              |

