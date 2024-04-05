La estructura de PIKACHU, se utiliza para tomar diferentes decisiones basadas en el valor de una expresion. Proporciona un codigo mas compacto y legible al manejar multiples casos a comparar. Es similar a la estructura de SLOW, SLOW KING. Pero es utilizable en diferentes casos en comparacion de SLOW KING ya que cada PIKA tiene un tratamiento diferente.

La desccipcion del funcionamiento seria:

- Se comienza definiendo el tipo de variable en este caso se le esta dando el valor de un numero entero a la variable OPCION.
- Continuamos definiendo la estructura de casos con PIKACHU y asignandole la variable que se va a regir.
- Definimos los casos con PIKA y el numero de casos dentro del cual se indica el valor que sera tomado en cuenta para el caso y ejecuta la funcion MORDISCO y termina con un RAYO, para evitar la ejecucion de otro PIKA si no fuera necesario.
- Al finalizar se termina con un RAYO, si el valor de la variable no estuviera definido dentro de los PIKA, para no generar un error en la ejecucion.

Ejemplo:

     roca opcion= 3;
     
     pikachu (opcion){
          pika 1:
                opcion=1;
                mordisco("Selecciona la opcion correcta");
                rayo;
          pika 2:
                opcion=2;
                mordisco("Selecciona la opcion correcta");
                rayo;
          pika 3:
                opcion=3;
                mordisco("Gracias por elegir correctamente");
                rayo;
          pika 4:
                opcion=4;
                mordisco("Selecciona la opcion correcta");
                rayo;
          pika 5:
                opcion=5;
                mordisco("Selecciona la opcion correcta");
                rayo;
          chispa:
                mordisco("Opcion no reconocida");
                rayo;

          }