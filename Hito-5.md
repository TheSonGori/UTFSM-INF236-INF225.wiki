Quality issues:

***
# Antes de los cambios
* Seguridad:

![image](https://github.com/TheSonGori/UTFSM-INF236-INF225/assets/93296455/57e732c9-5066-4cd5-8f78-b048004f7ae5)


Resumen de los problemas de seguridad detectados en el sistema. En esta sección se destaca la cantidad de problemas abiertos y su severidad. Los detalles son los siguientes:

Open Issues: Indica que hay 1 problema de seguridad abierto.
Severity Levels:

* 1H (High): Un problema de alta severidad.
* 0M (Medium): No hay problemas de severidad media.
* 0L (Low): No hay problemas de severidad baja.

Además, se muestra que no hay problemas de seguridad aceptados (Accepted Issues) actualmente.

![image](https://github.com/TheSonGori/UTFSM-INF236-INF225/assets/93296455/6c83281e-4bcd-4bf3-8021-9bf993ab5a30)

Aca se puede ver el error

* Fiabilidad:

![image](https://github.com/TheSonGori/UTFSM-INF236-INF225/assets/93296455/4ced331d-fc5e-4889-a809-720a35f08e8d)

En esta sección se destaca la cantidad de problemas abiertos y su severidad. Los detalles son los siguientes:

Open Issues: Indica que hay 441 problemas de fiabilidad abiertos.

Severity Levels:

* 2H (High): 2 problemas de alta severidad.
* 27M (Medium): 27 problemas de severidad media.
* 412L (Low): 412 problemas de severidad baja.

![image](https://github.com/TheSonGori/UTFSM-INF236-INF225/assets/93296455/66ff9c4b-0081-418b-931d-759740fca1e0)

Aca se puede ver un estracto de los errores.

***
# Después de los cambios
***
![image](https://github.com/TheSonGori/UTFSM-INF236-INF225/assets/93296455/13b7c99a-f692-4ca6-8aba-1c0a860ae305)

Aca se puede ver que los errores fueron corregidos tanto para la seccion de seguirada y fiabilidad

***
# Pruebas de Carga
***

**[Acceso directo a la carpeta LOADTEST](https://github.com/TheSonGori/UTFSM-INF236-INF225/tree/main/loadtests)**

![image](https://github.com/TheSonGori/UTFSM-INF236-INF225/assets/93296455/10ec3e71-138d-4a0a-8d0f-6721e99f85cf)

Al realizar pruebas de carga en los tres endpoints, se han observado errores que podrían deberse a la alta cantidad de solicitudes simultáneas. Es posible que el sistema no esté diseñado para manejar un volumen tan grande de usuarios en tan poco tiempo.

* Endpoint 1: 200 usuarios en 5 segundos
* Endpoint 2: 100 usuarios en 5 segundos
* Endpoint 3: 50 usuarios en 10 segundos

La alta tasa de solicitudes puede causar que el sistema alcance su capacidad máxima, provocando errores en la respuesta. Para mitigar este problema, sería recomendable considerar opciones como la optimización del manejo de conexiones, el escalado horizontal del servidor, la implementación de colas de mensajes para gestionar las solicitudes entrantes o la mejora de la infraestructura subyacente. Estas medidas pueden ayudar a distribuir mejor la carga y a asegurar que el sistema pueda atender de manera eficiente a un mayor número de usuarios simultáneos.

