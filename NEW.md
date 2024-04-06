En el lenguaje Eevee **ecl | eclosión** se utiliza para asignar memoria dinámica en tiempo de ejecución para crear objetos o arreglos. Cuando se utiliza estás solicitando al sistema operativo que te proporcione un bloque de memoria del tamaño adecuado para almacenar el objeto que estás creando.

Ejemplo:

     Ditto MyClass {
     Master:
     MyClass() {
        cout << "Constructor llamado" << endl;
     }

     ~MyClass() {
        cout << "Destructor llamado" << endl;
     }
     };

    Roca main() {
    // Crear un objeto usando new
    
    MyClass* ptr = ecl MyClass();

    // Acceder a miembros o métodos del objeto

    // Liberar la memoria asignada
    delete ptr;

    return 0;
    }