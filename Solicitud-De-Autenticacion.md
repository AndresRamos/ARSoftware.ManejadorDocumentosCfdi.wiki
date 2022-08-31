Cuando le damos **procesar** a nuestra solicitud de aplicación, la primera solicitud que la aplicación envía al SAT es la **solicitud de autenticacion**.

Antes de enviar una solicitud de CFDIs al SAT primero nos debemos de autenticar para que el SAT sepa quienes somos. Esta solicitud se forma tomando la información de la configuración general como el certificado, contraseña y RFC del certificado.

Si la solicitud de autenticacion es exitosa y aceptada, el SAT nos regresa un **token** que debemos asociar en las siguientes solicitudes.

## Solicitud
En esta pestana podemos ver los parámetros que mandamos al SAT para autenticarnos y el resultado que nos regresa.

* `Id` - Identificador de la solicitud de autenticacion en la base de datos.
* `Fecha Creación` - La fecha en la que se creo esta solicitud en formato UTC y Local.
* `Fecha Token Creación` - La fecha de creación del token. El rango de fecha permitido es de 5 minutos.
* `Fecha Token Expiracion` - La fecha de expiracion del token. Esta fecha es 5 minutos después de la fecha de creación del token.
* `Token` - El token que nos regresa el SAT cuando la solicitud de autenticacion es exitosa y aceptada. Si la solicitud es rechazada el token estará vació y nos mandara un código y mensaje de error.
* `Fault Code` - Código en caso de que la solicitud no sea exitosa o aceptada.
* `Fault String` - Mensaje en caso de que la solicitud no sea exitosa o aceptada.
* `Error` - Mensaje de error en caso de un error critico.
* `Solicitud` - El contenido del XML asociado a la solicitud SOAP. Si queremos ver su contenido impreso bonito le damos en el botón de archivo.
* `Respuesta` - El contenido del XML de respuesta, Si queremos ver su contenido impreso bonito led amos en el botón de archivo.

Si la solicitud fue exitosa y aceptada el siguiente paso es enviar una solicitud de solicitud. El resultado de esta solicitud lo podemos ver en el modulo de detalles de solicitud de solicitud.

## Solicitudes
En caso de que haya un error en alguna de las solicitudes es posible que el token ya no sea valido y haya expirado, por lo que se deberá crear una nueva solicitud de autenticacion para recibir un nuevo token.
En esta pestana podremos ver todas las solicitudes de autenticacion realizadas y asociadas a nuestra solicitud como también ver sus XML SOAP de solicitud y respuesta.

