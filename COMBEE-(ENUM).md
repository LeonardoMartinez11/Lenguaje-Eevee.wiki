  Combee -> Enum 

  Es una característica del lenguaje que se utiliza para definir un tipo enumerado, que es una lista de constantes con nombre. Estas constantes pueden ser 
  números enteros o enteros sin signo, y por defecto, comienzan desde 0 y se incrementan en uno para cada constante en la lista. Sin embargo, también 
  puedes especificar valores explícitos para cada constante si lo deseas.

  Proporciona un ámbito para las constantes y mejora la legibilidad y mantenibilidad del código. También se consideran tipos completos, lo que significa 
  que puedes declarar variables de tipo Combee directamente, sin la palabra clave Combee.

Ejemplo:

     Ditto EjemploCombee {
    $$ Definición de la enumeración Combee
    Combee DiaSemana {
        Enum Lunes,
        Enum Martes,
        Enum Miércoles,
        Enum Jueves,
        Enum Viernes,
        Enum Sábado,
        Enum Domingo
    }
    
         Movimiento principal() {
        $$ Uso de la enumeración Combee
        DiaSemana diaActual = DiaSemana.Lunes;
        
        $$ Imprimir el valor del día actual
        Gruñido("El día actual es: ", diaActual);
    }
        }
