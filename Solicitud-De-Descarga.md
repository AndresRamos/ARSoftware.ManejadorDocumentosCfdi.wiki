Si el SAT nos regresa un id de paquete en la solicitud de verificación significa que la solicitud ya esta lista para descargarse.

Debemos enviar una solicitud de descarga asociando el id de paquete. Si la solicitud es exitosa la aplicación descargara el paquete y lo convertirá a un archivo .zip y lo guardara en la ruta asignada en la configuración general.

## Solicitud
* `Id` - Identificador de la solicitud en la base de datos.
* `Fecha Creación` - Fecha de creación de la aplicación en formato UTC y Local.
* `Cod Estatus` - Código de estatus de solicitud regresado por el SAT.
* `Mensaje` - Mensaje de estatus de solicitud regresado por el SAT.
* `Paquete Id` - Id del paquete a descargar.
* `Paquete` - El paquete paquete con los CFDI regresado por el SAT.
* `Error` - Mensaje de error en caso de que algo haya salido mal.
* `Solicitud` - El contenido del XML asociado a la solicitud SOAP. Si queremos ver su contenido le damos click en el botón de archivo.
* `Respuesta` - El contenido del XML de respuesta. Si queremos ver su contenido le damos click en el botón de archivo.

Si la solicitud fue exitosa y aceptada la aplicación habrá descargado los CFDI en un archivo .zip en la ruta asignada en la configuración general.

## Solicitudes
En caso de que haya un error en alguna de las solicitudes se deberá crear una nueva solicitud. En esta pestana podremos ver todas las solicitudes de solicitud realizadas y asociadas a nuestra solicitud como también ver sus XML SOAP de solicitud y respuesta.