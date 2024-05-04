# Comentarioos ($$)
Los comentarios se tratan de partes del programa no ejecutables que sirven como apoyo para los desarrolladores.

ejemplo:


` roca contador_global = 0; $$ variable global `

`  movimiento incrementarcontadorglobal() { `

`  contador_global++; `

`  grunido("contador global incrementado a: ", contador_global);  `

`  } `

`  incrementarcontadorglobal(); $$ llamada a la función `
