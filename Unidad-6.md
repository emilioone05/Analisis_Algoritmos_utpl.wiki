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
```
# 📊 Cálculo de Mediana y Multiplicación de Matrices en Java

## 🔍 Cálculo de la Mediana

### 📚 Concepto Estadístico
La mediana es el valor central de un conjunto de datos ordenados:
- **Conjunto impar**: Valor central exacto
- **Conjunto par**: Promedio de los dos valores centrales

### ⚡ Implementación Java

```java
import java.util.Arrays;

public class CalculadoraMediana {

    public static double calcularMediana(int[] datos) {
        // Paso 1: Ordenar el arreglo
        Arrays.sort(datos);
        
        int n = datos.length;
        
        // Caso arreglo vacío
        if (n == 0) throw new IllegalArgumentException("Arreglo vacío");
        
        // Paso 2: Determinar si es par o impar
        if (n % 2 != 0) {
            // Caso impar
            return datos[n / 2];
        } else {
            // Caso par
            int medio1 = datos[(n / 2) - 1];
            int medio2 = datos[n / 2];
            return (medio1 + medio2) / 2.0;
        }
    }

    public static void main(String[] args) {
        int[] datosImpares = {3, 1, 4, 2, 5};
        int[] datosPares = {7, 3, 5, 1};
        
        System.out.println("Mediana (impar): " + calcularMediana(datosImpares));
        System.out.println("Mediana (par): " + calcularMediana(datosPares));
    }
}

![esc5](https://github.com/emilioone05/Analisis_Algoritmos_utpl/blob/main/9.png?raw=true)
![esc6](https://github.com/emilioone05/Analisis_Algoritmos_utpl/blob/main/10.png?raw=true)
![esc7](https://github.com/emilioone05/Analisis_Algoritmos_utpl/blob/main/11.png?raw=true)
![esc8](https://github.com/emilioone05/Analisis_Algoritmos_utpl/blob/main/12.png?raw=true)