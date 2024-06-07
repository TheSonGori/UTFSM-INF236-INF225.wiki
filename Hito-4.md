# Evaluación de Arquitectura
## Video H4: https://youtu.be/hRMmGDoE9KY
## Identificar y Explicación de 3 concerns
### Gestión de Horarios y Agendamiento de Citas
- **Concern:** Algunos trabajadores como lo son la secretaria y los TENS necesitan agendar horas de manera correcta, gestionar cambios, anular citas, y generar sobrecupos si es necesario. En el caso de los pacientes solo necesitan agendar horas de manera correcta.
- **Impacto en la Arquitectura:** Se requiere una solución de software que permita una gestión flexible y dinámica de los horarios y citas. Se necesitan funcionalidades para crear, modificar, y cancelar citas, así como manejar sobrecupos.
- **Impacto en Atributos de Calidad:** Usabilidad y Flexibilidad. La solución debe ser fácil de usar por el personal administrativo y los pacientes, y adaptable a cambios.

### Seguridad y Privacidad de los Datos de los pacientes
- **Concern:** Tener la capacidad de resguardar los datos de pacientes y del servicio de manera confiable (información sensible como nombre, RUT, fecha de nacimiento, alergias, diagnóstico, etc).
- **Impacto en la Arquitectura:** Se requiere una capa de persistencia de datos robusta, con mecanismos de respaldo, replicación, recuperación ante fallas y un registro de auditoria.
- **Impacto en Atributos de Calidad:** Seguridad, Privacidad y Confiabilidad. La arquitectura debe garantizar que los datos estén protegidos contra accesos no autorizados y que se cumplan con las normativas de privacidad de datos.

### Disponibilidad y Fiabilidad del Sistema
- **Concern:** El sistema debe estar disponible durante las horas de operación del centro y debe ser fiable para evitar interrupciones en el servicio.
- **Impacto en la Arquitectura:** Implementación de soluciones de alta disponibilidad y tolerancia a fallos, como la replicación de servidores y el balanceo de carga.
- **Impacto en Atributos de Calidad:** Rendimiento, Disponibilidad y Fiabilidad. La solución debe ser robusta y estar diseñada para minimizar el tiempo de inactividad y los errores.

## Análisis de diseño
### Gestión de Horarios y Agendamiento de Citas
- **Diseño Actual:** Utilización de un sistema de gestión de citas que permite a los trabajadores con esa facultad agendar, modificar, y cancelar citas. En el caso de los pacientes agendar y cancelar citas como corresponde.
- **Adecuación:** El diseño debe incluir una interfaz intuitiva para los usuarios, y un backend que permita la gestión de sobrecupos y la actualización dinámica de los horarios.
- **Recomendaciones de Cambio:** Implementar una API para la gestión de citas que permita integraciones futuras con otros sistemas, y utilizar un sistema de notificaciones para avisar a los pacientes y al personal sobre cambios en las citas.

### Seguridad y Privacidad de los Datos de los pacientes
- **Diseño Actual:** Implementación de autenticación y registro de acciones de los usuarios.
- **Adecuación:** Asegurar que los datos estén cifrados tanto en tránsito como en reposo. Implementar un control de acceso basado en roles (RBAC) para asegurar que solo el personal autorizado tenga acceso a información sensible.
- **Recomendaciones de Cambio:** Añadir auditorías regulares de seguridad y actualizaciones de software para proteger contra nuevas vulnerabilidades. Integrar sistemas de monitoreo para detectar y responder a posibles brechas de seguridad

### Disponibilidad y Fiabilidad del Sistema
- **Diseño Actual:** Servidores dedicados con backups regulares.
- **Adecuación:** El diseño debe incluir redundancia de servidores y balanceo de carga para asegurar la disponibilidad continua del sistema.
- **Recomendaciones de Cambio:** Implementar soluciones de nube para mejorar la escalabilidad y la redundancia. Utilizar servicios de monitoreo y alertas para identificar problemas antes de que afecten a los usuarios.

## Identificar trade-offs necesarios en la solución y potenciales riesgos asociados
### Trade-off entre Seguridad y Usabilidad
Implementar medidas de seguridad robustas puede hacer que el sistema sea menos intuitivo y más difícil de usar para el personal administrativo. Es crucial encontrar un equilibrio entre la seguridad y la usabilidad para asegurar que el sistema sea seguro sin sacrificar la eficiencia operativa
- **Riesgo:** Si las medidas de seguridad son demasiado estrictas, los usuarios podrían encontrar formas de eludirlas, comprometiendo la seguridad del sistema.

### Trade-off entre Flexibilidad y Complejidad del Sistema
Un sistema muy flexible y adaptable puede ser más complejo de desarrollar y mantener.
- **Riesgo:** La complejidad adicional puede introducir más puntos de fallo y aumentar el costo de mantenimiento del sistema.

### Trade-off entre Alta Disponibilidad y Costos
Implementar soluciones de alta disponibilidad, como servidores redundantes y balanceo de carga, puede aumentar significativamente los costos operativos.
- **Riesgo:** Si no se gestiona adecuadamente, el aumento de costos podría hacer que el proyecto sea financieramente inviable.

# Iteración de HU's
En las pruebas realizadas con unittest presentamos un error, ya que, una vista permitia un metodo incorrecto, esto se solucionó y ahora solo permite consultas del tipo GET 