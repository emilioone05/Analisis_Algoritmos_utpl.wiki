# Algoritmo de Kruskal
## Análisis y Aplicación Práctica

▌Concepto Fundamental:
El algoritmo de Kruskal pertenece a la clase de algoritmos voraces (greedy) que resuelven el problema de encontrar el Árbol de Expansión Mínima (MST) en grafos no dirigidos ponderados. Su importancia radica en su aplicación en:

• Diseño de redes de telecomunicaciones
• Planificación de infraestructuras
• Optimización de rutas logísticas
• Análisis de clusters en ciencia de datos

▌Teoría Matemática Subyacente:
Dado un grafo G = (V, E) conexo no dirigido con función de peso w: E → ℝ, el algoritmo encuentra:

argmin { w(T) | T ⊆ E ∧ (V, T) es árbol }

Donde w(T) = Σ w(e) para e ∈ T


La optimalidad se garantiza mediante:
1. Ordenamiento no-decreciente de aristas
2. Selección segura (teorema de corte seguro)
3. Estructura union-find para detección eficiente de ciclos

▌Implementación Optimizada en Java:

```java
import java.util.*;

public class KruskalOptimo {
    
    // Representación de conexión entre nodos
    static class Enlace {
        final int inicio, fin, peso;
        
        public Enlace(int inicio, int fin, int peso) {
            this.inicio = inicio;
            this.fin = fin;
            this.peso = peso;
        }
        
        @Override
        public String toString() {
            return String.format("%d ↔ %d [%d]", inicio, fin, peso);
        }
    }
    
    // Gestor eficiente de componentes conexas
    static class DisjointSet {
        private final int[] padre;
        private final int[] rango;
        
        public DisjointSet(int n) {
            padre = new int[n];
            rango = new int[n];
            for (int i = 0; i < n; i++) {
                padre[i] = i;
            }
        }
        
        public int encontrar(int x) {
            if (padre[x] != x) {
                padre[x] = encontrar(padre[x]);
            }
            return padre[x];
        }
        
        public boolean unir(int x, int y) {
            int raizX = encontrar(x);
            int raizY = encontrar(y);
            
            if (raizX == raizY) return false;
            
            if (rango[raizX] < rango[raizY]) {
                padre[raizX] = raizY;
            } else if (rango[raizX] > rango[raizY]) {
                padre[raizY] = raizX;
            } else {
                padre[raizY] = raizX;
                rango[raizX]++;
            }
            return true;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        
        System.out.println("╔════════════════════════════╗");
        System.out.println("║  SISTEMA DE KRUSKAL v2.0   ║");
        System.out.println("╚════════════════════════════╝");
        
        System.out.print("\nNúmero de nodos: ");
        int V = sc.nextInt();
        
        System.out.print("Número de conexiones: ");
        int E = sc.nextInt();
        
        List<Enlace> enlaces = new ArrayList<>();
        
        System.out.println("\nIntroduzca las conexiones (formato: inicio fin peso):");
        for (int i = 0; i < E; i++) {
            System.out.print("Conexión " + (i+1) + ": ");
            int u = sc.nextInt();
            int v = sc.nextInt();
            int w = sc.nextInt();
            enlaces.add(new Enlace(u, v, w));
        }
        
        ejecutarKruskal(V, enlaces);
    }
    
    private static void ejecutarKruskal(int V, List<Enlace> enlaces) {
        Collections.sort(enlaces, Comparator.comparingInt(e -> e.peso));
        DisjointSet ds = new DisjointSet(V);
        List<Enlace> mst = new ArrayList<>();
        int costoTotal = 0;
        
        System.out.println("\n► Proceso de construcción del MST:");
        for (Enlace e : enlaces) {
            System.out.printf("\nAnalizando %s... ", e);
            if (ds.unir(e.inicio, e.fin)) {
                mst.add(e);
                costoTotal += e.peso;
                System.out.print("✓ Añadido al árbol");
            } else {
                System.out.print("✗ Descartado (crearía ciclo)");
            }
        }
        
        System.out.println("\n\n╔════════════════════════════╗");
        System.out.println("║  RESULTADOS FINALES       ║");
        System.out.println("╚════════════════════════════╝");
        
        System.out.println("\nÁrbol de Expansión Mínima:");
        mst.forEach(System.out::println);
        
        System.out.println("\n● Costo total: " + costoTotal);
        System.out.println("● Aristas seleccionadas: " + mst.size());
        System.out.println("● Eficiencia teórica: O(E log V)");
    }
}


<img width="1913" height="1199" alt="Screenshot 2025-07-28 015655" src="https://github.com/user-attachments/assets/560ff9d3-9dab-4e24-80e5-e7e96ac3d405" />
<img width="553" height="762" alt="Screenshot 2025-07-28 022727" src="https://github.com/user-attachments/assets/319d2429-979c-4ff1-82e8-d93cd424a738" />
