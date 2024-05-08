El bloque de código MAG-CARGO (TRY-CATH) se utiliza para manejar excepciones. El bloque MAG encierra el código que puede lanzar la excepción y el bloque CARGO encierra el código que maneja la excepción si esta llega a ocurrir.

   `master ditto Claseejemplo {`

  ` mag{`

  ` int r= 1;`

  ` }cargo(NUmberException e){ `

  `  gruñido("Error: no se puede usar el numero 1") `

  ` }`

  ` }`

 # SLUGMA (Finally)

Encierra el código que se ejecutará siempre, independientemente de si ocurre una excepción o no. Esto se utiliza comúnmente para liberar recursos u otras tareas de limpieza que deben realizarse, como cerrar archivos o conexiones a bases de datos.

   `master ditto Claseejemplo {`

  ` mag{`

  ` int r= 1;`

  ` }cargo(NUmberException e){ `

  `  grunido("Error: no se puede usar el numero 1") `

  ` }slugma{`
    `int b=2;`
    `int suma= r+b;`
    `grunido("la suma de "+r+" + "+b+" es igual a "+suma);`
   `}`
  ` }`

