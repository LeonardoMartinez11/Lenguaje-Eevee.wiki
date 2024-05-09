En el lenguaje Eevee **Poke** es un modificador de acceso que se utiliza en la declaración de miembros de una clase. Este modificador indica que los miembros así marcados son accesibles únicamente dentro de la clase en la que se definen y no son accesibles desde fuera de la clase ni desde las clases derivadas.

Los datos y funciones miembro son privados a la clase en la que se definen, lo que significa que solo los métodos de esa clase pueden acceder y manipular esos miembros.

Ejemplo:

     poke ditto claseprivada {
    $$ Declaración de una variable privada
    poke roca variableprivada = 20;

    $$ Declaración de un método privado
    poke movimiento metodoprivado() {
        grunido("¡Este es un método privado!");
    }
    }

    ditto ejemploprivado {
    movimiento principal() {
        $$ No se puede acceder a miembros privados desde otra clase
        $$ claseprivada objeto = ecl claseprivada();
        $$ grunido("El valor de la variable privada es: ", objeto.variableprivada);
        $$ objeto.metodoprivado();
    }
    }
