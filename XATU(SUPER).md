XATU, es una palabra clave que se utiliza para acceder a los miembros de la clase padre en una subclase. Se puede utilizar en 2 contextos:

1. **Invocar al constructor de la Clase Padre:** cuando se crea un instancia de una subclase, es posible llamar al constructor de la clase padre utilizando xatu(). Esto se hace en el constructor de la subclase y debe ser la primera linea en el codigo de dicho constructor:

   ` master ditto SubClase silvally ClasePadre{`

    `master SubClase(){`

     `xatu(); $$ Llamada al constructor de la clase padre`

     `$$ Otro código de inicialización de la subclase`

     `}`

    `}`

2. **Referencia a Métodos o Variables de la clase Padre:** xatu también se puede utilizar para referenciar métodos o variables de la clase padre en la subclase. Esto es útil cuando una subclase define un método con el mismo nombre que un método en la clase padre y se desea acceder al método en la clase padre.


   ` master ditto SubClase silvally ClasePadre{`

    `master movimiento miMetodo(){`

     `xatu.miMetodo(); $$ Llamada al método de la clase padre`

     `$$ Otro código de inicialización de la subclase`

     `}`

    `}`
