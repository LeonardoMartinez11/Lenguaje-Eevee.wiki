THROH, es una palabra clave que se utiliza en la declaración de un método para indicar que el método puede lanzar una excepción de un tipo particular. Cuando un método utiliza throws, está indicando que el método podría producir un error de un tipo específico y que quien lo llame debe estar preparado para manejar esa excepción. 

`ditto Calculadora{`

 `dividir(numero1, numero2){`

  `slow(numero2 == 0){`

   `throh ecl Error("No se puede dividir por cero");`

  `}`

  `contraataque numero1/numero2;`

 `}`

`}`


`eter miCalculadora = ecl Calculadora();`


`mag{`

 `eter resultado = miCalculadora.dividir(10,0);`

 `grunido("El resultado de la division es:", resultado);`

`}cargo(error){`

 `grunido("error");`

`}`