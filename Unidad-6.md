# 🚀 Algoritmos Divide y Vencerás en Java 

## 📚 Introducción al Paradigma Divide y Vencerás

El enfoque Divide y Vencerás es una estrategia algorítmica que:
1. **Divide** el problema en subproblemas más pequeños
2. **Resuelve** cada subproblema recursivamente
3. **Combina** las soluciones para obtener el resultado final

## 🔍 Búsqueda Secuencial (Lineal)

```java
public class BusquedaSecuencial {

    public static int buscar(int[] arreglo, int valor) {
        for (int i = 0; i < arreglo.length; i++) {
            if (arreglo[i] == valor) {
                return i; // Retorna el índice si encuentra el valor
            }
        }
        return -1; // Retorna -1 si no encuentra el valor
    }

    public static void main(String[] args) {
        int[] datos = {8, 10, 14, 24, 28, 35, 49, 56, 98};
        int objetivo = 28;
        
        int resultado = buscar(datos, objetivo);
        
        if (resultado != -1) {
            System.out.println("Valor encontrado en posición: " + resultado);
        } else {
            System.out.println("Valor no encontrado en el arreglo");
        }
    }
}
```
```java
public class BusquedaBinariaRecursiva {

    public static int buscar(int[] arreglo, int valor) {
        return buscarRecursivo(arreglo, valor, 0, arreglo.length - 1);
    }

    private static int buscarRecursivo(int[] arreglo, int valor, int inicio, int fin) {
        if (inicio > fin) {
            return -1; // Caso base: valor no encontrado
        }

        int medio = inicio + (fin - inicio) / 2;

        if (arreglo[medio] == valor) {
            return medio;
        } else if (arreglo[medio] < valor) {
            return buscarRecursivo(arreglo, valor, medio + 1, fin);
        } else {
            return buscarRecursivo(arreglo, valor, inicio, medio - 1);
        }
    }

    public static void main(String[] args) {
        int[] datos = {8, 10, 14, 24, 28, 35, 49, 56, 98};
        int objetivo = 28;
        
        int resultado = buscar(datos, objetivo);
        
        if (resultado != -1) {
            System.out.println("Valor encontrado en posición: " + resultado);
        } else {
            System.out.println("Valor no encontrado en el arreglo");
        }
    }
}