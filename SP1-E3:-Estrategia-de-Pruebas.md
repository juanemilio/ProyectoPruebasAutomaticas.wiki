## **OBJETIVO**
El objetivo de esta estrategia es cubrir el mayor porcentaje de escenarios posibles dentro de las pruebas para nuestra solución para TSDC.

## **DASHBOARD**

Colocar info de la das board acá


### **HABITICA: WEB**

**Características de la app:** Web

**Contexto de Uso**
Probar las principales funcionalidades de la aplicación y medir su desempeño.

**Propuesta**
1. Pruebas Exploratorias 

Las pruebas exploratorias sobre esta app se basaran en el CRUD de sus principales categorías: hábitos, tareas, pendientes y recompensas, siendo estas las acciones con mayor posibilidad de ser ejecutadas un mayor número de veces por los usuarios. También se dedicará una parte de pruebas a elementos de configuración y personalización

2. Pruebas Progressive App que midan Rendimiento, visualizaciones, navegadores, cache y se van haciendo observaciones de resultados con Google LightHouse para ver su uso dentro de entorno mobile/web.

3. Pruebas E2E

Las pruebas E2E se enfocaron sobre el CRUD de principales categorías: hábitos, tareas, pendientes y recompensas, se pudo probar la creación combinada con la edición y eliminación en un solo test, y por separado. 

3.1. Modo Normal
Realizar pruebas utilizando el navegador completo y todos los recursos tanto del cliente como del servidor para verificar problemas cuando el consumo es alto.

3.2. Modo HeadLesss
Realizar pruebas headless para optimizar recursos y tiempos de ejecución, permitiendo el enfoque directamente en la prueba y aumentar el número de repeticiones y pruebas simultaneas.

3.3. Listado inicial de pruebas E2E a realizar:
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

**Tiempo disponible para las pruebas**
* Duración Pruebas Exploratorias: 2 h
* Duración Pruebas Progressive Apps: 10 h
* Duración E2E: 25 h

**Cobertura o densidad de defectos**
La cobertura esperada es de 40% de pruebas automatizadas centrando el trabajo en sus principales requisitos funcionales.


### **CALENDULA: MOBILE**

**Características de la app:** Movil

**Contexto de Uso:** Pruebas Funcionales que permitan el conocimiento del funcionamiento de la herramienta y de su código fuente.
Entender la interacción de la herramienta en cuanto a la relación entre pacientes, medicamentos y periodos de tiempo en el cual se deben tomar éstos.

**Propuesta:**
1. Interacción de .apk de Caléndula usando
* BDT: Calabash

4. Casos Funcionales a Probar

* Pagina de Bienvenida
* Creación de Paciente no por defecto
* Creación de medicamento


**Presupuesto:** $10.000.000 inversión

**Tiempo disponible para las pruebas:** Tiempo de construcción de las pruebas de dedicación de 4 horas a la semana.

**Cobertura o densidad de defectos:** 
* Valores limite de versión de S.O: mínimo 4.0 máximo 7.0
* Dispositivos samsung y nexus
* Codificación en ingles únicamente para BDT