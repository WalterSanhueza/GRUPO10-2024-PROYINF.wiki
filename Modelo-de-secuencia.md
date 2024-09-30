
# HU001: Revisar los boletines
![PEDIR](https://github.com/user-attachments/assets/c524f978-bdde-47e1-9273-8994b5d13cd0)
Descripcion HU001:

Este diagrama de secuencia representa el proceso por el que pasara la entidad "Bibliotecóloga" al querer revisar un boletín. Primero que todo esta entidad podrá ver y acceder a una vista donde se le redireccionara a la interfaz de Revisión, luego se mostrara en pantalla todos los borradores de Boletines y la supervisora podrá acceder a cada uno, luego de revisar todo el contenido creado podrá tomar una decisión, si aprobar el borrador y actualizar su estado o rechazarlo y luego que se mande a recorrecion

# HU002: Pedir boletines
![BIBLIO](https://github.com/user-attachments/assets/0dd5e226-fa4b-48eb-988e-8de2a399f0b2)

Descripcion HU002:

El diagrama de secuencia muestra el proceso de solicitud de un boletín por parte de un cliente. El flujo comienza con el cliente autenticándose a través de una interfaz, que valida las credenciales con el Gestor de Clientes. Tras la autenticación exitosa, el cliente accede a la interfaz, llena un formulario y lo envía. El Sistema registra la solicitud y la guarda en la Base de Datos de Solicitudes (BDD). Finalmente, el sistema confirma al cliente que la solicitud ha sido procesada correctamente.

# HU003: Crear usuarios
![image](https://github.com/user-attachments/assets/66a3b5a1-8f69-4ad3-9f5a-a4daf97132f2)

 Descripcion HUU03: 

Para la creación del usuario. Este deberá enviar un formulario a la interfaz, la cual lo llevará hacia la Base de Datos (BDD). Allí se verificarán la validez de los datos. Dependiendo del caso, el registro puede ser exitoso o rechazado. En cualquier caso, se mandará la respuesta a la interfaz, la cual mostrará un mensaje al usuario indicando si su registro fue exitoso o no.
 
Este diagrama de secuencia representa el proceso por el que debe pasar un Cliente (Ministerio, Universidad, etc...)  al solicitar un boletín. Primero se debe pasar por un proceso de autenticación en la página de la Fía para que la interfaz enviada sea una en la que se le dé la opción de formular una solicitud. Esta parte la pensamos de manera similar a como funciona el Aula, pues al acceder a un curso en el que por ejemplo somos ayudantes tenemos una opción oculta para los usuarios normales que es "modo de edición". De esta manera, cuando el cliente se identifique tenga esta nueva pestaña "Solicitar un Boletín".

Luego, la interfaz nos enviaría un formulario con todos los parámetros que necesite que llenemos para que se pueda registrar la solicitud, por ejemplo, título, palabras clave, descripción, etc... 
Se registrará la solicitud en el sistema y se comprobará automáticamente que la solicitud cumpla con que se rellenaron los parámetros para que no ocurra que se envíe una solicitud sin título por ejemplo.

Finalmente, la solicitud es ingresada a la BDD del sistema y se enviará la confirmación que debe llegar a la interfaz para notificar al Cliente que su solicitud fue ingresada.
