La Arquitectura inicial propuesta es la siguiente:

![1era versión Arquitectura](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/TestApp-Arg2.png)

      
**Descripción:**

La aplicación contará con un modulo principal para gestión de registros de apps y estrategias y sus diferentes configuraciones, este modulo tendrá una lista de ejecuciones en curso las cuales serán leidas por dos Workers (Uno para Cypress y otro para ADB) los cuales tomarán de la lista las ejecuciones pendientes y las procesaran según los parámetros de las aplicación y de la estrategia (E2E y Random), mientras ejecutan lineas de comando los resulyados de estos se irán actualizando en las DB. 

Cada ejecución pasará por varios estados dentro de la lista: Espera, Ejecución, terminado, error. todos podrán ser vistos desde la interfaz principal del usuario.

Se plantea la construcción de un modulo que envíe correos electrónicos al usuario cada vez que una prueba finalice y anexe a este los resultados.