Conéctese a una página de Facebook
Este tutorial utiliza datos de la página de Facebook de Microsoft Power BI (https://www.facebook.com/microsoftbi). No necesita credenciales especiales para conectarse e importar datos desde esta página, excepto una cuenta personal de Facebook.

Abra Power BI Desktop y seleccione Obtener datos en el cuadro de diálogo Primeros pasos, o en la pestaña de la cinta Inicio, seleccione Obtener datos y luego seleccione Más ....

En el cuadro de diálogo Obtener datos, seleccione Facebook en el grupo Servicios en línea y luego seleccione Conectar.

Obtener datos

Aparecerá un cuadro de diálogo para avisarle sobre los riesgos de utilizar un servicio de terceros.

Advertencia de terceros

Selecciona Continuar El cuadro de diálogo de Facebook aparece.

Escriba o pegue el nombre de la página microsoftbi en el cuadro de texto Nombre de usuario, seleccione Publicaciones del menú desplegable Conexión y luego seleccione Aceptar.

Conectar

Cuando se le soliciten las credenciales, inicie sesión en su cuenta de Facebook y permita el acceso de Power BI a través de su cuenta.

Cartas credenciales

Después de conectarse a la página de Facebook de Power BI, verá una vista previa de los datos de las publicaciones de la página.

Vista previa de datos

Forma y transforma los datos importados
Desea ver y mostrar qué publicaciones tienen más comentarios a lo largo del tiempo, pero observa en la vista previa de los datos de Publicaciones que los datos de hora de creación son difíciles de leer y comprender, y no hay datos de comentarios en absoluto. Es necesario realizar algunos ajustes y limpieza de los datos para aprovechar al máximo. Puede utilizar el Editor de consultas de energía de Power BI Desktop para editar los datos antes o después de importarlos a Power BI Desktop.

Dividir la columna de fecha / hora
Primero, separe los valores de fecha y hora en la columna created_time para que sean más legibles.

En la vista previa de datos de Facebook, seleccione Editar.

Edición de vista previa de datos

El Editor de consultas de Power Desktop de Power BI se abre en una nueva ventana y muestra la vista previa de datos de la página de Facebook de Power BI.

Power Query Editor

Seleccione la columna created_time. Tenga en cuenta que actualmente es un tipo de datos de texto, indicado por un icono de ABC en el encabezado de la columna. Haga clic con el botón derecho en el encabezado y seleccione Dividir columna> Por delimitador en el menú desplegable, o seleccione Dividir columna> Por delimitador en Transformar en la pestaña Inicio de la cinta.

Dividir columna por delimitador

En el cuadro de diálogo Columna dividir por delimitador, seleccione Personalizado en el menú desplegable, ingrese T (el carácter que inicia la parte de tiempo de los valores de tiempo_creado) en el campo de entrada y seleccione Aceptar.

Dividir columna por diálogo delimitador

La columna se divide en dos columnas que contienen las cadenas antes y después del delimitador T y se denominan hora_creada1 y hora_creada2, respectivamente. Tenga en cuenta que Power BI ha detectado y cambiado automáticamente los tipos de datos a la fecha para la primera columna y la hora para la segunda columna, y ha formateado los valores de fecha y hora para que sean más legibles.

Cambie el nombre de las columnas haciendo doble clic en cada encabezado de columna, o seleccionando cada columna y luego seleccionando Cambiar nombre en el grupo Cualquier columna de la pestaña Transformar en la cinta de opciones, y escribiendo los nuevos encabezados de columna fecha_creado y hora_creado, respectivamente.

Nuevas columnas de fecha y hora

Expande la columna anidada
Ahora que los datos de fecha y hora son los que usted quiere, expondrá los datos de los comentarios al expandir una columna anidada.

Seleccione la columna object_link y luego seleccione el ícono del ícono expand para abrir el cuadro de diálogo Expand / Aggregate. Seleccione conexiones, y luego seleccione OK.

Expandir object_link

El encabezado de columna cambia a object_link.connections.

De nuevo, seleccione el ícono de ícono expandir en la parte superior de la columna object_link.connections, seleccione los comentarios, y luego seleccione OK. El encabezado de columna cambia a object_link.connections.comments.

Seleccione el ícono del ícono expandir en la parte superior de la columna object_link.connections.comments, y esta vez seleccione Agregado en lugar de Expandir en el cuadro de diálogo. Seleccione # Recuento de id. Y luego seleccione OK.

Comentarios agregados

La columna ahora muestra la cantidad de comentarios para cada mensaje.

Cambie el nombre de la columna Recuento de object_link.connections.comments.id a Número de comentarios.

Seleccione la flecha hacia abajo junto al encabezado Número de comentarios y seleccione Ordenar descendente para ver las publicaciones ordenadas de la mayoría a la menor cantidad de comentarios.

Comentarios por mensaje

Revisar los pasos de consulta
A medida que configuraba y transformaba los datos en Power Query Editor, cada paso se registraba en el área Pasos aplicados del panel Configuración de consultas, en el lado derecho de la ventana del Editor de consultas de energía. Puede retroceder en los Pasos Aplicados para ver exactamente qué cambios realizó y editarlos, eliminarlos o reorganizarlos si es necesario (aunque esto puede ser arriesgado, ya que cambiar los pasos anteriores puede interrumpir los pasos posteriores).

Después de aplicar las transformaciones de datos hasta el momento, sus Pasos aplicados deberían verse de la siguiente manera:

Pasos aplicados

Propina

Detrás de los Pasos aplicados se encuentran las fórmulas escritas en Power Query Language, también conocido como el lenguaje M. Para ver y editar las fórmulas, seleccione Editor avanzado en el grupo Consulta de la pestaña Inicio de la cinta.

Importar los datos transformados
Cuando esté satisfecho con los datos, seleccione Cerrar y Aplicar> Cerrar y Aplicar en la pestaña Inicio de la cinta de opciones para importarlo a Power BI Desktop.

Cerrar y aplicar
