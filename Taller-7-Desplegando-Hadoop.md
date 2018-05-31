# Hadoop - Despliegue de un cluster

El objetivo de este taller es entender como se puede desplegar en unos simples pasos un sistema distribuido a traves de un clúster de Hadoop en máquinas virtuales sobre la plataforma Linux. 
Se va a interactuar con el procesamiento distribuido de datos como tambien como internamente estamos usando MapReduce en los diferentes mecanismos que vimos en clase. 

## Creación y despliegue del cluster de Hadoop

### 1. Entramos al portal de Azure

### 2. Vamos a crear un nuevo recurso

![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd1.png?raw=true)

### 3. Vamos al menu Analytics o escribimos en el buscador HDInsight

![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd1.png?raw=true) 

### 4. Seleccionamos HDInsight y le damos a crear

![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd3.png?raw=true)

### 5. En la configuración definimos los nombre del cluster, el tipo de suscripción utilizado y en el tipo de cluster es donde seleccionamos que tipo de despliegue tendremos, en este caso será Hadoop

![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd4.png?raw=true)

* Vamos a ver que es un despliegue sobre un cluster con sistema operativo Linux , ya que este es el más estable para este tipo de soluciones. 

### 6. Se define la información de almacenamiento 

![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd5.png?raw=true)

### 7. Se visualiza el resumen del cluster a desplegarse
 
![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd6.png?raw=true)

### 8. En el cluster size podemos definir la cantidad de nodos que tendrá nuestro entorno, y el costo del mismo.

![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd7.png?raw=true)

### 9. Le oprimimos Crear y voila, ya tenemos nuestro cluster.

![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/HD/hd8.png?raw=true)

### **El tiempo de despliegue usualmente es de 15 minutos**