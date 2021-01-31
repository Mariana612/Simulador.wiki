***
![](https://i.imgur.com/9NtsTNP.png)
***
# Proyecto#3 
Ingeniería en Computadores

CE-1103: Algoritmos y Estructuras de Datos

Profesor: Jose Isaac Ramirez

Integrantes:

Jose Antonio Retana Corrales 2020144743

Mariana Navarro Jiménez 2020103902

Ignacio Vargas Campos 2019053776

Marcelo Truque Montero 202426017

Grupo: 2

29 Enero 2021

## Azure Devops

[Planificación y Administración del proyecto](https://dev.azure.com/JoseAntonioInc/AED1-P3-Circuit%20designer/_workitems/recentlyupdated/)
 
## Descripción del problema

Se debe desarrollar una aplicación que permita modelar y simular circuitos eléctricos. La aplicación debe de tener contar con tres modos:
* Modo Diseño
* Modo Simulación
* Modo Importación/Exportación

El modo Diseño debe permitir la creación de resistencias o fuentes de poder por parte del usuario. Además este debe ser capaz de nombrar cada resistencia a su gusto y elegir su valor numérico en Ohms o Voltios según corresponda. También se debe de dar la posibilidad de rotar los elementos puestos y conectarlos como el usuario desee. Finalmente, cuando el usuario haya terminado de diseñar el sistema, este podrá acceder de manera dinámica al modo simulación.
El modo simulación debe de mostrar, cuando se mantenga el mouse sobre un nodo electrónico, el voltaje y la corriente eléctrica que pasa a través de ese nodo. También se debe de dar la posibilidad al usuario de observar el camino de mayor tensión o de menor tensión entre dos nodos cualesquiera que este elija. Esto se debe de aplicar utilizando el algoritmo de Dijkstra. Finalmente se le debe de mostrar al usuario en orden ascendente y descendente los nombres de los componentes que este utilizó durante la creación del circuito. Para esto se deben utilizar dos algoritmos diferentes del Selection Sort y el Bubble Sort; uno para el ordenamiento ascendente y otro para el ordenamiento descendiente. 
El modo Importación ó Exportación debe de permitir al usuario exportar en un archivo txt su circuito eléctrico, y además también le permitirá importar un circuito desde un archivo txt y representarlo de manera correcta.

## Diagrama de Clases



## Descripción de las estructuras de datos desarrolladas
![](https://imgur.com/a/LNpZVX1)
[![](https://i.postimg.cc/Dz0Yb1NP/Untitled-Diagram.png)](https://postimg.cc/8F8b2fN7)

### Grafo
El grafo es una estructura que permite modelar y ordenar datos complejos o simples de manera dinámica y fácil de comprender. En este caso el grafo está modelado para representar un circuito eléctrico. Para efectos de este proyecto se consideró que lo mejor era crear un multigrafo que permitiera más de una conexión entre dos nodos diferentes. Además cada nodo tiene un nombre propio y un valor numérico que es la magnitud de su resistencia o voltaje. Entre cada nodo existe un peso que corresponde a la corriente existente entre nodos. Para implementar el sistema de pesos, cada nodo cuenta con un diccionario que marca entre cuales nodos existe una conexión y cuál sería el peso entre ambos nodos, en caso de que existan varias conexiones entre dos nodos, en vez de registrar un solo valor numérico, se registrará en una lista ordenada de menor a mayor.


## Descripción detallada de los algoritmos

### Dijkstra
El algoritmo de dijkstra implementado sirve para calcular el camino de menor tensión de un nodo dado hacia todos los nodos del grafo. Para efectos de este proyecto es necesario aplicar el mismo algoritmo pero que en vez de buscar el camino de menor tensión, busque el camino de mayor tensión. Cada nodo cuenta con un atributo distancia, que cuando se llama al algoritmo de Dijkstra, equivale a la distancia total que toma desde un nodo origen llegar a sí mismo, y una lista que registra secuencialmente los nodos por los que pasó para llegar a ese nodo. En caso de que se utilice el algoritmo dos veces, se deben resetear dos atributos de cada nodo, que corresponden a la distancia y el camino más corto o más largo desde un nodo dado.  

### Shell Sort
El shell sort es un algoritmo de ordenamiento de datos. En este caso se utilizó para ordenar los nombres de manera descendiente (mayor a menor). El algoritmo es una variación del insertion sort, pero permite hacer inserciones entre dos datos que estén alejados entre sí, mientras que el insertion solo permite hacer inserciones con los datos que estén adyacentes a él, por lo que moverlo largas distancias resulta en varias iteraciones que el shell sort se ahorra.

### Quick Sort
El quick Sort, similar a varios algoritmos de ordenamiento, se basa en ir dividiendo los datos en mitades de manera que un dato no se tiene que comparar con todos los datos de la lista, sino que se va comparando con un parte de ellos que se define al efectuar la partición. El quick sort Elije un dato, que en nuestro caso es el último, para efectuar la partición y posteriormente dentro de esa partición  se van efectuando recursivamente más particiones hasta que la lista quede completamente ordenada. En este caso el ordenamiento, utilizando este código, se hizo de forma ascendente (menor a mayor).

## Ejemplos de Corridas

### Grafo utilizado para las pruebas a la clase Grafo

[![](https://i.postimg.cc/T3hKzSbq/Whats-App-Image-2021-01-28-at-23-19-50.jpg)](https://postimg.cc/v4F8903c)

### Creación de Nodos con valor asociado

[![](https://i.postimg.cc/ZRWv6Qb5/Pruebas1.png)](https://postimg.cc/S2pKhDYB)

Se crea un grafo y se comienzan a insertar nodos

### Creación de conexiones entre nodos

[![](https://i.postimg.cc/vH0MdZ7C/Pruebas1.png)](https://postimg.cc/svGbYyNJ)

Se crean conexiones entre los nodos de un grafo

### Pruebas a los dos algoritmos de ordenamiento

[![](https://i.postimg.cc/jd5mPQNk/Pruebas1.png)](https://postimg.cc/BtrmGFmx)
[![](https://i.postimg.cc/qRJj04xZ/Pruebas1.png)](https://postimg.cc/sBLp4F8p)

En base a los nodos utilizados de prueba anteriores, se ordenan utilizando ambos algoritmos

### Pruebas al Algoritmo de Dijkstra

[![](https://i.postimg.cc/ZqMxkp00/Pruebas1.png)](https://postimg.cc/qt23ytsd)
[![](https://i.postimg.cc/FFcgqfvs/Pruebas1.png)](https://postimg.cc/jCx7nSCG)

En base a los nodos utilizados anteriormente se corrieron los algoritmos de dijkstra y la distancia mínima utilizada entre estos da igual.


## Problemas Encontrados
- La codificación de los grafos, en un principio fue complicado de plantear. Además internet cuenta con muchísima información sobre estos, tanta que entre sitio y sitio discrepan en el modo de implementar un grafo. Además, dentro del mismo grupo había diferentes opiniones sobre cómo implementar el grafo para modelar el problema descrito.
- El algoritmo de Dijkstra presentó diversas complicaciones, entre ellas, la implementación y el planteamiento en general fue complejo, sin embargo ayudaron varios videos aportados por los tutores de la materia. A pesar de estos videos, una vez implementado el algoritmo, este presentó varios problemas que poco a poco fueron solucionándose, mediante el estudio del mismo algoritmo y el planteamiento de diversas pruebas.
- El mecanismo de drag and drop dio varios porblemas al inicio, debido a que en pygame los elementos que se muestran en pantalla son imagenes que se pintan en el fondo del programa. Por lo que si se quiere mover un elemento en la pantalla, se tiene que repintar el fondo de la pantalla y repintar todos los elementos mostrados. Para solucionar dicho porblema se tuvo que crear una funcion que se encargaba de pintar todos los elementos nuevamente.
- Para utilizar el algoritmo de Dijkstra se tenia que utilizar las uniones del modo diseño como nodo. No obstante, este planteamiento fue altamente complejo y tomo varios intentos para lograr obtener los resultados deseados. 
- Al iniciar e lcodigo no se sabia como guardar objetos en el formato JSON. Con este objetivo se debe de  que crear una función que guarde los atributos de la clase en un diccionario para y para cargar los objetos del JSON hay que reconstruir los objetos con los atributos guardados

## Lecciones Aprendidas
- Los grafos pueden utilizarse para modelar situaciones reales, de manera práctica y que requiere un mínimo estudio decss estos. Además permite almacenar información de manera muy dinámica y fácil de acceder.
- Por otro lado el algoritmo de Dijkstra, requiere de un estudio mayor, y es relativamente complejo de plantear y codificar, sin embargo, después de un análisis de dicho código, y una amplia búsqueda de información en internet, se simplificó su aplicación bastante.
- La programacion recursiva es una herramienta util para la resolucion de ciertos problemas. Este esitlo de programacion fue util para poder realizar la funcion que convertia las uniones en nodos. 


