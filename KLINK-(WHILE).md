La estructura KLINK en EEVEE es una estructura de control de bucle que repite un bloque de código mientras una condición dada es evaluada como verdadera. Se utiliza cuando no se conoce de antemano cuántas veces se debe repetir el bloque de código, sino que se repite mientras se cumpla una condición.

La descripcion del funcionamiento es el siguiente:

- Se inicia definiendo la variable y el valor con el que iniciara.
- Se utiliza KLINK para indicar que se iniciara el ciclo mientras que la condicion dentro del parentesis no se cumpla.
- Se muestra en consola el dato actual y se suma 1 mas.
- Mientras que la suma del CONTADOR no llegue a 10 no finalizara el bucle.

Ejemplo:

     ditto EjemploWhile {
    movimiento principal() {
        // Declaración de una variable
        roca contador = 1;

        // Uso de un bucle klink (while)
        klink (contador <= 5) { 
            grunido("El contador es: ", contador);
            contador++; 
        }
    }
    }
