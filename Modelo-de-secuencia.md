
# Pedir boletín
![image](https://github.com/user-attachments/assets/13d7947b-0a58-413a-af73-904f15fd63bd)
# Revisar boletines
![image](https://github.com/user-attachments/assets/db288265-e807-449c-b5c0-2eb09405a6d0)
# Leer boletín?¿?¿? 

Este diagrama de secuencia representa el proceso por el que debe pasar un Cliente (Ministerio, Universidad, etc...)  al solicitar un boletín. Primero se debe pasar por un proceso de autenticación en la página de la Fía para que la interfaz enviada sea una en la que se le dé la opción de formular una solicitud. Esta parte la pensamos de manera similar a como funciona el Aula, pues al acceder a un curso en el que por ejemplo somos ayudantes tenemos una opción oculta para los usuarios normales que es "modo de edición". De esta manera, cuando el cliente se identifique tenga esta nueva pestaña "Solicitar un Boletín".

Luego, la interfaz nos enviaría un formulario con todos los parámetros que necesite que llenemos para que se pueda registrar la solicitud, por ejemplo, título, palabras clave, descripción, etc... 
Se registrará la solicitud en el sistema y se comprobará automáticamente que la solicitud cumpla con que se rellenaron los parámetros para que no ocurra que se envíe una solicitud sin título por ejemplo.

Finalmente, la solicitud es ingresada a la BDD del sistema y se enviará la confirmación que debe llegar a la interfaz para notificar al Cliente que su solicitud fue ingresada.
