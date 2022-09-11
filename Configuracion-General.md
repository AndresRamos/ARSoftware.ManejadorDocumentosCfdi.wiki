Antes de poder enviar solicitudes al SAT debemos ingresar el certificado SAT (.pfx) de la empresa, la contraseña y RFC perteneciente al certificado, y la ruta del directorio donde se deben guardar los CFDI descargados. Para asignar esto datos debemos modificar la **Configuracion General** de la aplicacion.

Es necesario capturar estos datos antes de poder crear solicitudes de descarga.

Para modificar la configuracion general debemos:
1. [Iniciar Sesion](https://github.com/AndresRamos/ARSoftware.ManejadorDocumentosCfdi/wiki/Iniciar-Sesion) y seleccionar empresa.
1. En el menu principal buscar y dar click en la opcion **Configuracion**.
1. Buscar y dar click en la opcion **Configuracion General**.
1. Se abre la ventana **Configuracion General** donde modificamos la configuracion general de la empresa.

## General

Para modificar los datos de la configuracion general:
1. Selcciona la pestana **General**.
1. Ingresa los datos correspondientes.
1. Una vez ingresado los datos le damos click al botón “actualizar”.
1. Se guarda la configuración general en la base de datos.
1. Se muestra mensaje de que la configuracion general se guardo exitosamente.

### Descripcion De Datos
* `Certificado` - Es el certificado proporcionado por el SAT en formato **.pfx**.
* `RFC` - El RFC de la empresa asociada al certificado.
* `Contrasena` - La contrasena del certificado.
* `Directorio Descargas` - La ruta al directorio donde se guardan los CFDI descargados del sevicio web.

 