# 🚀 Análisis Comparativo de Algoritmos para Grafos Ponderados

## 🌐 Introducción a los Algoritmos de Grafos

Los algoritmos de grafos son herramientas fundamentales en ciencias de la computación, utilizados para resolver problemas de optimización en redes complejas. Este documento explora tres algoritmos clave: Prim, Dijkstra y Kruskal, destacando sus características, implementaciones y aplicaciones prácticas.

## 🔍 Algoritmo de Prim (Árbol de Expansión Mínima)

### 📌 Concepto Fundamental
El algoritmo de Prim construye un MST agregando iterativamente la arista de menor peso que conecta un nodo incluido con uno no incluido.

### 🧠 Características Clave
- **Tipo de grafo**: No dirigido, conexo, ponderado
- **Estrategia**: Voraz (greedy)
- **Complejidad**: O(E log V) con heap binario
- **Ventajas**: Eficiente para grafos densos

```java
import java.util.*;

public class KruskalMST {

    static class Edge implements Comparable<Edge> {
        int src, dest, weight;

        public Edge(int src, int dest, int weight) {
            this.src = src;
            this.dest = dest;
            this.weight = weight;
        }

        @Override
        public int compareTo(Edge other) {
            return this.weight - other.weight;
        }
    }

    static class DisjointSet {
        int[] parent, rank;

        public DisjointSet(int size) {
            parent = new int[size];
            rank = new int[size];
            for (int i = 0; i < size; i++) {
                parent[i] = i;
            }
        }

        public int find(int x) {
            if (parent[x] != x) {
                parent[x] = find(parent[x]);
            }
            return parent[x];
        }

        public void union(int x, int y) {
            int rootX = find(x);
            int rootY = find(y);

            if (rootX == rootY) return;

            if (rank[rootX] < rank[rootY]) {
                parent[rootX] = rootY;
            } else if (rank[rootX] > rank[rootY]) {
                parent[rootY] = rootX;
            } else {
                parent[rootY] = rootX;
                rank[rootX]++;
            }
        }
    }

    public static void kruskalMST(int vertices, List<Edge> edges) {
        Collections.sort(edges);
        DisjointSet ds = new DisjointSet(vertices);
        List<Edge> result = new ArrayList<>();
        int totalWeight = 0;

        for (Edge edge : edges) {
            if (ds.find(edge.src) != ds.find(edge.dest)) {
                ds.union(edge.src, edge.dest);
                result.add(edge);
                totalWeight += edge.weight;
            }
        }

        System.out.println("Aristas en el MST:");
        for (Edge edge : result) {
            System.out.println(edge.src + " - " + edge.dest + " : " + edge.weight);
        }
        System.out.println("Peso total del MST: " + totalWeight);
    }

    public static void main(String[] args) {
        int V = 4;
        List<Edge> edges = new ArrayList<>();
        edges.add(new Edge(0, 1, 10));
        edges.add(new Edge(0, 2, 6));
        edges.add(new Edge(0, 3, 5));
        edges.add(new Edge(1, 3, 15));
        edges.add(new Edge(2, 3, 4));

        kruskalMST(V, edges);
    }
}