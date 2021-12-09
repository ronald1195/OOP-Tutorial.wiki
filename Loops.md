## For Loops

Un "for loop" en Python es usado para iterar sobre una secuencia (listas, tuples, diccionaries, conjuntos -set- o un string).
En otros lenguajes de programación como C++ un "for loop" se usa de una manera un poco distinta. 

En muchos lenguajes de programación que se centran en classes y objetos un "for loop" es usado para repetir una accion un determinado numero de veces. Python es capaz de hacer esto pero la habilidad de iterar por cada elemento es una caracteristica poderosa de este lenguaje que simplifica de manera circunstancial la complejidad de utilizar objetos especializados. C++ y otros lenguajes usan algo llamado "iterators" que son punteros de memoria especializados para "apuntar" a partes especificas de un objeto como una lista y que replican comportamiento de un for loop en Python. 

Hay diferentes maneras de utilizar un for loop. En esta sección vamos a aprender acerca de las varias maneras en las que podemos generar este comportamiento iterativo y a usar cada una de esas maneras en ejercicios que nos ayudaran a poner en practica el entendimiento de estos conceptos.


## Range

Podemos iterar a travez de un range usando range(inicio , final, [recurrencia]). Range toma al menos un argumento. Cuando range recibe un solo argumento entonces el loop va a ejecutarse empezando desde cero hasta el indice que le demos. Es importante notar que range es exclusivo con el argumento que representa el final de una lista de modo que si usamos range(10) esto significa que el valor maximo que range va a utilizar es 9. 

    for  i in range(10):
        print( i )

    """ 
    Resultado:
    0 1 2 3 4 5 6 7 8 9
    """

Podemos usar tambien dos argumentos range(inicio , final). Es importante notar que el primer argumento va a ser inclusivo y el segundo va a seguir siendo exclusivo.

    for i in range(1,11):
        print( i )
   
    """ 
    Resultado:
    1 2 3 4 5 6 7 8 9 10
    """

Python nos da la libertad de asignar un tercer valio a range. Este valor es opcional y representa la recurrencia del loop. Concidera el siguiente ejemplo para comprender como es que este argumento altera la manera en que el loop funciona. 

    for i in range(2, 11, 2):
        print( i )

    """ 
    Resultado:
    2 4 6 8 10
    """


    # range tambien puede tomar argumentos negativos
    for i in range(-2, -11, -2):
        print( i )

    """ 
    Resultado:
    -2 -4 -6 -8 -10
    """

Python nos permite iterar a travez de objetos, como listas, de manera sencilla.

## For-each Loops

    numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    for x in numeros:
        print( x )

    """ 
    Resultado:
    1 2 3 4 5 6 7 8 9 10
    """

    # No tenemos que uasr numeros necesariamente
    mi_lista = ["carro", "casa", "perro", "otro"]
    for x in mi_lista:
        print( x )

    """ 
    Resultado:
    carro casa perro otro
    """

    # Otro ejemplo
    palabra = "murcielago"
    for letra in palabra:
        print( letra )

    """ 
    Resultado:
    m u r c i e l a g o
    """

## While Loops

    i = 1
    while i <= 10:
        print( i )


Las anteriores son las maneras mas comunes y basicas de iterar a traves de rangos [utilizando]

