Lo primero que debes hacer para descargar tus CFDIs es crear una solicitud en la aplicación. 

Para crear una nueva solicitud debemos:
1. En el menu principal buscar y darle click a la opcion **Movimientos**.
2. Buscar y darle click a la opcion **Lista Solicitudes**
3. Se debe abrir una ventana.
4. Buscar el boton **Crear Nueva**.
5. Se debe abrir una ventana donde podremos capturar los datos necesario para poder crear y mandar una solicitud de descarga al SAT.

Una vez abierta la ventana Nueva Solicitud debemos capturar los siguientes datos:
* `Fecha Inicio` - Solo se buscarán CFDI, cuya fecha de emisión sea igual o mayor a la fecha inicial indicada en este parámetro. Parámetro obligatorio. Este parámetro no debe declararse en caso de realizar una consulta por el folio fiscal (UUID).
* `Fecha Fin` - Solo se buscarán CFDI, cuya fecha de emisión sea igual o menor a la fecha final indicada en este parámetro. Parámetro obligatorio. Este parámetro no debe declararse en caso de realizar una consulta por el folio fiscal (UUID).
* `RFC Emisor` - Contiene el RFC del emisor del cual se quiere consultar los CFDI. Parámetro obligatorio. Este parámetro no debe declararse en caso de realizar una consulta por el folio fiscal (UUID).
* `RFC Receptor` - Contiene el/los RFCs receptores de los cuales se quiere consultar los CFDIs Importante: El campo RfcReceptor, únicamente permite la captura de 5 registros como máximo.
* `RFC Solicitante` - Contiene el RFC del que está realizando la solicitud de descarga. Parámetro obligatorio. Este parámetro no debe declararse en caso de realizar una consulta por el folio fiscal (UUID). Adicionalmente debe corresponder al parámetro RfcEmisor
* `Tipo Solicitud` - Define el tipo de descarga: [Metadata, CFDI]

Una vez asignado los parámetros debemos darle click en el botón “crear”. **Este paso no envía la solicitud al SAT. Solamente crea un registro de solicitud en la base de datos de la aplicación.**

Para mandar la solicitud al SAT debemos:
1. En el menu principal buscar y darle click a la opcion **Movimientos**.
2. Buscar y darle click a la opcion **Lista Solicitudes**
3. Capturar el rango de fecha de las solicitudes a buscar
4. Darle click en el boton **Buscar**
5. Una vez cargada la lista de solicitud, seleccionar la solicitud deseada
6. Darle click en el boton **Procesar**

Esta acción envía las solicitudes de autenticacion, solicitud, verificación, y descarga en un solo paso.
En caso de ocurrir un error podremos revisar el resultado de cada solicitud en el modulo de **detalles de solicitud**. Para abrir este modulo debemos seleccionar la solicitud y darle click al botón **Ver Detalles**.
