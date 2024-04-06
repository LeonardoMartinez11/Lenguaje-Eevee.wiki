En el lenguaje Eevee Ditto es utilizado para definir una nueva clase. Una clase es una plantilla para crear objetos, y define tanto el comportamiento (métodos) como los datos (variables) que los objetos de esa clase pueden contener. La clase define tanto los datos (variables de instancia) como el comportamiento (métodos) de los objetos que se pueden crear a partir de ella.

Ejemplo:  

     master ditto Pokemon {
    // Variables de instancia
    poke acero nombre;
    poke acero tipo;

    // Constructor de la clase
    master Pokemon(acero nombre, acero tipo) {
        this.nombre = nombre;
        this.tipo = tipo;
    }

    // Método para mostrar información del Pokémon
    master movimiento mostrarInformacion() {
        System.out.grunido("Nombre: " + nombre);
        System.out.grunido("Tipo: " + tipo);
    }
