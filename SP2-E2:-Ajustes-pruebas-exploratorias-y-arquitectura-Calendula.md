## Casos de Uso
Dentro de las revisiones y de las ejecuciones (al menos de la apertura de la app) no se hace necesario descargar desde play store ni instalarla ya que por defecto al desplegar .apk desde emulador arranca son la aserción que la app esta abierta. Los casos se mantienen así no los haya terminado. se empiezan a hacer usando los features

## Grafo de Exploración
El mostrado es un caso feliz pero estoy en investigación ya que el mostrado en la anterior sesión presencial se puede obtener desde Android Studio.

## Modelo de dominio
Para esta semana sin cambios


## Pruebas BDD
Dado lo que mencioné en la bitácora, no encontré forma de relacionar pruebas e2e para móviles y con la mas cercana (webdriver.io y protactor), se tienen ciertas configuraciones que se deben colocar en los wdio.config que aun no me queda claro, por ende se opta por arrancar e2e mediante escenarios como lo muestro a continuación:
![](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/BDD1-Calabash-Calendula.png)
Obviamente faltan por terminar los pasos hasta cerrar la app (e2e). ya entiendo los pasos y las variables obtenidas de .apk y se guardan y configuran en calabash-step.rb

El video se puede descargar aca: [Video](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/2019-03-03-Calabash2.mov)

## Arquitectura
Ver pagina arquitectura de la solución


