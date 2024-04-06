El ciclo ENTEI en EEVEE se utiliza para ejecutar un bloque de código un número específico de veces. Es útil cuando sabes exactamente cuántas veces quieres repetir un bloque de código.

        roca limiteSuperior = 10;
        roca suma = 0;

        entei (roca i = 1; i <= limiteSuperior; i++) {
            slow (i % 2 == 0) {
                suma += i;
            }
        }

        mordisco("La suma de los números pares hasta " + limiteSuperior + " es: " + suma);