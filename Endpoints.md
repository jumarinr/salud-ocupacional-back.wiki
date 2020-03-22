# Api - Salud ocupacional


### JSON DE RETORNO

Todas las rutas retornan lo mismo:

{<br>
    error: true o false,<br>
    mensaje: strin,g<br>
    datos: int, string, array, object etc.<br>
}

Si el error es true significa que hubo un error y se procederá a mostrar el mensaje, de lo contrario todo salio bien y se retornara un mensaje de éxito y los datos en caso de ser requeridos.

### DATOS DE SESIÓN

Los datos de la sesión pueden ser accedidos a través de los headers de respuesta mediante la clave "Session"

**En caso de que la sesión exista:**

{<br>
    id: (Id generado por la base de datos),<br>
    identificacion: (Identificacion dada por el empleado),<br>
    nombres: (Nombres del empleado),<br>
    areaTrabajo: (Area de trabajo del empleado)<br>
}

**Si la sesión no existe:**

En este caso se devolvera un false.

**IMPORTANTE:**<br>
Los datos de la sesion que se envian son un String, esto quiere decir que se usa un JSON.stringify() para convertir el objeto JSON en un String.
Si se quiere tratar esta informacion como un objeto JSON convencional, es necesario realizar un JSON.parse() y se podre acceder mediante la clave a todos los valores de la sesion.

En el caso en el que la sesion no exista, el false tambien sera tratado como un String, es decir, sera "false"

----------------------------------------------------------------------------------
# LOGIN/CERRAR SESIÓN
----------------------------------------------------------------------------------
**Metodo:** POST<br>
**Ruta:** /login

**Descripción:**
Acceder aquí permite validar la información del logeo de un usuario para saber si se ingresara al sistema o si hay algún error con la información de inicio de sesión.

**Recibe:**<br>
{<br>
    correo:,<br> 
    contrasena:,<br> 
}<br>

----------------------------------------------------------------------------------

**Metodo:** DELETE<br>
**Ruta:** /login

**Descripción:**
Acceder aquí cierra la sesión actual

----------------------------------------------------------------------------------
# EMPLEADOS
----------------------------------------------------------------------------------
**Metodo:** GET<br>
**Ruta:** /empleados

**Descripción:**
Acceder aquí permite conseguir todos los empleados que hay en la base de datos. (Retorna todos los empleados en el campo datos del JSON de retorno)

----------------------------------------------------------------------------------

**Metodo:** GET<br>
**Ruta:** /empleados/:id

**Descripción:**
Acceder aquí permite obtener el empleado que tenga el id recibido en la base de datos

**Observacion:**
La ruta debe contener la id unica del empleado en la base de datos que se desea consultar, es decir, la ruta debe quedar algo asi:<br>
**/empleados/5df782fv1c6a8d4**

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
    detallesVacunacion,<br>
}<br>

----------------------------------------------------------------------------------

**Metodo:** PUT<br>
**Ruta:** /empleados/:id

**Descripción:**
Acceder aquí permite actualizar la informacion de un empleado que tenga la id enviada.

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
    detallesVacunacion,<br>
}<br>

**Observacion:**
La ruta debe contener la id unica del empleado en la base de datos que se desea actualizar, es decir, la ruta debe quedar algo asi:<br>
**/empleados/5df782fv1c6a8d4**

----------------------------------------------------------------------------------

**Metodo:** GET<br>
**Ruta:** /empleados/:idEmpleado/vacunas/:idVacuna

**Descripción:**
Acceder aquí permite obtener el detalle de vacunación de un empleado que contiene aplicaciones, cantidad aplicada y demas, asociado con una determinada vacuna.

**Observacion:**
La ruta debe contener la id única del empleado en la base de datos del cual se desea obtener un determinado detalle de vacunación. Ademas de esto, tambien debe contener la id unica de la vacuna asociada con el detalle de vacunación que se desea ver, es decir, la ruta debe quedar algo asi:<br>
**/empleados/5df782fv1c6a8d4/vacunas/7yt712fh5c2a8h7**

----------------------------------------------------------------------------------

**Metodo:** POST<br>
**Ruta:** /empleados/:idEmpleado/vacunas/:idVacuna

**Descripción:**
Acceder aquí permite aplicarle una vacuna a un empleado.

**Recibe:**<br>
{<br>
    fechaAplicacion:<br>
}<br>

**Observacion:**
La ruta debe contener la id unica del empleado en la base de datos al que se le desea aplicar la vacuna. Ademas de esto, tambien debe contener la id unica de la vacuna que se desea aplicar, es decir, la ruta debe quedar algo asi:<br>
**/empleados/5df782fv1c6a8d4/vacunas/7yt712fh5c2a8h7**

