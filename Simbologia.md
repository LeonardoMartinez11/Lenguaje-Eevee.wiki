# Comentarios ($$)
Los comentarios se tratan de partes del programa no ejecutables que sirven como apoyo para los desarrolladores.

ejemplo:


` roca contador_global = 0; $$ variable global `

`  movimiento incrementarcontadorglobal() { `

`  contador_global++; `

`  grunido("contador global incrementado a: ", contador_global);  `

`  } `

`  incrementarcontadorglobal(); $$ llamada a la función `


# Operadores

## Asignación (=,:= )
* Asignación simple ´=´

## Aritméticos (*, + ...)
* Suma ´+´
* Resta ´-´
* Multiplicación ´*´
* Division ´/´
* Modulo ´%´ (da los residuos de una división)
* Incremento ´+++´
* Decremento ´---´
* Potencia ‘^’

## Igualdad y relacionales (AND, OR. ==, <,> ...)
* Igualdad ´==´
* Desigualdad ´!=´
* mayor que ‘>’
* menor que ‘<
* mayor o igual ‘>=’’
* menor o igual ‘<=’
* AND (y) ‘&’, ‘&&’, ‘AND’  
* OR (o) ‘|’, ‘||’, ‘OR’

## Otros simbolos
* exclamacion: ¡!
* Punto: .
