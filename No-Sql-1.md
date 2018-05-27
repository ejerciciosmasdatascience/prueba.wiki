# Taller No-SQL 1 - Análisis de la población mundial Análisis de la tasa de muertes del mundo

El objetivo del taller es cargar informara desde una pagina web que nos permita establecer los nombres de los códigos de países e integrarlo con una base de datos NoSQL de tipo documental que aloja la información de las tasas de muerte. Una vez este integrada esta data procederemos a analizar esta información . 

***

## 1. Cargar información de códigos países desde una pagina web 

Si se analiza esta pagina pagina https://en.wikipedia.org/wiki/ISO_3166-1 , vamos a ver como esta los datos fuente y porque se dice que es semiestructurado.  Para ello se ingresa con Chrome y se presiona Ctrl + U y los datos se ven algo como esto:
![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop1.png?raw=true)


### ¿Facil de analizar esta data semi-estructuada? ¿como lo harian?

## 2. Cargar información de códigos países desde una pagina web 

* Se selecciona el tipo de conector adecuado como se ve a continuación:

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop2.png?raw=true)


* Se define la pagina web  https://en.wikipedia.org/wiki/ISO_3166-1 y conectarse como anónimo 

* Se observar varias agrupaciones de datos, se selecciona únicamente los códigos oficiales asignados como se visualiza a continuación:

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop3.png?raw=true)
* Se edita la consulta, ya que solo vamos a trabajar con las primera dos columnas, que corresponden a la descripción del país y su código de país

* Cambie el nombre de las columnas por cod_pais y nombre_pais


## 3. Conectarse a una base de datos NoSQL

 * Se selecciona el tipo de conector adecuado como se ve a continuación:

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop4.png?raw=true)

* Se definen los datos de conexión 

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop5.png?raw=true)

* Se escribe la constraseña :

**E50wlzD50MWmxGRPfsLrkYphuur0YmC1SoQXWdXbWJhLL1kBxVB6R2BT2mAFUQQyJNaABxKI7TjlLMLdHmpFMg==**


![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop6.png?raw=true)

## 4. Se selecciona la collection (tabla) a cargar

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop7.png?raw=true)

* Se cargan los datos

## 5. Se navega por la data anidada 

* Se expande la columna y se selecciona el valor  $v

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop8.png?raw=true)

* Se repite lo mismo que se realizo en el punto anterior, en donde básicamente se expanden y se seleccona el $v, para obtener los valores anidados. 

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop9.png?raw=true)

## 6. Se tranforma la data para dejarla en un modelo de datos 

Debido a que los años vienen anidados como columnas (1961, 1962,...)  es necesario realizar una conversión para volverlo como una sola columna que sea el año 
* Se expande la columna Country Code y se selecciona el $v

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop10.png?raw=true)

* Se eliminan columnas innecesarias como es Document.$v._id que contiene el identificador unico del documento y no lo requerimos para el ejercicio
* Se elimina la columna Document.$v.2017 ya que no contiene valores 
* Ahora se selecciona la columna de Country Code, y se procede a realizar un pivoteo de las demás columnas , para lo cual nos dirigimos a la petaña Transform , se selecciona la opcion Unpivot Columns 
* Una vez alli se selecciona Unpivot Other columns 
![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop11.png?raw=true)

* Como resultado la data queda transpuesta, donde el atributo es el año y Value el de la población 
![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop12.png?raw=true)

* Se expande el $v de Value para obtener el valor de la población y se convierte en valor numerico
* Se extrae de la columna de año todo  lo que este después del $v. y se cambie el formato a numérico
* Se cambian los nombres de las columnas a referentes logicos como Country Code, anio y población

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop13.png?raw=true)

* Se aplican los cambios 
**Nota:** Pueden aparecer 277 de errores en la carga

## 7. Se crea la relación entre los dos objetos de datos

* Se accede al modelo Entidad relación 

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop14.png?raw=true)

* Se realiza la relación entre las tablas por los campos Country Code y Alpha-3 code 


***

# Reto

Se tiene como objetivo analizar la información que acabos de modelar y obtener un resultado como el siguiente

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop15.png?raw=true)


## 1. Mapa de los países que se hacen parte del estudio 
* Generar un objeto que permita visualizar los valores de la población en un año o un rango de años específicos. 
* Es necesario aplicar un filtro visual por el campo Country , eliminando los valores nulos 

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop16.png?raw=true)
 
## 2. Ranking de Paises 
* Genera una objeto que visualice el top de 10 países con mayor población
* Genera una objeto que visualice el top de 10 países con menor población
* Es necesario aplicar un filtro visual por el campo Country , eliminando los valores nulos 

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop17.png?raw=true)
 

## 3. Análisis de tendencia por País Defina 
* Generar un objetivo que permita visualizar la tendencia por años de la población
* Es necesario tener relación entre el mapa y este objeto, tal que si se selecciona un país del mapa se afecte el objeto. 
* Es necesario aplicar un filtro visual por el campo Country , eliminando los valores nulos Filtre los valores nulos en 

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop18.png?raw=true)

## 4. Tendencia población del mundo 
* Generar un objetivo que permita visualizar la tendencia por años de la población
* Es necesario que la relación del filtro de mapa , ni de los años afecte esta objeto
* Es necesario aplicar un filtro visual por el campo Country code con valor WLD
* Agregue una linea de forecast 


***

## Ejercicios adicionales 

### 1.	Filtro de Texto 
* Agregue un filtro por país que permita buscar mientras usted escribe
* Se importa el objeto  Smart Filter by  OKViz https://okviz.com/smart-filter/
* Se crea un nuevo objeto de tipo Smart Filter y con el campo country 
* Aplique este filtro a todos con excepción del mapa y la tendencia del mundo

![](https://github.com/ejerciciosmasdatascience/prueba/blob/master/Poblacion/pop19.png?raw=true)
  
 
### 2. Identifique origen de valores nulos
* Creee una nueva pagina
* Realice una comparación para identificar el porque de los valores nulos

 






