# Métodos Numéricos - Euler y RK4

Implementación en Java del método de Euler y del método de Runge-Kutta de 4to orden (RK4) para resolver problemas de valor inicial de ecuaciones diferenciales ordinarias (EDOs) en el intervalo de x = 0 a x_final = 0.3 con y(0) = 1.

## Archivos del proyecto

- `src/MetodoEuler.java`: resuelve la EDO y' = x - y y permite variar el tamaño de paso h (por ejemplo, 0.1, 0.05 y 0.01).
- `src/MetodoRungeKutta.java`: resuelve la EDO y' = x + y mediante el método RK4.

## Clonar, compilar y ejecutar desde la terminal

```bash
git clone <url-del-repositorio>
cd <carpeta-del-repositorio>
cd src
javac MetodoEuler.java MetodoRungeKutta.java
java MetodoEuler
java MetodoRungeKutta