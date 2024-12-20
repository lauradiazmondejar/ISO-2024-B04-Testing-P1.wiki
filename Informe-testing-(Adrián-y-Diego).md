A continuación, comentaremos los casos de prueba que hemos seleccionado así como la definición de los valores de prueba. También comentaremos la estrategia que hemos llevado a cabo para realizar el testing del problema número 1, así como los problemas encontrados y como hemos ido solucionándolos.

Una vez comentados estos aspectos pasaremos a comentar punto a punto lo mencionado anteriormente.

# 1. Casos de prueba seleccionados

Probaremos todas las combinaciones posibles para el método esApto, ya que es el que encapsula la lógica para determinar el producto financiero recomendado. Es por ello por lo que generaremos test para comprobar que el método se comporta como esperamos. También comprobaremos el caso en el que no existe ninguna recomendación posible para una instancia Cliente.

`metodo
public static boolean esApto(Persona persona){
	        if (!persona.esMayorEdad()) {
	            
	        }
	        if (!persona.esEuropeo()) {
	            
	        }
	        if (!persona.puedeHacerDoctorado()) {
	          
	        }
	        return true;
	   }`

# 2. Definición de los valores de prueba

# 3. Estrategia seguida

# 4. Problemas encontrados y soluciones