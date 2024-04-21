# Objetivos y criterios de éxito del proyecto
## ➼ Desde la perspectiva del negocio
1. **Automatización precisa:** Desarrollar un programa automatizado que elimine en gran parte la necesidad de intervención manual del personal en la asignación de citas y gestión de recursos, asegurando exactitud y eficiencia del proceso.
2. **Agilidad en la asignación de citas:** Implementar un sistema que sea capaz de permitir a los pacientes asignar sus citas ágilmente, teniendo en cuenta los horarios de trabajo del personal medico y las disponibilidades de los equipos de imagenología.
3. **Interfaz de usuario intuitiva:** Diseñar una interfaz de usuario intuitiva y fácil de usar tanto para el personal administrativo como para los pacientes. Esto con el fin de garantizar una experiencia fluida y sin complicaciones en la gestión de citas y recursos.
4. **Cumplimiento de horarios:** Asegurar que el sistema facilite el cumplimiento de los horarios de trabajo del personal medico, permitiendo una programación eficiente de las citas y minimizando las esperas tanto para los pacientes como para el personal.
5. **Eficiencia del personal administrativo:** Mejorar la eficiencia y productividad del personal administrativo mediante la automatización de tareas repetitivas.
6. **Seguridad de la información:** Implementar medidas de seguridad de la información para proteger datos confidenciales de los pacientes y del servicio de imagenología.
7. **Transparencia y trazabilidad:** Garantizar la transparencia en la información del paciente, proporcionando a los usuarios la capacidad de rastrear el historial de citas, cambios y cancelaciones. 

# Actores relevantes
## ➼ Quienes interactúan con el sistema
### Jefe de Unidad Rx
Como su nombre lo indica, es el encargado principal de la supervisión y gestión del servicio de imagenología. Su responsabilidad es planificar, dirigir, coordinar y controlar el cumplimiento de las funciones de imagenología, incluida la programación, la gestión del flujo de trabajo y el mantenimiento de los equipos, para garantizar el buen funcionamiento del departamento. 

### Secretaria de Unidad Rx
Proporciona apoyo administrativo al **Jefe de Unidad Rx** y al equipo de imagenología. Sus tareas pueden incluir la gestión de citas, la atención al cliente, la organización de documentos y registros, entre otras actividades administrativas que contribuyan al funcionamiento eficiente del servicio de imagenología.

### Tecnólogo Médico Rx
Son responsables de la realización de exámenes de imagenología, como radiografías, bajo estándares de calidad y seguridad establecidos. Su trabajo implica operar equipos de radiología, preparar a los pacientes para los exámenes, asegurar la calidad de las imágenes obtenidas y colaborar con el personal médico en la interpretación de los resultados. Además, los **Tecnólogos Médicos Rx** son usuarios clave del nuevo sistema de gestión de citas y recursos.

### Médico Radiólogo Rx
Son los especialistas en la interpretación de imágenes medicas obtenidas a través de diferentes modalidades de imagenología (Resonancias, radiografías, tomografías, entre otros tipos de exámenes). Su función principal es diagnosticar y tratar diversas condiciones médicas utilizando rayos X, tomografía computarizada (TAC), resonancia magnética (MRI), medicina nuclear, tomografía por emisión de positrones (PET) o ultrasonido. Los **Médicos Radiólogos Rx** estaran colaborando con los **Tecnólogos Médicos Rx** para garantizar la calidad y precisión de las imágenes obtenida

### TENS Unidad Rx
Desempeña un papel crucial en el apoyo directo al personal de imagenología y en la atención a los pacientes durante los procedimientos. Sus responsabilidades son la preparación de los pacientes para los exámenes, la asistencia al personal técnico y médico durante la realización de los procedimientos, el bienestar de los pacientes. Además, el TENS puede apoyar en el proceso de obtención de horas por parte de los pacientes, generar una estadística diaria de los pacientes atendidos y el origen de la solicitud de los exámenes

# Diagrama de contexto
[![Diagrama-de-Contexto.jpg](https://i.postimg.cc/XYh7YLTh/Diagrama-de-Contexto.jpg)](https://postimg.cc/87RVyRkB)

# Modelo de dominio
[![Modelo-de-Dominio.png](https://i.postimg.cc/dV6wxyPW/Modelo-de-Dominio.png)](https://postimg.cc/4YYDKn3t)

# Proceso descrito por el cliente
El proceso descrito por el cliente corresponde a la modernización de los servicios en un centro de atención de salud metropolitano, en el sector de imagenología. El objetivo es mejorar la eficiencia de los procesos y la experiencia de los pacientes (también de los trabajadores) mediante una mejor gestión. 
Hay varios aspectos claves para cumplir este proceso:
- **Mejora en la obtención de horas:** Facilitar la reserva de citas para pacientes y la gestión de horarios del personal.
- **Servicios de imagenología:** Tener en cuenta que el horario de los exámenes no es el mismo y funcionan de manera independiente, por ejemplo rayos X es mucho mas rápido que resonancia magnética.
- **Horarios de atención:** El servicio de imagenología funciona con un horario de lunes a jueves desde las 8:00 am hasta las 5:00 pm, viernes de 8:00 am hasta las 4:00 pm. Aunque el horario de entrada es a las 8:00 am, la toma de exámenes comienza a las 8:30 am. El horario de colación para todos los profesionales es a las 13:00 pm hasta las 14:00 pm, retomando la toma de exámenes a las 14:15 pm.
- **Funciones de los profesionales:** Los roles incluyen jefe de unidad, secretaria, tecnólogos médicos, médicos radiólogos y TENS, cada uno con responsabilidades específicas.
- **Requisitos importantes:** 
  - Gestión adecuada de las citas y cancelaciones por parte de la secretaria y TENS.
  - Agendas separadas para cada equipo de imagenología.
  - Estadísticas diarias, semanales y mensuales sobre la cantidad de atenciones.
  - Posibilidad de gestionar citas, cambios, anulaciones y sobrecupos.
  - Pacientes pueden reservar citas a través de una plataforma en línea.
  - Registro y protección de datos personales de los pacientes.
  - Disponibilidad de personal y capacidad para programar vacaciones, licencias y permisos.
  - Envío de recordatorios de citas por SMS o correo electrónico.
  - Creación de cuentas de acceso para cada persona, con registro de acciones.

# HU de mayor prioridad (Nuevas HU)
Para nosotros, la HU con mayor prioridad es la HU 02 Notificaciones y Recordatorios de Citas, ya que complementa de manera significativa una HU anterior que ya habíamos implementado en el programa: la HU 03 Programación Eficiente para el Personal de Salud. Gracias a la integración de esta HU ahora, cada que ser reserve una hora, le llegara un correo al paciente informándole de su cita.

[![Prueba.gif](https://i.postimg.cc/qBmxMH8j/Prueba.gif)](https://postimg.cc/nMDD05SD)

# Explicación del porque cambiamos el framework
Para cumplir con los requisitos solicitados, era necesario utilizar una base de datos relacional, por lo que MongoDB no resultaba una opción sostenible. Además, preferimos trabajar con SQLite y Django para crear el servidor de backend, ya que tenemos más experiencia con estas tecnologías.