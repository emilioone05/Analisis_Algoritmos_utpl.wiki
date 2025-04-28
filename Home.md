
# 🧠 Análisis de Algoritmos - Wiki

<div align="center">
  <img src="https://img.shields.io/badge/Status-Activo-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Última_actualización-Abril_2025-blue" alt="Actualización">
</div>

---

## 📌 Índice
- [📊 Complejidad Computacional](#-complejidad-computacional)
- [📐 Notación Asintótica](#-notación-asintótica)
- [🔄 Análisis de Recursividad](#-análisis-de-recursividad)
- [🔀 Merge Sort](#-merge-sort)
- [🧪 Ejemplos Prácticos](#-ejemplos-prácticos)

---

## 📊 Complejidad Computacional

### ¿Qué son los algoritmos?
Un algoritmo es un **proceso** o conjunto de reglas definidas para realizar un cálculo, ya sea manualmente o mediante una máquina. Su función principal es transformar una entrada (*E*) en una salida (*s*), representada como:  
> **E → Algoritmo → s = f(E)**

---

### Conceptos clave en algoritmía

#### Instancia
Una **instancia** de un problema es una entrada específica que cumple con las restricciones del problema y para la cual se debe calcular una solución.  
- **Ejemplo:** En un problema de ordenación, la lista `[14, 13, 20]` es una instancia válida.

---

### Ejemplo práctico
**Problema:** Ordenar una secuencia de números en orden creciente.  
- **Input (Entrada):** `[14, 13, 20, 16, 18]`  
- **Output (Salida):** `[13, 14, 16, 18, 20]`  

---

## 📐 Notación Asintótica

La notación asintótica describe el **comportamiento límite** de funciones (como el tiempo de ejecución de algoritmos) cuando el tamaño de la entrada (*n*) tiende a infinito. Se usa para comparar la eficiencia de algoritmos.

---

### Tipos principales
1. **O (Big-O) - Cota Superior**  
   - `O(g(n))`: Todas las funciones que crecen **a lo sumo tan rápido** como `g(n)`.  
   - **Ejemplo:** `3n² + 5n + 2 ∈ O(n²)` (Algoritmo cuadrático).  

2. **Ω (Big-Omega) - Cota Inferior**  
   - `Ω(g(n))`: Todas las funciones que crecen **al menos tan rápido** como `g(n)`.  
   - **Ejemplo:** `n log n ∈ Ω(n)` (Algoritmos óptimos de ordenación).  

3. **Θ (Big-Theta) - Límite Ajustado**  
   - `Θ(g(n))`: Funciones que crecen **exactamente igual** que `g(n)` (combinación de O y Ω).  
   - **Ejemplo:** `½n² + 7n ∈ Θ(n²)`.  

4. **o (Little-o) y ω (Little-omega)**  
   - Versiones estrictas de O y Ω (sin igualdad).  

---

### Reglas prácticas
- **Descartar constantes:** `O(5n³) = O(n³)`.  
- **Mantener el término dominante:** `O(n² + log n) = O(n²)`.  
- **Jerarquía común:**  
  `O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ)`.

---

### Ejemplo comparativo
| Algoritmo   | Mejor caso | Peor caso | Notación Asintótica |  
|-------------|------------|-----------|---------------------|  
| Búsqueda lineal | `O(1)` (primer elemento) | `O(n)` | `Ω(1)`, `O(n)` |  
| Quicksort   | `O(n log n)` | `O(n²)` (pivote mal elegido) | `Θ(n log n)` en promedio |  

---

### Aplicaciones clave
- **Diseño de algoritmos:** Elegir la solución más eficiente.  
- **Optimización:** Identificar cuellos de botella.  

---

## 🔄 Análisis de Recursividad

Los algoritmos recursivos resuelven problemas dividiéndolos en subproblemas más pequeños. Su análisis implica evaluar:  
- **Caso base:** Condición que detiene la recursión.  
- **Llamadas recursivas:** Cómo el problema se divide en instancias más pequeñas.  
- **Ecuación de recurrencia:** Fórmula matemática que describe su tiempo de ejecución.  

---

### Métodos para resolver recurrencias
1. **Método maestro (Master Theorem):**  
   Útil para recurrencias de la forma:  
   `T(n) = a·T(n/b) + f(n)`  
   - **Ejemplo:** Mergesort (`T(n) = 2T(n/2) + O(n)` → `O(n log n)`).  

2. **Árbol de recursión:**  
   Visualiza las llamadas recursivas y suma el trabajo por nivel.  
   - **Ejemplo:** Torres de Hanói (`T(n) = 2T(n-1) + O(1)` → `O(2^n)`).  

3. **Sustitución:**  
   Adivina la solución y verifica por inducción matemática.  

---

### Ejemplo: Factorial recursivo
```python
def factorial(n):
    if n == 0:  # Caso base
        return 1
    return n * factorial(n - 1)  # Llamada recursiva
```

---

## 🔀 Merge Sort

### Concepto Clave
Algoritmo **divide y vencerás** que:
1. Divide el arreglo en mitades
2. Ordena recursivamente cada mitad
3. **Combina (merge)** las mitades ordenadas

```python
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2
        L = arr[:mid]
        R = arr[mid:]

        merge_sort(L)  # Ordena la mitad izquierda
        merge_sort(R)  # Ordena la mitad derecha

        # Combina (merge)
        i = j = k = 0
        while i < len(L) and j < len(R):
            if L[i] < R[j]:
                arr[k] = L[i]
                i += 1
            else:
                arr[k] = R[j]
                j += 1
            k += 1

        # Copia elementos restantes
        while i < len(L):
            arr[k] = L[i]
            i += 1
            k += 1

        while j < len(R):
            arr[k] = R[j]
            j += 1
            k += 1
```

```mermaid
graph TD
    A[8,3,5,1,6,2,7,4] --> B[8,3,5,1]
    A --> C[6,2,7,4]
    B --> D[8,3]
    B --> E[5,1]
    C --> F[6,2]
    C --> G[7,4]
    D --> H[8]
    D --> I[3]
    E --> J[5]
    E --> K[1]
    F --> L[6]
    F --> M[2]
    G --> N[7]
    G --> O[4]
    H & I --> P[3,8]
    J & K --> Q[1,5]
    L & M --> R[2,6]
    N & O --> S[4,7]
    P & Q --> T[1,3,5,8]
    R & S --> U[2,4,6,7]
    T & U --> V[1,2,3,4,5,6,7,8]
```
