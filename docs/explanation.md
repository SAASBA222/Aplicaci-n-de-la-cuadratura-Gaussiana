La cuadratura gaussiana es uno de los métodos más precisos y eficientes para calcular integrales de forma numérica. A diferencia de otros métodos (como Newton-Cotes) su poder radica en cómo selecciona los puntos de muestreo y los pesos.

# ¿Cómo se aplica?
Para poder aproximar la integral se utiliza la siguiente sumatoria:
$$
\int_{a}^{b} \mathrm{d}x\, f(x) \approx \sum_{k=1}^{N} w_k f(x_k)
$$

Donde \( w_i \) son los pesos y \( x_i \) son los puntos de muestreo.

# Características
- Sus puntos de muestreo son No equidisdantes.
- Es exacta para polinomios de grado 2N - 1.
- Su grado de libertad es mayor que otros métodos gracias a la elección óptima de puntos.

# Elección de puntos y pesos 
Los puntos \( x_i \) se eligen como las raíces de los polinomios de Legendre de orden n, mientras que los pesos \( w_i \) se calculan procurando que la fórmula sea exacta para polinomios de grado hasta 2n - 1. Los polinomios de Legendre utilizados son ortogonales en el intervalo [-1, 1] y pueden definirse:

*Recursivamente*
$$
P_0(x) = 1,\quad P_1(x) = x
$$
$$
(n+1)P_{n+1}(x) = (2n+1)xP_n(x) - nP_{n-1}(x)
$$

*Mediante la fórmula de Rodrigues*
$$
P_n(x) = \frac{1}{2^n n!} \frac{d^n}{dx^n} \left[(x^2 - 1)^n\right]
$$

# Ventajas y desventajas del método

*Ventajas*
- Posee alta precisión con pocos puntos de muestreo.
- Converge rápidamente ya que al aumentar el número de puntos, el error disminuye drásticamente.

*Desventajas*
- Requiere que la función sea "bien comportada" en el intervalo.
- Es difícil obtener una estimación precisa del error.
- En funciones con singularidades o discontinuidades se necesitan más puntos cerca de las regiones problemáticas.