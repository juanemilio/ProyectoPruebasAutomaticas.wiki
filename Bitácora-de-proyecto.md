## **Semana 1**

* Definición de herramientas Caléndula y Omninotes para móviles
* no se había definido aplicación web aun
* se efectúan pruebas exploratorias de cada una. sin integrante #3

## **Semana 2**

* Definición de herramientas web Habitica y definiciones generales de arquitectura usando ambas aplicaciones dentro de una mismo escenario de prueba.
* test e2e de habitica

## **Semana 3**

* Se separan diseños por aplicación para las pruebas (se dejan finalmente habitica y Calendula)
* Profundización de estrategia de pruebas
* Exploratorias de habitica
* continuación test e2e habitica
* Diseño de Caléndula con dudas de uso de base de datos on premise aparte de las del dispositivo para pruebas de componentes

## **Semana 4**
* Sigue definiéndose cual va a ser la arquitectura, se empieza tarde a efectuar estas definiciones
* Fallos de la aplicación calendula en android studio y esta quitando mucho tiempo
* Profundización en pruebas exploratorias en Calendula

## **Semana 5**
* Se trabaja en la definición de una arquitectura que se ajuste a las necesidades del proyecto

## **Semana 6**
* Se cambia el diagrama de arquitectura
* Se crea la primera versión de apliación con capacidad de registro de app y estrategias (carga de script)
* Se implementa la ejecución de pruebas E2E, Random, las E2E se ejecutan con Cypress para una aplicación web y las Random se ejecutan tanto en Cypress como en ADB.
* Se desarrolla la funcionalidad de cambio de estados de las pruebas y la visualización de los resultados arrojados por los frameworks tras finalizar las pruebas.

## **Semana 7**
* Tras varios intentos fallidos de puesta en marcha e2e testing para Caléndula con Cypress, webdriver y protector. Se opta por empezar a usar BDD desde las pruebas de mobile desde el despliegue del .apk. dado que el proyecto en Android studio no corre para poder crear los test dentro del proyecto. Esta es principal inquietud para la sesión web.
* se incluye muestra en video de prueba .apk para e2e
* Monkey test no se tiene certeza si es posible usarlas desde Otra aplicación aparte de las usada en el taller (UI/Application Exerciser Monkey).