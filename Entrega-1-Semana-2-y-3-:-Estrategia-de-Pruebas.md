## # **OBJETIVO**
El objetivo de esta estrategia es cubrir el mayor porcentaje de escenarios posibles dentro de las pruebas para nuestra solución para TSDC el cual tendrá ajustes y mejoras a lo largo de los sprints pero como versión inicial contiene lo siguiente:

## Plan de Pruebas Solución

### **HABITICA: WEB**

**Características de la app: **
Responsiva
Nativa
hibrida
reactiva
Multidispsitivo

**Contexto de Uso**
Cual es la finalidad de estas pruebas, que voy a abarcar...
**Propuesta**
1. Pruebas Exploratorias 
2. Pruebas Progressive App que midan Rendimiento, visualizaciones, navegadores, cache y se van haciendo observaciones de resultados con Google LightHouse para ver su uso dentro de entorno mobile/web.
3. Pruebas E2E que revisen lo siguiente:
* Creación de Usuario existente - nuevo - fallido
* Creación de Avatar
* Creación y eliminación de hábito
* Cumplimiento de Habito
* Creación y eliminación de Diaria
* Cumplimiento de Diaria
* Creación y eliminación de Pendiente
* Cumplimiento de Pendiente
* Creación y eliminación de Recompensa
* Cumplimiento de Recompensa
Herramienta a usar E2E: CYPRESS
Herramienta a usar Progressive App: Chrome Web Server (Desarrollador) - Google LightHouse

**Presupuesto:** 


**Tiempo disponible para las pruebas**
* Duración Pruebas Exploratorias: 2 h
* Duración Pruebas Progressive Apps: 10 h
* Duración E2E: 25 h

**Cobertura o densidad de defectos**



### **CALENDULA: MOBILE**
**Características de la app: **
Responsiva
Nativa
hibrida
reactiva
Multidispsitivo
**Contexto de Uso**
Cual es la finalidad de estas pruebas, que voy a abarcar...
**Propuesta**
1. Pruebas Exploratorias en el dispositivo.
2. Pruebas Progressive App que midan Rendimiento, visualizaciones en dispositivos Android (S.O 9, 7, 6, 4), cache y se van haciendo observaciones de resultados con Google LightHouse para ver su uso dentro de entorno mobile/web.
Herramienta a usar Progressive App: Chrome Web Server (Desarrollador) - Google LightHouse.
3. Detención de posibles fallos en la configuración y desempeño de las pruebas mediante Protactor.js, esta misma herramienta se usará para pruebas E2E también.
4. Casos Funcionales a Probar
* Creación de botiquín a un paciente
* Creación de una pauta a un paciente
* Creación de notificaciones del paciente
* Vincular pauta a rutina de paciente
* Rechazo de la notificación por parte del paciente
* Escoger vista de paciente

**Presupuesto:** 


**Tiempo disponible para las pruebas**

* Duración Pruebas Exploratorias: 1 h
* Duración Pruebas Progressive Apps: 16 h
* E2E y Headless: 50 h

**Cobertura o densidad de defectos**



