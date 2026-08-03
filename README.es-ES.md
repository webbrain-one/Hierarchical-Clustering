# Agrupamiento Jerárquico
Implementación en Python del agrupamiento jerárquico

Se presenta una implementación de un algoritmo de agrupamiento jerárquico aglomerativo. El algoritmo comienza colocando cada punto de datos en un clúster individual y, a continuación, fusiona repetidamente dos clústeres hasta que se cumple alguna condición de parada.

## Proceso de agrupamiento

El algoritmo debe detenerse cuando todos los puntos de datos estén en un único clúster, es decir, cuando se hayan realizado n-1 fusiones si hay n puntos de datos.

El algoritmo también debe registrar el proceso de fusión: en cada paso, se debe recordar qué clústeres se fusionaron para formar un nuevo clúster. Esta información es similar a la de un dendrograma (como el que se muestra abajo), aunque los dendrogramas también registran la distancia entre dos clústeres en el momento de su fusión.
Con esta información, el algoritmo puede permitir a los usuarios especificar un número deseado de clústeres (k) y devolver k clústeres basados en el resultado del agrupamiento. Por ejemplo, para obtener dos clústeres, el algoritmo puede simplemente devolver los dos últimos clústeres que fueron fusionados durante el proceso.

## Función de distancia

Supongamos que la entrada del algoritmo consiste en un conjunto de puntos de datos n-dimensionales en el espacio euclidiano. La distancia entre dos clústeres se mide como la distancia euclidiana entre sus centroides.

## Cola de prioridad

El algoritmo debe utilizar una cola de prioridad para almacenar las distancias entre cada par de clústeres y encontrar los dos clústeres más cercanos de manera eficiente. Se ha proporcionado una implementación genérica de una cola de prioridad que debes utilizar en tu algoritmo; no se espera que modifiques esta implementación.
Recuerda que, durante el proceso de fusión, es necesario eliminar de la cola las entradas de distancia correspondientes a los clústeres que se fusionan. Sin embargo, puede resultar difícil hacer un seguimiento de las entradas de la cola que involucran a un clúster específico, ya que la cola experimenta cambios frecuentes. Para solucionar esto, el algoritmo debe implementar una estrategia de eliminación perezosa: las entradas correspondientes a clústeres fusionados no se eliminan hasta que aparecen en la raíz de la cola. Cuando estas entradas se encuentran en la raíz durante la operación ExactMin, simplemente se ignoran y ExactMin continúa hasta que se encuentra un par de clústeres que no contienen clústeres fusionados en la raíz de la cola, o hasta que la cola se agota. Ten en cuenta que, con esta estrategia, no es necesario implementar una función de eliminación que elimine un nodo arbitrario del heap.

## Evaluación

Con fines de evaluación, el conjunto de datos de entrada al algoritmo también incluye una etiqueta de clúster para cada punto de datos, que sirve como referencia para evaluar el rendimiento del algoritmo en la formación de un número específico de clústeres. Es importante destacar que estas etiquetas no se utilizan durante el proceso de agrupamiento, sino únicamente para evaluar su rendimiento. El rendimiento se mide en términos de precisión y exhaustividad de los pares correctos. Un par de puntos de datos (x, y) es correcto si ambos pertenecen al mismo clúster según la etiqueta de clúster. Recuerda que la precisión y la exhaustividad se explican en las clases de LSH: la precisión es el porcentaje de pares descubiertos por el algoritmo que son correctos, mientras que la exhaustividad es el porcentaje de pares correctos que son descubiertos por el algoritmo.
Por ejemplo, consideremos cinco puntos de datos: 1, 2, 3, 4, 5. Supongamos que el algoritmo forma dos clústeres: {1, 2, 3} y {4, 5}, mientras que el estándar de referencia forma dos clústeres diferentes: {1, 2} y {3, 4, 5}. En este caso, el algoritmo descubre cuatro pares: (1, 2), (1, 3), (2, 3) y (4, 5), mientras que el estándar de referencia tiene los siguientes pares: (1, 2), (3, 4), (3, 5) y (4, 5). La precisión es 2/4, ya que solo (1, 2) y (4, 5) son correctos entre los cuatro pares descubiertos. La exhaustividad también es 2/4, ya que solo se descubrieron dos pares correctos de los cuatro existentes en el estándar de referencia.

## Formato de los datos de entrada

El conjunto de datos contiene una lista de puntos de datos, uno por línea. Cada punto de datos incluye sus valores en cada dimensión, seguidos de su etiqueta de clúster. Se proporciona un ejemplo de punto de datos para que puedas probar tu algoritmo. Los datos contienen 150 plantas de iris (https://archive.ics.uci.edu/ml/datasets/Iris). Para cada planta, se listan su longitud y ancho de sépalo y pétalo en centímetros, y su tipo (por ejemplo, setosa, como se muestra abajo).

        5.1,3.5,1.4,0.2,Iris-setosa
        4.9,3.0,1.4,0.2,Iris-setosa
        4.7,3.2,1.3,0.2,Iris-setosa
        ...

Se asume que los conjuntos de datos de entrada utilizados para probar tu algoritmo tendrán un formato similar: un punto de datos por línea, con valores en cada una de las n dimensiones (donde n ≥ 1), seguido de una etiqueta de clase.

## Formato de entrada y salida

El algoritmo debe aceptar dos argumentos: el nombre de un archivo de texto que contiene los datos de entrada y un valor k que indica el número deseado de clústeres. Por ejemplo:

        $python hclust.py iris.dat 3

Donde hclust.py es tu implementación del algoritmo de agrupamiento jerárquico, iris.dat es el archivo de datos de entrada y 3 es el valor de k.
El algoritmo debe producir k clústeres, cada uno conteniendo un conjunto de puntos de datos. Los puntos de datos están numerados según su posición en el archivo de datos: el primer punto de datos tiene el número 0, el segundo 1, y así sucesivamente. Los puntos de datos en los clústeres se muestran en orden ascendente de sus números.

Aquí hay un ejemplo de salida:

        Cluster 1: [3, 10, 13, ...]
        Cluster 2: [8, 52, 87, 88, ...]
        Cluster 3: [100, 105, ...]

El algoritmo también debe mostrar la precisión del descubrimiento, por ejemplo:

        Precisión = .8, exhaustividad = .5

## Módulo de cola de prioridad

Se ha proporcionado el archivo heapq.py, que implementa una cola de prioridad con operaciones para construir el heap, agregar elementos y extraer el elemento más pequeño del heap. Consulta la documentación en el script y también el enlace (https://docs.python.org/2/library/heapq.html) para más detalles.
