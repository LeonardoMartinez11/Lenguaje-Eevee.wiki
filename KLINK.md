La estructura KLINK en EEVEE es una estructura de control de bucle que repite un bloque de código mientras una condición dada es evaluada como verdadera. Se utiliza cuando no se conoce de antemano cuántas veces se debe repetir el bloque de código, sino que se repite mientras se cumpla una condición.


Ejemplo:

     agua contador = 1;

     klink (contador <= 5) {
            mordisco("Número: " + contador);
            contador++;
        }