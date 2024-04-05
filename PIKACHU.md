La estructura de PIKACHU, se utiliza para tomar diferentes decisiones basadas en el valor de una expresion. Proporciona un codigo mas compacto y legible al manejar multiples casos a comparar. Es similar a la estructura de SLOW, SLOW KING. Pero es utilizable en diferentes casos en comparacion de SLOW KING ya que cada PIKA tiene un tratamiento diferente.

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
          }