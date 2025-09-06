### Requerimientos Funcionales del Sistema de Monitoreo ABC

#### Gestión de Clientes y Ubicaciones
* **RF01**: El sistema debe permitir el **registro y administración de clientes** para el servicio de monitoreo.
* **RF02**: El sistema debe permitir a los clientes **crear y administrar las ubicaciones** que desean monitorear (ej. casa, oficina, casa de los padres).

---

#### Monitoreo y Control
* **RF03**: El sistema debe proveer **monitoreo en tiempo real** de la apertura y cierre de puertas y ventanas.
* **RF04**: El sistema debe permitir el **monitoreo de variables ambientales** como la temperatura, humedad, nivel de CO₂, y presencia de humo o gas.
* **RF05**: El sistema debe permitir el **monitoreo de signos vitales** en adultos mayores, como control de presión arterial, pulso y oxígeno.
* **RF06**: Los usuarios deben poder **definir reglas personalizadas** para el monitoreo de sus ubicaciones, con acciones específicas al detectar un evento (ej. enviar mensajes, notificar a familiares, alertar a servicios de emergencia).
* **RF07**: El sistema debe incluir una función de **botón de pánico**, disponible tanto de forma física como en la aplicación móvil, para alertar a los servicios de emergencia.

---

#### Acceso y Usabilidad
* **RF08**: El sistema debe ser accesible a través de una **aplicación móvil y una aplicación web**.
* **RF09**: La **consulta de ubicaciones monitoreadas**, eventos de las últimas 24 horas y reglas ejecutadas debe tomar un máximo de 2 segundos.
* **RF10**: El **ingreso de un usuario** al sistema debe tomar un máximo de 3 segundos.
* **RF11**: El sistema debe permitir la **generación de reportes de monitoreo** entre rangos de fechas, con un tiempo máximo de 3 segundos para su creación.

---

#### Central de Monitoreo
* **RF12**: La central de monitoreo debe **recibir y procesar una señal en menos de 2 segundos**.
* **RF13**: El sistema debe notificar a un operador de la central si una ubicación pierde contacto, y **mostrar la alarma en un mapa en menos de 1 segundo**.
* **RF14**: Un operador de la central debe poder **visualizar en un mapa el estado de las localizaciones** de clientes en sectores específicos de una ciudad, con un tiempo de carga máximo de 2 segundos.
* **RF15**: El sistema debe **registrar todas las actividades de los operadores** de la central para fines de auditoría.
* **RF16**: La central de monitoreo debe ser capaz de **soportar entre 20 y 100 operadores simultáneos**.

---

#### Analítica y Predicción
* **RF17**: El sistema debe permitir el **procesamiento de datos históricos** para analítica y predicción de incidentes.
* **RF18**: El sistema debe **generar automáticamente alertas** basadas en modelos predictivos.
* **RF19**: El sistema debe **ejecutar los modelos analíticos en menos de 4 segundos**.



