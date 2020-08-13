# Servidor  
 Dentro de la clase `MyGraph`, donde se encuentra la mayoría de la implementación del Grafo, se encuentran los métodos del algoritmo de Dijkstra, que se explica a continuación.

### Algoritmo de Dijkstra
Como es sabido, este algoritmo se emplea en grafos ponderados para calcular la ruta **posible** más corta entre dos vértices o nodos del grafo, este fue un algoritmo clave para la implementación del grafo pues es un requisito de esta estructura, que permita calcular la ruta más corta entre dos estaciones de tren, que vienen a ser los vértices.

El método principal (o sea, el que un administrador/desarrollador puede llamar para obtener esta ruta, está denominado como `getPath()`, este toma dos parámetros, `(from, to)`, los cuales son los objetos inicio y final de la ruta que se quiere calcular. Es entonces, este método el que se encarga de implementar el método `getShortestPath()`, el cual verifica que la ruta exista (que haya un camino recorrible entre el nodo de inicio y el nodo destino) para así utilizar el método de `Dijkstra()`.

estos métodos se ejecutan en el orden: 
1. `getPath()`, verifica si existe una ruta
2. `Dijkstra()`, va modificando los valores de los vértices y crea la información de la ruta solicitada
3. `getShortestPath()` utiliza el retorno de Dijkstra (true si logró calcular el camino más corto) para construir el que se va a retornar al usuario.

**método `getPath()`**
```java
    public SinglyList<String> getPath(T from, T to) {
        boolean test = Dijkstra(from);
        if (!test) {
            return null;
        }
        return getShortestPath(findVertex(to));
    }
```
**método `getShortestPath()`**
```java
    private SinglyList<String> getShortestPath(Vertex<T> target) {
        SinglyList<String> path = new SinglyList<>();
        // check for no path found
        if (target.getMinDistance() == Integer.MAX_VALUE) {
            path.add("No path found");
            return path;
        }
        // loop through the vertices from end target
        for (Vertex<T> v = target; v != null; v = v.getPrevious()) {
            path.add(v.getValue() + " : cost: " + v.getMinDistance());
        }
        // invert the list and return it
        return path.flip();
    }
```

**método `Dijkstra()`**
```java
    private boolean Dijkstra(T value) {
        if (vertices.getHead() == null) {
            return false;
        }
        // reset all the distances and the previous values.
        resetDistances();
        // make sure it is valid
        Vertex<T> source = findVertex(value);
        if (source == null) {
            return false;
        }
        // set to 0 and add to heap
        source.setMinDistance(0);
        // hover mouse on instance type to see it's import value
        PriorityQueue<Vertex<T>> pq = new PriorityQueue<>(new VertexComparator<>());
        pq.add(source);

        while (!pq.isEmpty()) {
            // pull off top of queue, based on priority
            Vertex<T> u = pq.poll();
            //loop through adjacent vertices
            for (int i = 0; i < u.getOutgoing().getLength(); i++) {
                Vertex<T> temp = u.getOutgoing().get(i).getData();
                //get the edge
                Edge<T> edge = findEdge(u, temp);
                if (edge == null) {
                    return false;
                }
                // add cost to current
                int totalDistance = u.getMinDistance() + edge.getCost();
                if (totalDistance < temp.getMinDistance()) {
                    // new cost is lower, set it and add to queue
                    pq.remove(temp);
                    temp.setMinDistance(totalDistance);
                    // link the vertex
                    temp.setPrevious(u);
                    pq.add(temp);
                }
            }
        }
        return true;
    }
```

Como el método `Dijkstra()` se ejecuta antes que el `getShortestPath()`, es el primer método el que se encarga de conseguir el camino más corto entre un vértice y el otro, el segundo método se encarga de ir imprimiendo los valores del costo total de la ruta, actualizándolo cada nodo que avanza, para así conocer por qué estaciones pasa el tren, y saber cuándos kilómetros recorre en cada paso, finalmente se determina también la distancia total de la ruta.
# Cliente