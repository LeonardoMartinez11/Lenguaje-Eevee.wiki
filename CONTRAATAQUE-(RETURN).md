La palabra clave contraataque en nuestro lenguaje Eevee se utiliza para devolver un valor de un método. Cuando se encuentra una instrucción contraataque dentro de un método, la ejecución del método se detiene y el valor especificado después de contraataque se devuelve al lugar donde se llamó al método.  esta palabra clave facilita la escritura de métodos que devuelven valores y permite controlar el flujo de ejecución del programa.

Ejemplo: 

master ditto Ejemcontraataque {

    master static roca suma(roca a, roca b) {

        roca resultado = a + b;

        contraataque resultado; // Devuelve la suma de a y b
}