La estructura de PIKACHU, se utiliza para tomar diferentes decisiones basadas en el valor de una expresion. Proporciona un codigo mas compacto y legible al manejar multiples casos a comparar. Es similar a la estructura de SLOW, SLOW KING. Pero es utilizable en diferentes casos en comparacion de SLOW KING ya que cada PIKA tiene un tratamiento diferente.

La desccipcion del funcionamiento seria:

- Se comienza definiendo el tipo de variable en este caso se le esta dando el valor de un numero entero a la variable OPCION.
- Continuamos definiendo la estructura de casos con PIKACHU y asignandole la variable que se va a regir.
- Definimos los casos con PIKA y el numero de casos dentro del cual se indica el valor que sera tomado en cuenta para el caso y ejecuta la funcion MORDISCO y termina con un RAYO, para evitar la ejecucion de otro PIKA si no fuera necesario.
- Al finalizar se termina con un RAYO, si el valor de la variable no estuviera definido dentro de los PIKA, para no generar un error en la ejecucion.


* pika: es un equivalente a case
* chu: es un equivalente a break
* chispa: es un equivalente a default
Ejemplo:

     Ditto EjemploSwitch {
    Movimiento principal() {
        $$ Declaración de una variable
        Fuego equipo = 'r';

        $$ Uso de la estructura de control Pikachu (switch)
        fuego equipo = 'r'
        Pikachu (equipo) {
            Pika 'r':  
                Grunido("El equipo es rojo");
                chu;
            Pika 'b': 
                Grunido("El equipo es azul");
                Chu;
            Pika 'g': 
                Grunido("El equipo es verde");
                Chu;
            Pika 'y': 
                Grunido("El equipo es amarillo");
                Chu;
            Chispa:
                Grunido("Equipo no reconocido");
        }
    }
    }
