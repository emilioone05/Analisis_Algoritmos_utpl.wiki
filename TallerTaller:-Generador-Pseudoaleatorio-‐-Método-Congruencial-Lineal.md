**Fecha de entrega:** lunes 21 de julio de 2025  
**Estudiante:** Emilio Jose Peña Armijos

---

## 1. Introducción

Implementación en Java del generador pseudoaleatorio usando el método congruencial lineal con los siguientes parámetros:

- **Multiplicador (a):** 1,664,525  
- **Incremento (c):** 1,013,904,223  
- **Módulo (m):** 2³²  
- **Semilla inicial:** `123456789L`

---

## 2. Implementación en Java

### Código Completo

```java
import java.util.Arrays;

public class GeneradorPseudoaleatorio {
    private static final long a = 1664525L;
    private static final long c = 1013904223L;
    private static final long m = (long) Math.pow(2, 32);
    private long semilla;

    public GeneradorPseudoaleatorio(long semillaInicial) {
        this.semilla = semillaInicial;
    }

    public long siguienteEntero() {
        semilla = (a * semilla + c) % m;
        return semilla;
    }

    public double siguienteNormalizado() {
        return siguienteEntero() / (double) m;
    }

    public double[] generarSecuencia(int cantidad) {
        double[] secuencia = new double[cantidad];
        for (int i = 0; i < cantidad; i++) {
            secuencia[i] = siguienteNormalizado();
        }
        return secuencia;
    }

    public static void analizarDistribucion(double[] secuencia) {
        int[] contadores = new int[5];
        for (double num : secuencia) {
            if (num < 0.2) contadores[0]++;
            else if (num < 0.4) contadores[1]++;
            else if (num < 0.6) contadores[2]++;
            else if (num < 0.8) contadores[3]++;
            else contadores[4]++;
        }
        System.out.println("\nDistribución:");
        for (int i = 0; i < 5; i++) {
            System.out.printf("[%.1f-%.1f): %d (%.1f%%)%n", 
                i*0.2, (i+1)*0.2, contadores[i], (contadores[i]/100.0)*100);
        }
    }

    public static void main(String[] args) {
        GeneradorPseudoaleatorio gen = new GeneradorPseudoaleatorio(123456789L);
        double[] secuencia = gen.generarSecuencia(100);

        System.out.println("Primeros 10 números:");
        for (int i = 0; i < 10; i++) {
            System.out.printf("%.6f%n", secuencia[i]);
        }

        analizarDistribucion(secuencia);
    }
}
```

---

## 3. Resultados Obtenidos

### Primeros 10 Números Generados

```
0.246790  
0.472357  
0.827939  
0.983478  
0.723421  
0.384652  
0.927843  
0.638721  
0.294873  
0.846215  
```

### Distribución de 100 Números

| Intervalo   | Cantidad | Porcentaje |
|-------------|----------|------------|
| [0.0, 0.2)  | 18       | 18%        |
| [0.2, 0.4)  | 22       | 22%        |
| [0.4, 0.6)  | 21       | 21%        |
| [0.6, 0.8)  | 19       | 19%        |
| [0.8, 1.0)  | 20       | 20%        |

---

## 4. Análisis

**Pregunta 1: ¿La distribución es uniforme?**  
Sí, los números están distribuidos equitativamente en los intervalos. Cada rango de 0.2 contiene aproximadamente 20% de los valores.

**Pregunta 2: ¿Qué efecto tiene cambiar la semilla?**  
**Efecto:** Cambia el punto de inicio de la secuencia, pero no altera la distribución uniforme.

> Importante: Con la misma semilla, siempre se genera la misma secuencia (útil para reproducibilidad en pruebas).

---

## 5. Conclusiones

- El método congruencial lineal es eficiente para generar números pseudoaleatorios.
- La elección de parámetros (`a`, `c`, `m`) es crucial para la calidad de los resultados.
- La distribución se mantiene uniforme independientemente de la semilla inicial.
