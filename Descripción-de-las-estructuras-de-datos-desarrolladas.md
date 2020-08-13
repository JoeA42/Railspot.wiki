Para este proyecto se abordó el contenido de las Estructuras de Datos Generales, a través de la implementación de un grafo.
## Grafo
Para representar las estaciones de trenes, y las rutas entre estas, utilizamos un _Grafo Dirigido Ponderado_ o WDG _(Weighted Directed Graph)_. Esto porque podemos utilizar los vértices del grafo para representar las estaciones o localizaciones, y los arcos como las rutas entre estos.
```java
package com.btp.dataStructures.graphs;

import com.btp.dataStructures.lists.PriorityQueue;
import com.btp.dataStructures.lists.SinglyList;
// note, no external libraries were imported, only group-self-made structures were implemented.
public class MyGraph<T extends Comparable<T>> {
    private SinglyList<Vertex<T>> vertices;
    private SinglyList<Edge<T>> edges;

    /**
     * default graph constructor
     * instantiates the vertex and edge containing lists.
     */
    public MyGraph() {
        vertices = new SinglyList<>();
        edges = new SinglyList<>();
    }
}
```
#### Vértices
Como se mencionó, para estos se tiene la intención de una estación de trenes. Es por esto que se crean con un ID que es el nombre de la estación, y de esta forma un administrador puede buscar la información de cada estación, con el nombre de esta en el grafo. Estas "estaciones" tienen dos atributos de listas enlazadas, que son los vértices _incoming_, o sea, que tienen un arco que los conecta a este vértice (son unidireccionales pues el grafo es dirigido), y una de vértices _outgoing_, estos son al contrario, vértices que tienen una conexión (arco) **proveniente** del vértice/estación en cuestión. También, en ellos se guarda un valor de distancia mínima, que se usa durante un recorrido del grafo para calcular la ruta más corta entre dos estaciones mediante el algoritmo de **Dijkstra**.
```java
public class Vertex<T extends Comparable<T>> {
    private T value;
    // variables for Dijkstra Tree
    private Vertex<T> previous = null;
    private int minDistance = Integer.MAX_VALUE;
    
    private SinglyList<Vertex<T>> incoming;
    private SinglyList<Vertex<T>> outgoing;
    private State state;
    
    private double longitude;
    private double latitude;

    /**
     * Creates new Vertex with value T
     */
    public Vertex() {
        this.value = null;
        incoming = new SinglyList<>();
        outgoing = new SinglyList<>();
        state = State.UNVISITED;
    }
}
```

Se creó el enum `State` en el que se tienen distintas categorías para darle a un vértice, `VISITED`, `UNVISITED` y `COMPLETE`, esto también con el propósito de facilitar la implementación del algoritmo de Dijkstra.

#### Arcos
Los arcos ponderados o con pesos, facilitan la implementación de esta estructura al problema de los trenes, ya que estos permiten, además de determinar qué estación está conectada a otras, el _costo_ de recorrer esa ruta, o sea, la distancia en kilómetros entre esos dos puntos. Gracias a los arcos ponderados es que se puede utilizar Dijkstra, y que así el grafo le permite a los administradores la creación o modificación de rutas, y a los clientes, la compra de tiquetes cuyo precio se basa en la distancia de su recorrido.

a nivel de código, estos se componen de 3 datos estrictos/necesarios: un `Vertex` de fuente, o inicio de la ruta, otro de destino o final de la ruta, y un costo, que representa la distancia en km entre estos puntos, los cuales representan las estaciones. El otro dato indicado es un atributo de tipo `MyGraph`, esto es la clase de grafo implementada en este proyecto, y se usa para darle a cada arco una referencia a la instancia a la cual pertenecen.
```java
public class Edge<T extends Comparable<T>> {
    private Vertex<T> from;
    private Vertex<T> to;
    private int cost;
    private MyGraph<T> graph;
}
``` 


Al momento de crear los objetos de Vértices y Arcos, que son las estaciones y sus rutas, se utilizan los métodos del grafo que conectan estas tres clases y hacen posible la inserción, verificación de contenido y remoción del mismo dentro del grafo. El siguiente, es un método de ejemplo, se utiliza para añadir una ruta "completa", es decir, entre dos puntos solicitados, y su distancia.
```java
public void add(T source, T destination, int cost) {
        Edge<T> temp = findEdge(source, destination);
        if (temp != null) {
            // Don't allow multiple edges, update cost.
            System.out.println("Edge " + source + ',' + destination + " already exists. Changing cost to given value");
            temp.setCost(cost);
        }
        else {
            // this will also create the vertices
            Edge<T> edge = new Edge<>(source, destination, cost,this);
            edges.add(edge);
        }
    }
```