# Analizar información en MongoDB

## SQL vs Mongodb
Ya con la experiencia que se tiene lo primero es entender como se llaman los objetos y los comando de las consultas : 
Objetos :
* Lenguaje SQL			MongoDB
* Base de datos			Base de datos
* Tabla			Collection
* Fila			Documento o BSON 
* Columna			Campo
* Índic			indice
* joins			$lookup, documentos embebidos o anidados
* Llave primaria en SQL se define una única llave primaria  o una combinación de llaves primarias mientras que en MongoDb la llave primaria es automáticamente definida como el campo  _id.
Comandos para las sentencias

## Comparación de sentencias entre SQL y MongoDB
* WHERE
$match 
* GROUP BY 
$group  
* HAVING
$match 
* SELECT
$project 
* ORDER BY
$sort 
* LIMIT
$limit 
* COUNT()
$sum 
* Join
$lookup
 
Ahora hagamos unas consultas, para poner en practica estos comandos , con unas tablas que ya habíamos manejado , las cuales son :

* SalesOrderDetail
* SalesOrderHeader
* Product

***
Para hacer la comparación de resultados, abrir Microsoft SQL Server Management y crear una conexión con los siguientes parametros 

* Server name : cursojulian.database.windows.net
* Login : julian
* Password: Colombia2018

Ahora si procedemos a realizar la comparación de resultados


***

### Consulta 1 - Visualizar datos


**SQL**
Select * from [SalesLT].[SalesOrderDetail]

**MongoDB**
db.SalesOrderDetail.find({})

### Consulta 2 - Contar registros


**SQL**
select count(*) from [SalesLT].[SalesOrderDetail]


**MongoDB**
db.SalesOrderDetail.count()

### Consulta 3 - Sumatoria de campos

**SQL**
select sum(orderqty) "total" , sum(unitprice) "precio"
from [SalesLT].[SalesOrderDetail]


**MongoDB**
db.SalesOrderDetail.aggregate( [
   {
 $group: {        _id: null,
                         total: { $sum: "$OrderQty" },
                          precio: { $sum: "$UnitPrice" }
     }     } ] )

### Consulta 4 - Sumatoria por un campo especifico y orden del mismo


**SQL**
SELECT CustomerID,
       SUM(TotalDue) "total"
FROM [SalesLT].[SalesOrderHeader]
GROUP BY CustomerID
ORDER BY total

**MongoDB**
db.SalesOrderHearder.aggregate( [
   {
     $group: {         _id: "$CustomerID",
                                total: { $sum: "$TotalDue" }      }
   },   { $sort: { total: 1 } } ] )


### Consulta 5 - Filtrar datos 

**SQL**
SELECT *
FROM Product
Where Name like '%Sport%'

**MongoDB**
db.Product.find(
    {   "Name" : /^.*Sport.*$/i    }
)


### Consulta 6 - Obtener datos únicos 

**SQL**
SELECT distinct Name
FROM SalesLT.Product


**MongoDB**
db.Product.distinct( "Name" )



***

## Reto 1

Vamos a usar a MongoDB, vamos a hacer unas consultas y a crear datos, como tambien hacer cambios para experimentar como responde una base de datos NoSQL

### 1. Crear una collection con su nombre p.ej. amigo_de_wilson

### 2. Agregar datos en la collection creada 

2.1 Se agrega un documento anidado
db.amigo_de_wilson.insert(
    {
        nombre:"Julian",
        hobbyes:["viajar","leer","un buen vino", "futbol"],
        sueldo: 109555,
        amigos:
        [
            {nombre_amigo:"Wilson", ocupacion:"Presidente Compensar"},
            {nombre_amigo:"Amigo de Wilson", ocupacion:"Vicepresidente compensar"}
        ]
    }
    );

2.2 Es necesario adicionar otro campo con twitter, hagamoslo

 db.amigo_de_wilson.insert(
    {
        nombre:"Eduardo",
        twitter: "@julian_grijalba",
        sueldo: 70000,
        hobbyes:["viajar","leer","un buen vino", "futbol"],
        amigos:
        [
            {nombre_amigo:"Wilson", ocupacion:"Presidente Compensar"},
            {nombre_amigo:"Amigo de Wilson", ocupacion:"Vicepresidente compensar"}
        ]
    }
    );

### 3. Eliminemos el primer registro buscandolo por el nombre

 db.amigo_de_wilson.remove({'nombre':"Julian"})

### 4. Agregue 10 a 15 documentados mas, en donde cada vez que agregue adicione un nuevo campo en documento
### 5. Visualice el resultado
### 6. Encuentre las personas que hay (nombre) que tienen al menos una letra "a"
### 7. Cuente el número de documentos que hay ahora
### 8. Sume el sueldo de todos los documentos que tiene 
### 9. Encuentre el sueldo por persona
### 10. Obtenga la lista de personas que hay (nombre) en la collection 
### 11. Obtenga la lista de amigos que tiene en la collection


***

## Reto 2
### 1. Visualice las collection migration, mortalidad, population 
### 2. ¿cuantos documentos hay en  migration, mortalidad, population ?
### 3. Sume los valores de poblacion por region de las collection migration, mortalidad, population, ¿cual es la mayor?
### 4. Sumando la poblacion de las collections migration, mortalidad, population , ¿cual de estas tres tiene un valor mas alto cuando la region/country name es World? 
### 5. identifique las regiones/country name únicos en migration, mortalidad, population , ahora compárelos, ¿cuales tienen mas? ¿por que ? 
