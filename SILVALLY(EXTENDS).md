La palabra clave SILVALLY, se utiliza en la programacion orientada a objetos para establecer la herencia entre clases. Con SILVALLY, una clase puede heredar propiedades y metodos de otra clase.

  ` $$ Se define la clase animal`

  ` ditto Animal {`

  ` string nombre=" ";`

  ` habla(){`

  ` grunido(bici.nombre + ' hace un sonido');`

  ` }`

  ` }`

  ` $$ Se define una clase que hereda de Animal llamada Gato`

  ` ditto Gato silvally Animal{`

  ` raza=" "; $$ Se describe la raza del gato`

  ` $$ Gato tambien tiene su propio metodo habla() el cual sobreescribe el de Animal`

  ` habla(){`

  `  grunido(bici.nombre + 'maulla');`

  ` }` 

  ` $$ Metodo adicional especifico de Gato`

  ` describe(){`

  ` grunido(bici.nombre + ' es un ' + bici.raza);`

  ` }`

  ` }`

  ` $$ se crea una instacioa de la clase Gato`

  ` ecl gato = ecl Gato('Chimuelo');`

  ` gato.raza='Ragdoll'; $$ se asigna la raza`

  ` gato.describe(); $$ salida: Chimuelo es un Ragdoll`

  ` gato.habla(); $$ salida: Chimuelo maulla`