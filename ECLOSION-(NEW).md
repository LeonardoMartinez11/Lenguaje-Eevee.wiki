La palabra clave Eclosion en nuestro lenguaje Eevee se utiliza para crear una nueva instancia (objeto) de una clase. Cuando usas Eclosion, está solicitando al sistema que reserve memoria para un nuevo objeto basado en la definición de una clase y que inicialice ese objeto llamando al constructor de la clase para reservar memoria para este nuevo objeto y llamar al constructor y poder inicializar el objeto con un valor inicial.

Ejemplo: 

     ditto EjemploNew {
       movimiento principal() {
        // Creación de una nueva instancia de la clase Ditto utilizando ecl (new)
        ditto nuevoDitto = ecl Ditto();

        // Llamada a un método del nuevo objeto
        nuevoDitto.movimiento();
       }
     }

     ditto Ditto {
      movimiento movimiento() {
        grunido("¡Hola desde el método 'movimiento' de la clase Ditto!");
       }
     }

