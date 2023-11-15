## ¿Qué es el método de integración numérica Simpson?
La regla de Simpson es un método que calcula una integral definida al calcular el área de solapamiento de segmentos parabólicos en el intervalo de integración y luego sumándolos. En otras palabras, es la aproximación numérica de integrales definidas.

La regla de Simpson es la siguiente:

<img src="https://www.freecodecamp.org/news/content/images/2020/02/sim3.png" width="300">

En ella:

**f(x)** es llamado el integrando

**a** = límite inferior de integración

**b** = límite superior de integración

***

## Implementación en Scala 3
Para la implementación de este método en Scala 3 se hizo uso de los siguientes pasos:

1. Creamos una función "_integracion_" que se encargará de ejecutar el método Simpson
2. La función "_integracion_" recibe 3 parámetros:
  > * Una función "_func_" cualquiera que será la función a ser integrada, la misma recibe un parámetro **Real** y devuelve un valor **Real**.

  > * Los intervalos "_a_" y "_b_" los cuales son enteros.
3. Dentro de la función creamos una función lambda encargada de obtener la media de los intervalos "_a_" y "_b_", esta función llamada "_funcX_" recibe dos parámetros enteros (los intervalos "_a_" y "_b_") y retorna un valor real.
4. Finalmente se desarrolla la lógica que permitirá el cálculo aproximado de la integral de nuestra función.

* Adicional a esto se creó un método denominado "_error_" que recibe como parámetros el resultado esperado y el resultado obtenido para posteriormente restarlos, obtener su absoluto y así conseguir el margen de error de cada cálculo.

A continuación, el código:

```scala
def integracion(func: Double => Double, a: Int, b: Int): Double =
  val funcX = (a: Int, b: Int) => (a + b).toDouble / 2
  (b - a) * ((func(a) + (4 * func(funcX(a, b))) + func(b)) / 6)

val func = (x: Double) => -Math.pow(x, 2) + (8 * x) -12
// val func = (x: Double) => 3 * Math.pow(x, 2)
// val func = (x: Double) => x + 2 * math.pow(x, 2) - math.pow(x, 3) + 5 * math.pow(x, 4)
// val func = (x: Double) => ((2 * x) + 1) / (Math.pow(x, 2) + x)
// val func = (x: Double) => Math.pow(math.E, x)
// val func = (x: Double) => 1 / (Math.sqrt(x - 1))
// val func = (x: Double) => 1 / (1 + Math.pow(x, 2))

val result = integracion(func, 3, 5)

val errorFunc = (valEsp: Double, valObt: Double) => math.abs(valEsp - valObt)
errorFunc(7.33, result)
```


***
### Bibliografía

* https://flexbooks.ck12.org/cbook/c%C3%A1lculo-2.0/section/5.11/primary/lesson/integraci%C3%B3n-num%C3%A9rica%3A-regla-de-simpson-calc-spn/
* https://www.freecodecamp.org/espanol/news/la-regla-de-simpson-la-formula-y-como-funciona/