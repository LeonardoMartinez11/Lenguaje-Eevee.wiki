En el lenguaje Eevee nuestro modificador de acceso Ultra, permite que los miembros de una clase sean accesibles dentro del mismo paquete en el que se encuentran, pero no son accesibles fuera de ese paquete. Es útil cuando quieres restringir el acceso a ciertos miembros de una clase solo a otras clases dentro del mismo paquete, manteniendo una encapsulación adecuada y controlando el acceso a esos miembros, es decir permitiendo que solo sean utilizados dentro de la clase que se desee.

Ejemplo:

package mi_pockemon;

ditto luz {

    movimiento metodoultra() {

        System.out.mordisco("modificador de acceso por defecto.");
    }

