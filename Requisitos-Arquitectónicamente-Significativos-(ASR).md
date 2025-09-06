# Requisitos Arquitectónicamente Significativos (ASR)

---

## 1. Rendimiento y Tiempo de Respuesta
- **Descripción:** El sistema debe procesar solicitudes y alertas en **tiempo real**.
- **Decisiones de arquitectura:**
  - Uso de **Spring Boot** para manejar concurrencia y peticiones rápidas.
  - Optimización de consultas en **PostgreSQL**.
  - Uso de **caché en memoria** para respuestas inmediatas.
- **Atributos relacionados:** Rendimiento, fiabilidad.

---

## 2. Seguridad y Protección de Datos
- **Descripción:** Los datos de usuarios, ubicaciones y alertas deben ser **confidenciales y seguros**.
- **Decisiones de arquitectura:**
  - Implementar **HTTPS** y cifrado de datos en tránsito y en reposo.
  - Autenticación y autorización basada en **roles**.
  - Auditorías y trazabilidad de operaciones.
- **Atributos relacionados:** Seguridad, fiabilidad.

---

## 3. Escalabilidad y Soporte IoT
- **Descripción:** El sistema debe crecer sin afectar el rendimiento y soportar múltiples dispositivos IoT.
- **Decisiones de arquitectura:**
  - Infraestructura en **AWS** con **balanceo de carga**.
  - Integración de dispositivos IoT mediante **API RESTful**.
  - Implementar **MQTT** para comunicación ligera y en tiempo real.
- **Atributos relacionados:** Escalabilidad, interoperabilidad, disponibilidad.

---

## 4. Alta Disponibilidad y Tolerancia a Fallos
- **Descripción:** El sistema debe estar disponible **24/7** y continuar funcionando incluso si un componente falla.
- **Decisiones de arquitectura:**
  - Arquitectura **distribuida** con redundancia de servidores.
  - Monitoreo continuo del sistema con alertas automáticas.
  - Backups automáticos de datos críticos.
- **Atributos relacionados:** Disponibilidad, fiabilidad.

---

## 5. Interoperabilidad con Dispositivos y Plataformas
- **Descripción:** La solución debe integrarse con sensores, botones de pánico y dispositivos móviles.
- **Decisiones de arquitectura:**
  - Exposición de **API RESTful** para apps móviles y paneles web.
  - Compatibilidad con protocolos estándar como **MQTT**.
  - Diseño modular para facilitar nuevas integraciones.
- **Atributos relacionados:** Interoperabilidad, mantenibilidad.

---

## 6. Usabilidad y Experiencia de Usuario
- **Descripción:** La plataforma debe ser fácil de usar para clientes, operadores y administradores.
- **Decisiones de arquitectura:**
  - Interfaz **web responsiva** y **aplicación móvil intuitiva**.
  - Acceso rápido a alertas, mapas y reportes.
  - Diseño centrado en el usuario (UX).
- **Atributos relacionados:** Usabilidad, rendimiento.

---

## 7. Mantenibilidad y Evolutividad
- **Descripción:** El sistema debe ser fácil de **actualizar, mejorar y depurar**.
- **Decisiones de arquitectura:**
  - Desarrollo basado en **microservicios** para desacoplar funcionalidades.
  - Documentación técnica clara y detallada.
  - Soporte para integración continua y despliegue automatizado (**CI/CD**).
- **Atributos relacionados:** Mantenibilidad, escalabilidad.
