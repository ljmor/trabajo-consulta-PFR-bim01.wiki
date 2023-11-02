# Trabajo Consulta Bim01

## ¿Qué es el método de integración numérica Simpson?
La regla de Simpson es un método que calcula una integral definida al calcular el área de solapamiento de segmentos parabólicos en el intervalo de integración y luego sumándolos. En otras palabras, es la aproximación numérica de integrales definidas.

La regla de Simpson es la siguiente:

<img src="https://www.freecodecamp.org/news/content/images/2020/02/sim3.png" width="300">

En ella:

**f(x)** es llamado el integrando

**a** = es el límite inferior de integración

**b** = es el límite superior de integración

***

## La Regla de 3/8 de Simpson

La regla de 3/8 de Simpson es similar a la regla de 1/3 de Simpson, con la única diferencia de que, para la regla de 3/8, el interpolante es un polinomio cúbico. Aunque la regla de 3/8 utiliza un valor de función más, es aproximadamente dos veces más precisa que la regla de 1/3.

La regla de 3/8 de Simpson establece:

<img src="https://www.freecodecamp.org/news/content/images/2020/02/sim6.png" width="400">

***

## El método Simpson gráficamente

El Método de Simpson sustituye a la curva **_y = f(x)_** por una serie de arcos contiguos, cada uno de estos arcos es un arco de parábola de eje vertical. Esto nos lleva a aproximar el área bajo la curva mediante la suma de las áreas bajo cada arco de parábola. 
El procedimiento es similar al de los Trapecios, con la siguiente condición:

> El número de subintervalos debe ser un número par.

Esta condición surge del hecho que para definir la ecuación de una parábola se necesitan tres puntos.

<img src="https://www.freecodecamp.org/news/content/images/2020/02/sim01.jpg" width="400">

***
### Bibliografía

* https://flexbooks.ck12.org/cbook/c%C3%A1lculo-2.0/section/5.11/primary/lesson/integraci%C3%B3n-num%C3%A9rica%3A-regla-de-simpson-calc-spn/
* https://www.freecodecamp.org/espanol/news/la-regla-de-simpson-la-formula-y-como-funciona/
* https://www.geogebra.org/m/tWqP2w
