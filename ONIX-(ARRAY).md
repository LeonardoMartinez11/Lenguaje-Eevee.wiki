(ONIX) -> ARRAY

Un array en nuestro lenguaje Eevee es una estructura de datos que permite almacenar una colección de elementos del mismo tipo bajo un mismo nombre.

Los elementos se encuentran ordenados en posiciones continuas de memoria, y cada elemento puede ser accedido a través de un índice.

Se utilizan para representar listas de elementos, matrices multidimensionales y para cualquier situación en la que se necesite almacenar una colección ordenada de datos del mismo tipo.

Seleccionamos a Onix para representar un arreglo ya que es muy similar al cuerpo de este, una cadena de rocas apiladas del mismo "tipo", además de que existen Onix de diferentes tamaños (tal y como el arreglo puede contener diferentes cantidades de elementos).

Ejemplo:

     ditto EjemploOnix {
    movimiento principal() {
        $$ Declaración e inicialización de un array tipo Onix (Array)
        onix[] numeros = {1, 2, 3, 4, 5};
        
        $$ Imprimir los elementos del array
        grunido("Los elementos del array 'numeros' son: ");
        
        $$ Utilizar el ciclo Entei (for) para iterar sobre el array
        entei(roca i = 0; i < tamaño(numeros); i+++) {
            grunido(numeros[i]);
        }
    }
     }
