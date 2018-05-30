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

** MongoDB**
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


** MongoDB**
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





