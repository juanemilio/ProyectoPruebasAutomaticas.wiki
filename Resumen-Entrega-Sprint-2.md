## Estrategia de pruebas
[Estrategia](https://github.com/juanemilio/ProyectoPruebasAutomaticas/wiki/SP1-E3:-Estrategia-de-Pruebas)

## Descripción apps

### Caléndula: 
Aplicación móvil encargada de recordar al paciente y/o pacientes la toma de sus medicamentos previamente configurados a través de recordatorios o notificaciones o alarmas en el celular las cuales pueden repetirse de forma sistemática según lo defina el usuario. Aplica solo para dispositivos Android. 

### Habitica

Aplicación que permite la gestión de tareas a modo de vídeo juego, permitiendo al usuario alcanzar logros al mismo tiempo que cumple sus objetivos o metas propuestas en su vida cotidiana, está construida en JavaScript, usa base de dato MongoDB y se puede ejecutar de manera local en sistema en Linux, Windows o MacOS.

## Diseño herramienta

[Arquitectura](https://github.com/juanemilio/ProyectoPruebasAutomaticas/wiki/SP2-E2:-Arquitectura-de-Solución)

## Funcionalidades herramienta

[Caléndula Sprint 2](https://github.com/juanemilio/ProyectoPruebasAutomaticas/wiki/SP2-E1:-Ajustes-pruebas-exploratorias-y-arquitectura-Calendula)

**Pruebas Random**

Calendula: adb shell monkey -p es.usc.citius.servando.calendula -v 1000

[Habitica](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/Ramdon_Habitica.js)


**Resultado de pruebas Random**

[Calendula](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/Ramdon_Resultados_Calendula.txt)

[Habitica](https://github.com/juanemilio/ProyectoPruebasAutomaticas/blob/master/Ramdon_Resultados_Habitica.txt)

## Demo

[Caléndula BDT](https://github.com/juanemilio/ProyectoPruebasAutomaticas/tree/master/Calabash)

## Defectos encontrados

### Caléndula
Se corren 5 veces secuenciales la aplicación (Escenarios de Menú de Bienvenida y Creación de Usuario). en total son 14 pasos de los cuales 2 fallan por timeout, se amplia el tiempo y los pasos funcionan.

### Habitica

En esta app se detectaron varias pruebas Flaky, debido a que la aplicación cambia de manera aleatoria los nombres de los botones por sinónimos, con lo cual fue necesario ajustar los scripts para que mapearan por clases o ids de botones y otros componentes.
Otro caso detectado es que la carga de la pantalla inicial no siempre es rápida, alguna veces tarda mucho y otras el server no responde.