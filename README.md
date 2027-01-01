# Simulación de la Máquina de Galton (Proyecto M3)

Este proyecto simula el comportamiento de una **Máquina de Galton** con 3,000 canicas y 12 niveles de obstáculos utilizando Python. El resultado final se muestra en un histograma que refleja cómo se distribuyen las canicas en los diferentes contenedores.

## Lógica de la Máquina de Galton

En lugar de recurrir a la función `normal()` para generar los datos de forma directa, el programa reproduce el recorrido físico de cada canica paso a paso:

1. **Niveles (12 filas):** Cada canica atraviesa 12 niveles de clavos u obstáculos.
2. **Pasos aleatorios independientes:** En cada nivel, se utiliza `random.randint(0, 1)` para decidir el desvío (50% probabilidad de ir a la izquierda con `0` o a la derecha con `1`). Cada decisión es independiente de la anterior.
3. **Contenedores finales:** Al sumar los 12 pasos, la canica termina en un contenedor entre el `0` y el `12`.
4. **Distribución en campana:** Al repetir el proceso 3,000 veces, la mayoría de las canicas se concentra en los contenedores centrales (alrededor del 6), ya que existen muchas más combinaciones de ceros y unos que suman un valor medio que combinaciones extremas (todos ceros o todos unos).

## Estructura del proyecto

- `RICARDO_LLERA_proyectoM3.py`: Script principal que contiene la simulación individual, el procesamiento de las 3,000 canicas y la generación del histograma.
- `README.md`: Documentación del proyecto.

## Requisitos y ejecución

Se requiere Python 3 y la librería `matplotlib`.

1. Instalar dependencia (si no se ejecuta en Google Colab):
   ```bash
   pip install matplotlib

## Reflexión Personal

Separar el programa en funciones pequeñas (simular_canica, ejecutar_simulacion y graficar_resultados) hace que el código sea mucho más fácil de leer, depurar y modificar que si todo estuviera amontonado en un solo bloque. Si en el futuro quiero cambiar el número de canicas o de niveles, solo ajusto un parámetro en main() sin tocar la lógica interna.

Además, trabajar con los módulos random y matplotlib.pyplot demuestra cómo aprovechar herramientas estándar y externas en Python para resolver un problema completo: desde generar datos masivos mediante lógica básica hasta visualizarlos de forma clara en un gráfico.
