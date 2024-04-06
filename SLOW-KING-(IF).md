# SLOW KING -> (IF-ELSE)

Tambien conocido como la estructura de control condicional multiple, es una construcción utilizada en la programación para tomar decisiones basadas en múltiples condiciones.

La funcion esencial de esta estructura es evaluar 2 condiciones o multiples condiciones secuencialmente y ejecutar diferentes bloques de codigo segun el resultado de la evaluacion.

Una descripcion del funcionamiento es el siguiente:

Se comienza con un bloque de SLOW, este evalua la condicion.

Si la condicion SLOW es verdadera, se ejecuta el codigo asociado.

Si la condicion es falsa procede a evaluar o ejecutar el codigo asociado luego de KING.

Si fuera necesario evaluar mas condiciones se procede a utilizar "SLOW KING" y en la ultima condicion a evaluar es utilizada la condicion KING. 

Ejemplo :

     Ditto EjemploIf {
    Movimiento principal() {
        // Declaración de variables
        Roca x = 10;
        Roca y = 20;

        // Uso de la estructura condicional Slow (if)
        Slow (x < y) {
            Grunido("x es menor que y");
        } king {
            Grunido("x no es menor que y");
        }
    }
    }
