La palabra clave ETER  indica que el valor de la variable no puede cambiar una vez que se le ha asignado un valor inicial.


    ditto EjemploEter {
    movimiento principal() {
    $$ Declaración e inicialización de una variable tipo Eter(const)
    eter pi= 3.14159;
    
    $$ Imprimir el valor de la variable
    grunido("El valor de la variable 'numero' es: ", numero);
     }
    }

En este ejemplo, pi se declara como una constante con el valor de Pi (aproximadamente 3.14159). Una vez que se asigna este valor a pi, no se puede cambiar más adelante en el código. Si intentas reasignar un valor a pi, como en pi = 3;, se generará un error.