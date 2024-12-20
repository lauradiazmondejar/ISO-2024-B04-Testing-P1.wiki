A continuación, comentaremos los casos de prueba que hemos seleccionado así como la definición de los valores de prueba. También comentaremos la estrategia que hemos llevado a cabo para realizar el testing del problema número 1, así como los problemas encontrados y como hemos ido solucionándolos.

Una vez comentados estos aspectos pasaremos a comentar punto a punto lo mencionado anteriormente.

# 1. Casos de prueba seleccionados

Probaremos todas las combinaciones posibles para el método esApto, ya que es el que encapsula la lógica para determinar el producto financiero recomendado. Es por ello por lo que generaremos test para comprobar que el método se comporta como esperamos. También comprobaremos el caso en el que no existe ninguna recomendación posible para una instancia Cliente.

 ```   
           public static boolean esApto(Persona persona){
	        if (!persona.esMayorEdad()) {
	            
	        }
	        if (!persona.esEuropeo()) {
	            
	        }
	        if (!persona.puedeHacerDoctorado()) {
	          
	        }
	        return true;
	   }
```
# 2. Definición de los valores de prueba

Para poder realizar los test hemos de definir una serie de instancias de la clase Persona con las combinaciones mínimas para cumplir la cobertura de condiciones/decisiones. Es por ello que hemos definido los siguientes valores de prueba. (Aquí se definen los objetos de prueba con valores que no deberían influir en las decisiones, pero son necesarios para la correcta instanciación de los objetos, por ejemplo la variable trabaja en la primera decisión).

## Decisión 1

| A           | Decisión |
|-------------|----------|
| 05/07/2000  | TRUE     |
| 19/02/2015  | FALSE    |

## Decisión 2

| A            | Decisión |
|--------------|----------|
| Española     | TRUE     |
| Estadounidense | FALSE  |

## Decisión 3 

| A      | Decisión |
|--------|----------|
| Máster | TRUE     |
| Eso    | FALSE    |

# 3. Estrategia seguida

Para validar el correcto funcionamiento de las decisiones en el método Principal.esApto, se ha implementado un conjunto de tests que cubren los diferentes escenarios posibles. Estos tests evalúan las decisiones principales sobre si una persona es apta, considerando criterios como la mayoría de edad, nacionalidad europea, y nivel de titulación.

Cada prueba utiliza métodos de aserción (assertTrue, assertFalse, assertEquals, assertNotEquals) para verificar que los resultados esperados coincidan con los obtenidos en base a las reglas definidas en el código.

Ejemplo de test para una decisión

Aquí está un ejemplo de test para evaluar una decisión basada en los criterios de aptitud:

``` java

public void testPrincipal1Decision() {
    assertEquals(true, Principal.esApto(aDecision1));
    assertNotEquals("Resultado de esApto: true", Principal.esApto(bDecision1));
} 

Cobertura de los tests
Se implementaron los siguientes tests para cubrir las principales decisiones y verificar comportamientos específicos:

Test para mayoría de edad

@Test
  public void testEsMayorEdad() {
    assertTrue(personaValida.esMayorEdad()); // Persona mayor de edad
    assertFalse(personaMenorEdad.esMayorEdad()); // Persona menor de edad
}

Test para nacionalidad europea

@Test
public void testEsEuropeo() {
    assertTrue(personaValida.esEuropeo()); // Persona con nacionalidad europea
    assertFalse(personaNoEuropea.esEuropeo()); // Persona sin nacionalidad europea
}

Test para titulación válida

@Test
public void testPuedeHacerDoctoradoValido() {
    assertEquals(true, personaValida.puedeHacerDoctorado()); // Persona con titulaciones necesarias
}

Test para titulación insuficiente

@Test
public void testPuedeHacerDoctoradoSinTitulacion() {
    assertEquals(false, personaSinTitulacion.puedeHacerDoctorado()); // Persona sin titulaciones necesarias
}

Test completo de aptitud

@Test
public void testEsAptoCasoValido() {
    assertEquals(true, Principal.esApto(personaValida)); // Persona cumple todos los requisitos
}
```
## 4. Problemas encontrados y soluciones