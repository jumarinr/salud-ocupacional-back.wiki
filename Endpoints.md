## Api - Salud ocupacional

Todas las rutas retornan lo mismo:

{<br>
    error: true o False<br>
    mensaje: string<br>
    datos: int, string, array, object etc.<br>
}

Si el mensaje es true, significa que hubo un error y se procedera a mostrar el mensaje. De lo contrario todo salio bien y se retornara un mensaje de exito y los datos en caso de ser requeridos.

----------------------------------------------------------------------------------

**Metodo:** POST<br>
**Ruta:** /login

**Descripcion:**
Acceder aqui permite validar la información del logeo de un usuario para saber si se ingresara al sistema o si hay algun error con la informacion de inicio de sesion.

**Recibe:**<br>
{<br>
    correo:<br> 
    contrasena:<br> 
}<br>







