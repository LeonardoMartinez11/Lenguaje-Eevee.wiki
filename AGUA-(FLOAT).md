TIPO DE VARIABLE DECIMAL (AGUA) -> FLOAT

Es un tipo de dato primitivo que se utiliza para representar números de punto flotante de precisión simple en la memoria del ordenador. Un número de punto flotante es un tipo de dato numérico que puede representar valores decimales, incluidos aquellos que tienen una parte fraccionaria. 

Este tiene una precisión simple capaz de ocupar hasta 32 bits de memoria del dispositivo, esto quiere decir en pocas palabras que puede representar con mucha precisión al rededor de 7 dígitos decimales.

En este caso seleccionamos el tipo de agua, ya que los números decimales pueden llegar a "flotar" encima de los enteros.

Ejemplo:

     ditto EjemploAgua {
     movimiento principal() {
        $$ Declaración e inicialización de una variable tipo Agua (Float)
        agua numero = 3.14;
        
        $$ Imprimir el valor de la variable
        grunido("El valor de la variable 'numero' es: ", numero);
    }
    }

