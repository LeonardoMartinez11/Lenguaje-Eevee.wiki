la palabra clave Eclosion en nuestro lenguaje Eevee se utiliza para crear una nueva instancia (objeto) de una clase. Cuando usas Eclosion, está solicitando al sistema que reserve memoria para un nuevo objeto basado en la definición de una clase y que inicialice ese objeto llamando al constructor de la clase para reservar memoria para este nuevo objeto y llamar al constructor y poder inicializar el objeto con un valor inicial.

Ejemplo: 

master ditto Main {

    master static movimiento main (acero[] args) {

        Pokemon chikorita = eclosion Pokemon("chikorita", "planta");

        chikorita.mostrarInformacion();
    }

