Si la solicitud de solicitud fue exitosa y aceptada el siguiente paso es enviar la solicitud de verificacion.

La solicitud de verificación asocia el id de solicitud que nos regreso el SAT en la solicitud de solicitud y verifica el estatus. Este puede ser 1=aceptada, 2=en proceso, 3=terminada, 4=error, 5=rechazada, o 6=vencida.

Dependiendo de la saturacion del servicio web, el rango de fecha de los CFDI solicitados, o la cantidad de CFDIs encontrados, la solicitud puede no estar “terminada” para descargarse dentro de los cinco minutos cuando el token de autenticacion es valido. 

Si el token expira podemos volver a mandar una solicitud de verificación siempre y cuando el estado de la solicitud sea “Aceptada” o “EnProceso”. Es recomendable esperar algunos minutos o algunas horas antes de volver a verificar la solicitud. El tiempo de espera va a depender del servicio web del SAT pero mientras los códigos de respuesta sean 1 y 2 la solicitud es valida.

## Solicitud

* `Id` - Identificador de la solicitud en la base de datos.
* `Fecha Creacion` - La fecha de creación de la solicitud en formato UTC y Local.

* `Mensaje` - Mensaje del estatus de la solicitud regresado por el SAT

* `Código Estado Solicitud` - El código del estado de la solicitud regresado por el SAT

* `Estado Solicitud` - El código de estado de la solicitud regresado por el SAT

* `Numero de CFDIs` - En caso de que la solicitud ya este lista, el SAT nos regresa el numero de CFDI encontrados.

* `Paquete Ids` - En caso de que la solicitud este lista, el SAT nos regresar un listado de ids de paquetes a descargar.
 Normalmente siempre nos va a regresar solamente un id.

* `Error` - Mensaje de error en caso de que algo haya salido mal.
* `Solicitud` - El contenido del XML asociado a la solicitud SOAP. Si queremos ver su contenido le damos click en el botón de archivo.

* `Respuesta` - El contenido del XML de respuesta. Si queremos ver su contenido le damos click en el botón de archivo.

Si la solicitud fue exitosa y aceptada,  y si el SAT nos regreso un id de paquete, el siguiente paso es enviar una solicitud de descarga. El resultado de esta solicitud lo podemos ver en el modulo de detalles de solicitud de descarga.

## Solicitudes
En caso de que haya un error en alguna de las solicitudes se deberá crear una nueva solicitud. En esta pestana podremos ver todas las solicitudes de solicitud realizadas y asociadas a nuestra solicitud como también ver sus XML SOAP de solicitud y respuesta.