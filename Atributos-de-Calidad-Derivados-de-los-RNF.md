# Atributos de Calidad Derivados de los RNF

---

## 1. Rendimiento
- **Definición:** El sistema debe responder rápido ante solicitudes y eventos críticos.
- **Requisitos clave:**
  - Tiempo de respuesta ≤ **2 segundos** para consultas y mapas.
  - Enviar alertas en ≤ **1 segundo** en casos de emergencia.
  - Procesar simultáneamente **30,000 clientes** y **100 operadores**.

---

## 2. Seguridad
- **Definición:** Proteger datos, accesos y comunicaciones.
- **Requisitos clave:**
  - Uso obligatorio de **HTTPS** y cifrado de datos.
  - Autenticación y autorización basada en **roles**.
  - Protección contra intentos de acceso no autorizado.

---

## 3. Escalabilidad
- **Definición:** Capacidad del sistema para crecer sin perder rendimiento.
- **Requisitos clave:**
  - Soporte para **nuevos sensores, dispositivos y ubicaciones**.
  - Posibilidad de integrar más clientes y operadores sin cambios radicales.
  - Infraestructura adaptable en **AWS** con balanceo de carga.

---

## 4. Disponibilidad
- **Definición:** Garantizar que el sistema esté **activo y funcionando** todo el tiempo.
- **Requisitos clave:**
  - Disponibilidad **24/7** con monitoreo continuo.
  - Mecanismos de respaldo y redundancia.
  - Tolerancia a fallos para evitar caídas del servicio.

---

## 5. Fiabilidad
- **Definición:** El sistema debe ser **estable y consistente** en su funcionamiento.
- **Requisitos clave:**
  - Alertas y datos en tiempo real, **sin retrasos ni duplicaciones**.
  - Recuperación rápida ante fallas de red o caída de sensores.
  - Validación de integridad de la información recibida.

---

## 6. Interoperabilidad
- **Definición:** Integrarse con diferentes tecnologías y plataformas.
- **Requisitos clave:**
  - Soporte para **IoT, sensores, botones de pánico** y dispositivos móviles.
  - Comunicación mediante **API RESTful**.
  - Compatibilidad con el protocolo **MQTT** para transmisión en tiempo real.

---

## 7. Usabilidad
- **Definición:** El sistema debe ser fácil de usar para clientes, operadores y administradores.
- **Requisitos clave:**
  - Interfaces intuitivas y **diseño responsivo**.
  - Acceso rápido a reportes, alertas y mapas.
  - Capacitación mínima para nuevos usuarios.

---

## 8. Mantenibilidad
- **Definición:** El sistema debe ser fácil de **actualizar, mejorar y corregir**.
- **Requisitos clave:**
  - Código modular y documentado.
  - Soporte para integración continua.
  - Logs y reportes para detectar fallos rápidamente.
