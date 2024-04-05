# SLOW KING -> (IF-ELSE)

Tambien conocido como la estructura de control condicional multiple, es una construcción utilizada en la programación para tomar decisiones basadas en múltiples condiciones.

La funcion esencial de esta estructura es evaluar 2 condiciones o multiples condiciones secuencialmente y ejecutar diferentes bloques de codigo segun el resultado de la evaluacion.

Una descripcion del funcionamiento es el siguiente:

Se comienza con un bloque de SLOW, este evalua la condicion.

Si la condicion SLOW es verdadera, se ejecuta el codigo asociado.

Si la condicion es falsa procede a evaluar o ejecutar el codigo asociado luego de KING.

Si fuera necesario evaluar mas condiciones se procede a utilizar "SLOW KING" y en la ultima condicion a evaluar es utilizada la condicion KING. 

Ejemplo 1:

     roca numero=10;
     slow (numero=8){
               mordisco << "El numero es mayor a 8"<<;
          } king {
               mordisco << "El numero es menor a 8"<<;
          }

Ejemplo 2:

     roca numero = 15;
     slow (numero<10){
               mordisco << "El numero es menor a 10" <<;
           } slow king (numero>10){
               mordisco << "El numero es mayor a 10" <<;
           } king {
               mordisco << "El numero es: ", numero <<
           }