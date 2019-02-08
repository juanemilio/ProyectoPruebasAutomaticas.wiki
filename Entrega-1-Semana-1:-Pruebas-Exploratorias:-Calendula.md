**Información del sistema:**  
Aplicación encargada de recordar al usuario cuando y cuantas pastillas o formulación con medica necesita para que no se le olvide. También trae plan de rutinas para ver este usuario su hábitos alimentarios.

**Requisitos del sistema mínimos:**
S.O: Android 4.1.3
Requisitos de Desarrollo (Android Studio)
Android SDK Tools and Android SDK Platform-tools
Android SDK Build-Tools 27.0.3.
Android 8.1 (API Level 27) SDK Platform.
Version actual: 2.5.11 a Nov 2018 según Google Play

**¿Como se usa?:**
Crea alarmas en el celular para cada una de las comidas cuando se crean y se modifican
en el botiquín se crean los medicamentos a tomar
las pautas permiten saber elementos fuera de la rutina, del horario de comidas o en tiempos de descanso esto con el fin de determinar la toma de medicina o suplementos
consulta Base de datos descargada al dispositivo del listado de medicamentos disponible.
las pautas pueden asociarse a periodos de tiempo fuera de las 3 comidas diarias, son momentos en los cuales se debe tomar el medicamento.
al crear las pautas debe indicarse el periodo de repetición por ejemplo se debe tomar 21 días y se descansa de tomar por 7 días, por ejemplo para los anticonceptivos.
el recetario de medicamentos es para 1 o varios usuarios sobre los cuales se puede configurar en la app
Pueden ordenarse los medicamentos adicionados al botiquín (Donde se almacenan las medicinas a tomar por el usuario o paciente)

**¿Cual es la finalidad?:**
Recordar al usuario de la aplicación a que hora debe tomar su medicamento, en que comida debe hacerlo y por cuantos días para que no se le olvide, sobre todo para medicinas que requieren esa clase de seguimiento

**Fortalezas:**
Le ayuda a recordar al paciente la Toma de medicamentos sobre todo aquellos que requieren horas y momentos exactos en su dosis, le sirve a personas del área de la salud como a enfermeros a no olvidar la medicación de sus pacientes.

**Debilidades:**
Actualización de Base de Datos es lenta y solo aprobados por entidades de sanidad españolas.
Se puede combinar con otras actividades para que tenga como un análisis completo de la salud del paciente.
Genera actualizaciones por todas las pautas y puede llegar a ser algo incomodo para el usuario de la app.

**Elementos futuros dentro de las pruebas:**
Decarga de BD para consulta de medicamentos, puede ocupar espacio en el dispositivo.
Debe revisarse los bloqueos con huella dactilar y pin.
Bloqueo de toma de captura de pantallas-> Pruebas seguridad.
Se esta presentando fallo en la parte superior en el botón de actualización del horario, se demora de 6 a 8 seg en cargar los horarios del día y posteriores.
Para que me muestra el horario de toma de medicamentos del día de ayer??
Pruebas en las versiones 4+ hasta la versión de Android actual y ver su comportamiento.
muestra comportamiento anómalo la actualización de la base de Datos de medicamentos.