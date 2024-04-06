En el lenguaje Eevee nuestro modificador de acceso Ultra, permite que los miembros de una clase sean accesibles dentro del mismo paquete en el que se encuentran, pero no son accesibles fuera de ese paquete. Es útil cuando quieres restringir el acceso a ciertos miembros de una clase solo a otras clases dentro del mismo paquete, manteniendo una encapsulación adecuada y controlando el acceso a esos miembros, es decir permitiendo que solo sean utilizados dentro de la clase que se desee.

Ejemplo:

      ultra ditto clasepredeterminada {
    // Declaración de una variable con modificador de acceso predeterminado
    ultra roca variablepredeterminada = 40;

    // Declaración de un método con modificador de acceso predeterminado
    ultra movimiento metodopredeterminado() {
        gruñido("¡Este es un método predeterminado!");
    }
    }

     ditto ejemplopredeterminado {
    movimiento principal() {
        // Acceso a miembros predeterminados desde otra clase del mismo paquete
        clasepredeterminada objeto = ecl clasepredeterminada();
        gruñido("El valor de la variable predeterminada es: ", objeto.variablepredeterminada);
        objeto.metodopredeterminado();
    }
    }

