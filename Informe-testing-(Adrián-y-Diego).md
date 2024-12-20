A continuación, comentaremos los casos de prueba que hemos seleccionado así como la definición de los valores de prueba. También comentaremos la estrategia que hemos llevado a cabo para realizar el testing del problema número 1, así como los problemas encontrados y como hemos ido solucionándolos.

Una vez comentados estos aspectos pasaremos a comentar punto a punto lo mencionado anteriormente.

# 1. Casos de prueba seleccionados

Probaremos todas las combinaciones posibles para el método esApto, ya que es el que encapsula la lógica para determinar el producto financiero recomendado. Es por ello por lo que generaremos test para comprobar que el método se comporta como esperamos. También comprobaremos el caso en el que no existe ninguna recomendación posible para una instancia Cliente.

![image](https://github.com/user-attachments/assets/4caf0f74-fcd6-4109-b8c0-8670f2f2019f)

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

# 4. Problemas encontrados y soluciones