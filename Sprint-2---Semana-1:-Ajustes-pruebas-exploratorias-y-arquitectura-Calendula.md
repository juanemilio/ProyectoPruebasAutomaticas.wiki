# Pruebas Exploratorias
Ajustes a la estrategia de las pruebas, complementando las pruebas exploratorias de la aplicación
* ## Casos de Uso:
* Descargar la aplicación desde play Store
* Instalar la aplicación (APK)
* ejecutar la aplicación por primera vez
* creación de paciente por defecto
* creación de botiquín de paciente por defecto
* creación de rutina de paciente por defecto
* creación de pauta de paciente por defecto
* quitar la ventana segura para captura de pantalla
* activar notificaciones 
* repetir notificaciones cada 15 mins y por dos horas hasta que la notificación tenga estado "Tomado"
* desinstalar la aplicación.

## Grafo de Exploración
![](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/Flujo%20Calendula.png)



## Modelo de Dominio
![](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/Calendula%20ER.png)


## Modelo Contextual
* Permite ajustar si puede o no capturar la pantalla mediante foto, se coloca como caso de uso
* no permite girado de pantalla, al menos no en pantallas samsung
* No permite borrado de paciente por defecto, sus rutinas y pautas si.
* permite configuración de bloqueado de pantalla por el tiempo que se le defina
* permite bloqueo mediante pin o huella
* configuración de repetición de avisos
* configuración de avisos insistentes (sonido fuerte sin parar hasta que se responda la notificación)


# Arquitectura
--Pendiente por definir aun.
Dentro de la estrategia de las pruebas tenemos lo siguiente:
* Por definir la URL de donde se obtienen las .APK
* Definir check de pruebas (oK o no OK)
* se mantiene los tiempos 8 horas semanales de dedicación

