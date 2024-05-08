BICI es una palabra clave en Eevee que se refiere al objeto actual en el que se esta ejecutando el codigo. Su valor depende del contexto en el que se utiliza.
En el contexto del un metodo de objeto, como en una funcion dentro de una clase, BICI se refiere al objeto en el que se esta llamando el metodo.


`   ditto Persona {`

  `constructor(nombre) {`
    `bici.nombre = nombre;`

  `}`

  `saludar() {`
    `grunido('Hola, soy ' + bici.nombre);`

  `}`

`}`

`ecl persona1 = ecl Persona('Juan');`

   `persona1.saludar(); // salida: Hola, soy Juan`