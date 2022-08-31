Una vez que no hayamos autenticado ante el SAT la siguiente solicitud que debemos mandar es la solicitud de solicitud.

## Solicitud
En esta pestana podremos ver los parámetros de solicitud y la respuesta del SAT.

* `Id` - El identificador de la solicitud en la base de datos.
* `Fecha Creación` - La fecha de creación de la solicitud en formato UTC y Local.
* `Fecha Inicio` - La fecha inicial del rango de fecha de los CFDI solicitados.
* `Fecha Fin` - La fecha final del rango de fecha de los CFDI solicitados.
* `RFC Emisor` - El RFC que emitió los CFDI solicitados.
* `RFC Receptor` - El RFC que recibe los CFDI solicitados.
* `RFC Solicitante` - El RFC que solicito los CFDI. Este RFC es el asociado al certificado.
* `Tipo Solicitud` - El tipo de solicitud que solicitamos al SAT. Puede ser CFDI o Metadata.
* `Cod Estatus` - El código del estatus de la solicitud que nos regreso el SAT.
* `Mensaje` - El mensaje del estatus de la solicitud que nos regresa el SAT.
* `Id Solicitud` - Si nuestra solicitud fue exitosa y aceptada el SAT nos regresara el Id de la solicitud que debemos asociar a la solicitud de verificación. 
* `Error` - Mensaje de error en caso de haberlo.
* `Solicitud` - El contenido del XML asociado a la solicitud SOAP. Si queremos ver su contenido le damos click en el botón de archivo.
* `Respuesta` - El contenido del XML de respuesta. Si queremos ver su contenido le damos click en el botón de archivo.

Si la solicitud fue exitosa y aceptada el siguiente paso es enviar una solicitud de verificación. Para ver el resultado de esta solicitud podemos hacerlo en el modulo de detalles de solicitud de verificación.

## Solicitudes

En caso de que haya un error en alguna de las solicitudes se deberá crear una nueva solicitud. En esta pestana podremos ver todas las solicitudes de solicitud realizadas y asociadas a nuestra solicitud como también ver sus XML SOAP de solicitud y respuesta.