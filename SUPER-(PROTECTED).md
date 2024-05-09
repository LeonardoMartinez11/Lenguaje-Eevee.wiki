En el lenguaje Eevee **Super** es un modificador de acceso que se utiliza en la declaración de miembros de una clase. Este modificador indica que los miembros así marcados son accesibles dentro de la clase y también por las clases derivadas (subclases), pero no son accesibles desde fuera de la clase ni desde instancias de la clase.
Los datos y funciones miembro son accesibles dentro de la clase y también en las clases derivadas, permitiendo que las clases derivadas accedan a los miembros de la clase base para facilitar la herencia y la extensión del comportamiento.

Ejemplo:

     super ditto claseprotegida {
    $$ Declaración de una variable protegida
    super roca variableprotegida = 30;

    $$ Declaración de un método protegido
    super movimiento metodoprotegido() {
        grunido("¡Este es un método protegido!");
    }
    }

    ditto ejemploprotegido {
    movimiento principal() {
        $$ Acceso a miembros protegidos desde otra clase del mismo paquete
        claseprotegida objeto = ecl claseprotegida();
        grunido("El valor de la variable protegida es: ", objeto.variableprotegida);
        objeto.metodoprotegido();
    }
    }
