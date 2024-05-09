 En el programa Eevee **Master ** es un modificador de acceso que se utiliza en la declaración de miembros de una clase. Este modificador indica que los 
 miembros así marcados son accesibles desde cualquier parte del programa, incluidas las instancias de la clase y las clases derivadas.

 Los miembros públicos de una clase son aquellos que están destinados a ser utilizados por código externo a la clase, como funciones miembro para 
 interactuar con los objetos de la clase o para proporcionar funcionalidades específicas.

Ejemplo:

     master ditto ClasePublica {
    $$ Declaración de una variable pública
    master roca variablePublica = 10;

    $$ Declaración de un método público
    master movimiento metodoPublico() {
        grunido("¡Este es un método público!");
    }
     }
     ditto EjemploPublico {
    movimiento principal() {
        $$ Acceso a la variable y al método públicos desde otra clase
        ClasePublica objeto = ecl ClasePublica();
        grunido("El valor de la variable pública es: ", objeto.variablePublica);
        objeto.metodoPublico();
    }
    }
