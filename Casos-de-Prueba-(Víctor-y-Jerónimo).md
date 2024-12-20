## Código

```java
public static boolean esApto(Persona persona) { 

        if (!persona.esMayorEdad()) { 

            throw new IllegalArgumentException("No es mayor de edad"); 

        } 

        if (!persona.esEuropeo()) { 

            throw new IllegalArgumentException("No es europeo"); 

        } 

        if (!persona.puedeHacerDoctorado()) { 

            throw new IllegalArgumentException("No puede hacer doctorado"); 

        } 

        return true; 

   } 
```
## Conjunto de valores de prueba

![image](https://github.com/user-attachments/assets/da8b1ddf-f5e6-441f-897d-961b709c0cae)



## Decisión 1

![image](https://github.com/user-attachments/assets/48d3ae42-7612-4f13-8ea7-4551f081a4d0)

De los valores establecidos en los casos de prueba, seleccionamos dos para verificarlos. En este ejemplo, hemos optado por el 05/07/2000, que valida la decisión al tratarse de un usuario mayor de edad, y el 19/02/2015, que invalida la decisión al ser menor de edad. Una vez comprendido cómo funciona la cobertura de decisiones, aplicaremos el mismo procedimiento a las demás decisiones presentes en el código.

## Decisión 2 

![image](https://github.com/user-attachments/assets/e93728c8-fdbf-4b48-9988-059d87d25aae)

En esta segunda decisión, optamos por la nacionalidad española, la cual pertenece a la lista de países europeos y, por lo tanto, hace que la decisión resulte verdadera. Por otro lado, elegimos la nacionalidad estadounidense, que al no formar parte de la lista de países europeos provoca que la decisión sea falsa.

## Decisión 3

![image](https://github.com/user-attachments/assets/ff8b0e6e-7f53-4d4e-bc09-9283037dc0b4)

En esta tercera decisión, continuamos utilizando el enfoque descrito previamente. Hemos elegido un caso de prueba, como el máster, que valida la decisión, y otro caso de prueba, como la ESO, que invalida la decisión.
