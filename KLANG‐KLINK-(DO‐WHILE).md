
La estructura KLANG-KLINK en EEVEE también se utiliza para ejecutar un bloque de código repetidamente, pero a diferencia de KLINK, KLANG-KLINK garantiza que el bloque de código se ejecuta al menos una vez, antes de verificar la condición.

El funcionamiento de la estructura puede definirse asi:

- Se ejecuta el bloque de codigo dentro de KLANG.
- Luego de ejecutar el bloque se evalua la condicion especificada escrita luego de KLINK.
- Si la condicion se cumple, se ejecuta nuevamente el bloque de codigo dentro de KLANG y se repite el proceso.
- Si la condicion es falsa, la ejecucion del programa se pasa al siguiente bloque o como en el siguiente caso se detiene la ejecucion.

Ejemplo:

     ditto EjemploDoWhile {
    movimiento principal() {
        // Declaración de una variable
        roca contador = 1;

        // Uso de un bucle klang (do-while)
        klang {
            grunido("Iteración número: ", contador);
            contador++;
        } klink (contador <= 5);
     }
    }
