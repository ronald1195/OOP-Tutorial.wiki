Una de de las principales estructuras en cualquier lenguaje de programación son las estructuras de condición. Estas estructuras determinan la ruta a tomar en un plan de ejecución en una aplicación y nos permiten determinar ciertos comportamientos de nuestro código. 

Python nos permite avaluar las siguientes condiciones lógicas.

    Igualdad: a == b
    Desigualdad: a != b | <>
    Menor que: a < b
    Menor o igual que: a <= b
    Mayor que: a > b
    Mayor o igual que: a >= b


Python también nos permite el uso de algunos comandos especiales cuando comparamos estructuras o por ejemple cuando revisamos el contenido de una lista o una palabra (string).


    # Declara 2 strings
    fullstring = "StackAbuse"
    substring = "tack"

    # Revisa si substring esta en fullstring
    if substring in fullstring:
        print("Found!")
    else:
        print("Not found!")

Algunas otras palabras usadas para formar o representar una comparación lógica son:

    is
    is not
    and 
    or 
    in
   
Cada una de estas comparaciones puede usarse de manera única o en conjunto con las demás y se espera que evalúe una expresión de manera verdadera o Falsa. Estas expresiones nos permiten no solo evaluar valores numéricos pero nos permiten usarlas para comparar estructuras y tipos de variables de una manera sencilla. 

En los ejemplos previos podemos ver qué constantemente se esta comparando una variable a contra una variable b. No es necesario utilizar dos variables para utilizar alguna estructure condicional. Por ejemplo:

    # Declare a variable with no value
    my_variable = None

    # Checa si my_variable contiene algún valor
    if my_variable:
        print("my_variable has a value of {}".format(my_variable))

    else:
        print("my_variable has no value")


Este código esta usando una estructura condicional para saber si la variable que estamos usando "my_variable" tiene asignado algún valor a ella o no. Este concepto va a ser util en el futuro cuando empezamos a escribir nuestras propias estructuras y objetos. Claro que podríamos escribir algo diferente como por ejemplo:


    # Declare a variable with no value
    my_variable = None

    # Checa si my_variable contiene algún valor
    if my_variable is not None:
        print(f"my_variable has a value of {my_variable}")

    else:
        print("my_variable has no value")

Vamos a trabajar extensamente con estructuras condicionales a lo largo de este tutorial así que vamos a poder ver muchos casos diferentes y aprender a como usarlas en situaciones distintas. 


## Ejercicios

## Programa: Año Bisiesto