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

Notese que la variable "i" no necesita ser declarada en ningun lugar previo a su utilización en el for loop. Esto es devido a que python nos permite declarar variables dinamicamente, esto significa que no necesitamos declarar variables antes de asignarles un valor o antes de hacer eso de ellas.

El nombre "i" de esta variable es algo que tu vas a poder ver en muchos otros lenguajes y por mucho programadores como un estandar para referirse al indice de un for loop. Bien prodria haber usado cualquier nombre o cualquier letra que esto no cambia la funcionalidad del loop. Es estandar usar "i" para referise a un indice y sefuir alfabeticamente con "j" , etc en el caso de que "i" ya este en uso.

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

## For-in Loops

En algunos lenguajes de programación lo que es un **"For in"** loop en Python se conoce como **"For each"** loop. La logica es la misma.

    numeros = [1,2,3,4,5,6,7,8,9,10]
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

    """ 
    Resultado:
    1 2 3 4 5 6 7 8 9 10
    """

Estas son algunas maneras tipicas y muy comunes en las que podemos utilizar loops. Python nos da la capasidad de utilizar algunas otras funciones dentro de un loop que hacen de este lenguaje muy poderoso y muy conveniente i facil de utilizar en muchas situaciones. 

## Enumerate

Hay ocaciones en las que iteramos por listas u otros objetos y necesitamos usar tanto el indice (posició) de un objeto como su valor. enumerate nos provee una manera sencilla de hacer esto. Es importante entender que los indices siempre van a ser base 0, osea que la primera posicion siempre va a ser 0.

    mi_lista = ["carro", "casa", "perro", "otro"]
    print("Imprimiendo Lista...")
    for indice, valor in enumerate(mi_lista):
        print( f"Indice: {indice} - Valor: {valor}"  )

    """ 
    Resultado:
    Imprimiendo Lista...
    Indice: 0 - Valor: carro
    Indice: 1 - Valor: casa
    Indice: 2 - Valor: perro
    Indice: 3 - Valor: otro
    """

## Reversed

La funcion reversed() revierte el orden de los valores en una listo u objeto.

    mi_lista = ["carro", "casa", "perro", "otro"]
    print("Imprimiendo Lista...")
    for indice, valor in enumerate( reversed(mi_lista) ):
        print( f"Indice: {indice} - Valor: {valor}"  )
    
    """ 
    Resultado:
    Imprimiendo Lista...
    Indice: 0 - Valor: otro
    Indice: 1 - Valor: perro
    Indice: 2 - Valor: casa
    Indice: 3 - Valor: carro
    """

## Pairs

Algunos objetos contienen estructuras dentro de ellas como un diccionario que puede tener un conjunto de valores en pares. No vamos a entrar a detalle en diccionarios en esta seccion pero es bueno saber que podemos accesar las diferentes propiedades de una clase compleja como un diccionario usando un for loop.

    pares = {"manzana":"rojo", "naranja":"naranja", "perro":3, 100:"casa"}
    print("Imprimiendo Lista...")
    for a, b in pares.items():
        print( f"A: {a} - B: {b}"  )
    
    """ 
    Resultado:
    Imprimiendo Lista...
    A: manzana - B: rojo
    A: naranja - B: naranja
    A: perro - B: 3
    A: 100 - B: casa
    """

## Sorted

Podemos ordernar listas antes de iterarlas. sorted() nos permite hacer esto.
    
    # Notese que esta lista no esta ordenada
    numeros = [10,9,8,7,4,3,2,1,5,6]
    for x in sorted(numeros):
        print( x )
    
    """ 
    Resultado:
    1 2 3 4 5 6 7 8 9 10
    """


Hay muchas mas maneras y formas en las que un for loop puede usarse en Python pero estas deberian de ayudarnos a entender el concepto de un for loop y a como usarlo. Cuando uno entiende este concepto es facil intuir muchas de las otras maneras en las que un loop puede usarse en este lenguaje de programación.