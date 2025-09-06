# Restricciones y Objetivos de negocio de ABC

---

## Restricciones de Negocio

- **Presupuesto limitado:** El desarrollo debe ajustarse al presupuesto aprobado por la empresa.
- **Plazo máximo:** La implementación del sistema no puede superar los **6 meses**.
- **Cumplimiento normativo:** Debe cumplir con la **Ley de Protección de Datos Personales** y normas de seguridad locales.
- **Cobertura geográfica:** El sistema debe operar inicialmente solo en el país donde se ubica ABC, con posibilidad de expansión futura.
- **Capacidad de usuarios:** Soporta hasta **30,000 clientes activos** y  **100 operadores simultáneos**.
- **Soporte 24/7:** La empresa debe garantizar asistencia técnica y monitoreo continuo.

---

## Objetivos de Negocio

- **Mejorar la seguridad:** Reducir incidentes mediante monitoreo en tiempo real.
- **Atender emergencias rápidamente:** Garantizar tiempos de respuesta menores a **1 segundo** en casos críticos.
- **Optimizar la gestión:** Facilitar el control de dispositivos, operadores y ubicaciones.
- **Aumentar la satisfacción del cliente:** Brindar una interfaz intuitiva y notificaciones confiables.
- **Escalabilidad comercial:** Permitir el crecimiento del número de clientes y dispositivos sin afectar el rendimiento.
- **Analítica avanzada:** Generar reportes históricos para toma de decisiones y detección de patrones.

---

## Restricciones de Tecnología

- **Lenguaje:** Desarrollar el sistema usando **Python**.
- **Base de datos:** Usar **PostgreSQL** para almacenamiento de datos.
- **Servicios de mensajería:** Integración con Api´s o servicios similares para SMS y correo.
- **Plataforma web:** Debe ser **responsiva** y compatible con navegadores modernos.
- **Integración IoT:** Debe soportar sensores, botones de pánico y protocolos como **MQTT**.
- **API RESTful:** Todas las comunicaciones externas deben implementarse mediante API seguras.
- **Alta disponibilidad:** Infraestructura desplegada en la nube (AWS, Google Cloud, etc) con balanceo de carga y redundancia.
- **Seguridad obligatoria:** Uso de **HTTPS**, **cifrado de datos** y **autenticación basada en roles**, para evitar suplantaciones de identidad en cualquier sentido.
