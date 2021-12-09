## For Loops

Un "for loop" en Python es usado para iterar sobre una secuencia (listas, tuples, diccionaries, conjuntos -set- o un string).
En otros lenguajes de programación como C++ un "for loop" se usa de una manera un poco distinta. 

En muchos lenguajes de programación que se centran en classes y objetos un "for loop" es usado para repetir una accion un determinado numero de veces. Python es capaz de hacer esto pero la habilidad de iterar por cada elemento es una caracteristica poderosa de este lenguaje que simplifica de manera circunstancial la complejidad de utilizar objetos especializados. C++ y otros lenguajes usan algo llamado "iterators" que son punteros de memoria especializados para "apuntar" a partes especificas de un objeto como una lista y que replican comportamiento de un for loop en Python. 

Hay diferentes maneras de utilizr un for loop. En esta sección vamos a aprender acerca de las varias maneras en las que podemos generar este comportamiento iterativo y a usar cada una de esas maneras en ejercicios que nos ayudaran a poner en practica el entendimiento de estos conceptos.


## Range

    for i in range(1,11):
        print( i )
   
    """ 
    Resultado:
    1 2 3 4 5 6 7 8 9 10
    """

## For-each Loops

    numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    for x in numeros:
        print( x )

    """ 
    Resultado:
    1 2 3 4 5 6 7 8 9 10
    """


## While Loops

    i = 1
    while i <= 10:
        print( i )

