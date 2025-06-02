## Evaluación del código desarrollado:

Durante los Hitos 2 y 3, se desarrollaron y probaron diversas historias de usuario fundamentales para el funcionamiento del sistema. Entre ellas, se incluyeron la autenticación de usuarios mediante login y register, así como la funcionalidad de envío de boletines y notificaciones por correo electrónico.

Las pruebas funcionales realizadas permitieron verificar el correcto funcionamiento de los flujos de login y registro de usuarios, así como del proceso de envío de boletines por correo electrónico. Los resultados obtenidos fueron en general positivos: el sistema permitió iniciar sesión, registrar nuevos usuarios y enviar correos sin errores visibles ni interrupciones. Además, se validó que los correos electrónicos enviados contenían la información correspondiente y que eran entregados exitosamente a los destinatarios.

En el caso del formulario de registro, se detectaron algunas limitaciones en la validación de campos, específicamente en cuanto a los caracteres aceptados en el ingreso de contraseñas o nombres de usuario. Aunque no se trató de un fallo funcional crítico, sí representaba una posible fricción para la experiencia del usuario, por lo que se decidió ajustar esa parte del código.

---

## Modificaciones realizadas:

Como resultado de las pruebas y revisiones realizadas, se identificó la necesidad de refinar ligeramente el comportamiento del formulario de registro y los tipos de datos ocupados para la base de datos teniendo en cuenta que existe una correlación directa con las restricciones del sistema, mas concretamente las modificaciones se enfocaron principalmente en ampliar o reducir la cantidad y la gama de caracteres válidos permitidos en los campos de ingreso de datos a traves de expresiones regulares. Esto implicó revisar los tipos de dato que se ocuparon en la base de datos del proyecto y el como se utilizaba esta informacion para la validación del lado del servidor(backend) y para el lado del cliente(frontend) revisar y modificar las condiciones para ingresar los distintos campos que se pedian al momento de registrar un usuario, todo esto para que en cada momento se asegure la coherencia en ambas capas del sistema.

Dado que el resto de las funcionalidades evaluadas (login y envío de correos) se comportaron correctamente en todos los escenarios contemplados, no fue necesario realizar cambios adicionales en esos módulos. Las pruebas también confirmaron que los correos se envían con el formato adecuado y que el sistema mantiene un flujo estable, incluso bajo múltiples intentos consecutivos de envío.

---

##  Rationale de las decisiones:

La decisión de realizar ajustes puntuales en el módulo de registro se basó en la necesidad de mejorar la experiencia del usuario desde el primer punto de contacto con el sistema. Si bien las pruebas confirmaron que la lógica general del registro funcionaba correctamente, la validación excesivamente restrictiva de caracteres podía provocar frustración en usuarios al intentar usar contraseñas complejas, lo que contradecía principios de seguridad y usabilidad. Esta observación surgió directamente a partir de los resultados del testing funcional y de la revisión manual del sistema en distintos navegadores.

Por otro lado, la estabilidad observada en el envío de correos electrónicos validó la decisión de integrar esa funcionalidad en el backend como un servicio desacoplado, lo que permite mantener el sistema escalable y preparado para incorporar nuevos tipos de notificaciones a futuro. Asimismo, el correcto funcionamiento del login confirmó que la arquitectura actual maneja de forma adecuada la autenticación y gestión de sesiones, utilizando buenas prácticas de seguridad.

En conjunto, estas iteraciones no solo permitieron pulir detalles técnicos del sistema, sino también confirmar que el diseño arquitectónico actual responde correctamente a los concerns de seguridad, confiabilidad y usabilidad que se han priorizado durante el desarrollo.

---
