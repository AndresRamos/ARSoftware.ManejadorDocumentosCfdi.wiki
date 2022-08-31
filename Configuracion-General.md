Antes de poder enviar solicitudes al SAT debemos ingresar el certificado SAT (.pfx) de la empresa, la contraseña y RFC perteneciente al certificado, y la ruta del directorio donde se deben guardar los CFDI descargados. Para asignar esto datos debemos modificar la **Configuracion General** de la aplicacion.

Para modificar la configuracion general debemos:
1. Abrir aplicacion.
2. En el menu principal buscar y dar click en la opcion **Configuracion**.
3. Darle click en la opcion **Configuracion General**.
4. Se abrira una ventana donde podremos modificar la configuracion.

Los datos que podemos modificar en esta ventana son:
* `Certificado` - Es el certificado proporcionado por el SAT en formato .pfx.
* `RFC` - El RFC de la empresa asociada al certificado.
* `Contrasena` - La contrasena del certificado.
* `Directorio Descargas` - La ruta al directorio donde se guardaron los CFDI descargados del sevicio web.

Una vez ingresado los datos le damos click al botón “actualizar”. Esta acción guarda la configuración general en la base de datos y ya estamos listos para empezar a crear solicitudes.