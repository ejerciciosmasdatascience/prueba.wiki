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
* Se expande la columna y se selecciona el valor  $v

