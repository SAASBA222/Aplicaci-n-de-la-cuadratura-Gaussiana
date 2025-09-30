Este ejemplo aproximará la integral de la función:

\[
f(x) = x^6 - x^2 \sin(2x), \quad x \in [1,3]
\]

# Código utilizado para la aproximación

```
import numpy as np

def gaussxw(grado):
    punto, peso = np.polynomial.legendre.leggauss(grado)
    return punto, peso

def gaussxwab(liminf, limsup, x, w):
    return 0.5 * (limsup - liminf) * x + 0.5 * (limsup + liminf), 0.5 * (limsup - liminf) * w

def func_arg_int(x):
    return x**6 - (x**2 * np.sin(2 * x))

def eva_int(func, grad):
    pto_N, peso_N = gaussxw(grad)
    pto_esc_N, peso_esc_N = gaussxwab(1, 3, pto_N, peso_N)
    return np.sum(peso_esc_N * func(pto_esc_N))

tolerancia = 1e-10
valor_prev = None
for N in range(1, 11):
    resultado = eva_int(func_arg_int, N)
    if valor_prev is not None and np.abs(resultado - valor_prev) < tolerancia:
        print(f'El resultado más exacto se alcanza para N = {N} y es {eva_int(func_arg_int, N)}')
        break
    valor_prev = resultado
```

# Resultado obtendio
Al ejecutar este código, se obtendrá el valor de la integral y el valor de N que alcanza la tolerancia establecida. 
Gracias a que la función no es polinomial, no es posible obtener un resultado exacto para N, por eso, se utiliza una tolerancia de error para aproximar el valor en donde la función converge.

# Resultado utilizando otros valores
En el caso ilustrado en el código, se utiliza un rango de N de 1 - 10 y un error de tolerancia de $10^{-10}$, sin embargo, si utilizaramos otro valor de tolerancia y un rango apropiado que quepa dentro de esta podríamos obtener una aproximación distinta, por ejemplo, al tomar un error de $10^{-4}$ en un rango de 1 - 7 obtendríamos lo siguiente:

    >> El resultado más exacto se alcanza para N = 6 y es 317.34424688999616

Lo cual demuestra que el resultado variará dependiendo de los valores escogidos. Para el ejemplo anterior se hicieron varias pruebas antes de lograr obtener un resultado ya que para rangos más pequeños que el establecido inicialmente se necesita un error de tolerania mucho más grande para que las aproximaciones obtenidas lo logren abarcar. Si se tomara un rango más grande, entonces podrían utilizarse errores más pequeños y exactos.