----------------------------------------------------------------------------------

**Metodo:** PUT<br>
**Ruta:** /empleados/:idEmpleado/vacunas/:idVacuna

**Descripción:**
Acceder aquí permite editar una aplicación de cierta vacuna realizada a un empleado.

**Recibe:**<br>
{<br>
    numAplicacion:,<br>
    fechaAplicacion:<br>
}<br>

**Observacion:**
La ruta debe contener la id unica del empleado en la base de datos al que se le desea editar la aplicación de una vacuna. Ademas de esto, tambien debe contener la id unica de la vacuna asociada con la aplicación, es decir, la ruta debe quedar algo asi:<br>
**/empleados/5df782fv1c6a8d4/vacunas/7yt712fh5c2a8h7**<br><br>
Adicional, **numAplicacion** hace referencia al numero de la aplicación (1,2,3,4,...). Se debe enviar tal cual esta en la tabla desarrollada en el front-end. La **fechaAplicacion** hace referencia a la nueva fecha de aplicación con la cual se desea editar la aplicacion #**numAplicacion**

----------------------------------------------------------------------------------

**Metodo:** DELETE<br>
**Ruta:** /empleados/:idEmpleado/vacunas/:idVacuna

**Descripción:**
Acceder aquí permite eliminar una aplicación de cierta vacuna realizada a un empleado.

**Recibe:**<br>
{<br>
    numAplicacion:,<br>
}<br>

**Observacion:**
La ruta debe contener la id unica del empleado en la base de datos al que se le desea eliminar la aplicación de una vacuna. Ademas de esto, tambien debe contener la id unica de la vacuna asociada con la aplicación, es decir, la ruta debe quedar algo asi:<br>
**/empleados/5df782fv1c6a8d4/vacunas/7yt712fh5c2a8h7**<br><br>
Adicional, **numAplicacion** hace referencia al numero de la aplicación (1,2,3,4,...). Se debe enviar tal cual esta en la tabla desarrollada en el front-end.

----------------------------------------------------------------------------------
# VACUNAS
----------------------------------------------------------------------------------
**Metodo:** GET<br>
**Ruta:** /vacunas

**Descripción:**
Acceder aquí permite conseguir todas las vacunas que hay en la base de datos. (Retorna todas las vacunas en el campo datos del JSON de retorno)

----------------------------------------------------------------------------------

**Metodo:** GET<br>
**Ruta:** /vacunas/:id

**Descripción:**
Acceder aquí permite conseguir una unica vacuna que coincida con el id pasado mediante la url

**Observacion:**
La ruta debe contener la id unica de la vacuna en la base de datos que se desea consultar, es decir, la ruta debe quedar algo asi:<br>
**/vacunas/5df782fv1c6a8d4**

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
    cantidadAplicar:,<br>
    precio:,<br>
    prestadorServicio,<br>
}<br>

----------------------------------------------------------------------------------

**Metodo:** PUT<br>
**Ruta:** /vacunas/:id

**Descripción:**
Acceder aquí permite actualizar la información de una vacuna que tenga la id enviada.

**Recibe:**<br>
{<br>
    nombre:,<br>
    descripcion:,<br> 
    periodicidad:,<br>
    cantidadAplicar:,<br>
    precio:,<br>
    prestadorServicio,<br>
}<br>

----------------------------------------------------------------------------------

**Metodo:** DELETE<br>
**Ruta:** /vacunas/:id

**Descripción:**
Acceder aquí permite eliminar la vacuna que tena la id enviada

**Observacion:**
La ruta debe contener la id unica de la vacuna en la base de datos que se desea eliminar, es decir, la ruta debe quedar algo asi:<br>
**/vacunas/5df782fv1c6a8d4**

----------------------------------------------------------------------------------

**Metodo:** POST<br>
**Ruta:** /vacunas/informe

**Descripción:**
Acceder aquí retorna toda la información que va en el informe de costos de vacunas filtrada por las fechas enviadas (excepto el **TOTAL**, el cual es la suma de los respectivo subtotales retornados)

**Recibe:**<br>
{<br>
    fechaI:,<br>
    fechaF:,<br> 
}<br>

**NOTAS**:<br> 
- El formato con que se debe enviar cada fecha es como se muestra en el siguiente ejemplo: <br>

{<br>
	"fechaI": "2020-03-07T00:00:00.000+00:00", <br>
	"fechaF": "2020-03-09T00:00:00.000+00:00" <br>
}<br>

- Si se retorna un arreglo vacío ({"resultados"=[]}) es que no se encontró ninguna aplicación de alguna vacuna en el rango de fechas enviadas.

----------------------------------------------------------------------------------








