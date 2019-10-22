# Api - Salud ocupacional

Todas las rutas retornan lo mismo:

### JSON DE RETORNO

{<br>
    error: true o false<br>
    mensaje: string<br>
    datos: int, string, array, object etc.<br>
}

Si el error es true significa que hubo un error y se procederá a mostrar el mensaje, de lo contrario todo salio bien y se retornara un mensaje de éxito y los datos en caso de ser requeridos.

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

----------------------------------------------------------------------------------
# EMPLEADOS
----------------------------------------------------------------------------------
**Metodo:** GET<br>
**Ruta:** /empleados

**Descripción:**
Acceder aquí permite conseguir todos los empleados que hay en la base de datos. (Retorna todos los empleados en el campo datos del JSON de retorno)

----------------------------------------------------------------------------------

**Metodo:** POST<br>
**Ruta:** /empleados

**Descripción:**
Acceder aquí permite almacenar un empleado en la base de datos de forma permanente.

**Recibe:**<br>
{<br>
    tipoDocumento:,<br>
    documento:,<br> 
    correo:,<br> 
    nombres:,<br>
    apellidos:,<br> 
    fechaNacimiento:,<br>
    direccion:,<br> 
    telefono:,<br>
    celular:,<br> 
    telefonoFamiliar:,<br>
    nivelRiesgo:,<br>
    tipoTrabajador,<br>
    **OPCIONAL registradoPor,<br>
    detallesVacunacion,<br>
}<br>

----------------------------------------------------------------------------------

**Metodo:** POST<br>
**Ruta:** /eliminarEmp

**Descripción:**
Acceder aquí permite eliminar un empleado en la base de datos de forma permanente.

**Recibe:**<br>
{<br>
    identificacion:<br>
}<br>

----------------------------------------------------------------------------------


# VACUNAS
----------------------------------------------------------------------------------
**Metodo:** GET<br>
**Ruta:** /vacunas

**Descripción:**
Acceder aquí permite conseguir todas las vacunas que hay en la base de datos. (Retorna todas las vacunas en el campo datos del JSON de retorno)

----------------------------------------------------------------------------------

**Metodo:** POST<br>
**Ruta:** /vacunas

**Descripción:**
Acceder aquí permite almacenar una vacuna en la base de datos de forma permanente.

**Recibe:**<br>
{<br>
    nombre:,<br>
    descripcion:,<br> 
    periodicidad:,<br>
    cantidadAplicar:,<br>,
    prestadorServicio,<br>
}<br>

----------------------------------------------------------------------------------









