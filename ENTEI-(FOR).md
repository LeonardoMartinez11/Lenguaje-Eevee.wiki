El ciclo ENTEI en EEVEE se utiliza para ejecutar un bloque de código un número específico de veces. Es útil cuando sabes exactamente cuántas veces quieres repetir un bloque de código.

El funcionamiento de este ciclo es el siguiente:

- Se inicializa la variable antes de entrar al ciclo ENTEI. Esta variable normalmente se usa como contador para rastrear el numero de iteraciones del ciclo.
- Se evalua la condicion antes de cada iteracion del ciclo, si es verdadera continua el ciclo, si falsa el ciclo termina.
- En cada iteracion se actualiza el valor de la variable de rastreo. Esto puede ser sumado o restado al valor inicial.
- Esto en cada iteracion el bloque de codigo se ejecuta hasta que termina el ciclo.

        roca limiteSuperior = 10;
        roca suma = 0;

        entei (roca i = 1; i <= limiteSuperior; i++) {
            slow (i % 2 == 0) {
                suma += i;
            }
        }

        mordisco("La suma de los números pares hasta "+limiteSuperior+"es: "+suma);