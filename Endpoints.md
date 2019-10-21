## Api - Salud ocupacional

Todas las rutas retornan lo mismo:

{<br>
    error: true o false<br>
    mensaje: string<br>
    datos: int, string, array, object etc.<br>
}

Si el error es true significa que hubo un error y se procederá a mostrar el mensaje. De lo contrario todo salio bien y se retornara un mensaje de éxito y los datos en caso de ser requeridos.

----------------------------------------------------------------------------------

**Metodo:** POST<br>
**Ruta:** /login

**Descripción:**
Acceder aquí permite validar la información del logeo de un usuario para saber si se ingresara al sistema o si hay algún error con la información de inicio de sesión.

**Recibe:**<br>
{<br>
    correo:<br> 
    contrasena:<br> 
}<br>







