# Vistas de Arquitectura del Sistema ABC

---

## 1. Vista de Contexto

La **Vista de Contexto** describe las interacciones entre el sistema **ABC**, los usuarios, los dispositivos IoT, las aplicaciones y los servicios externos.  

### Actores Principales:
- **Clientes:** Administran ubicaciones, reciben alertas y consultan reportes.
- **Operadores:** Monitorean ubicaciones, gestionan alertas y supervisan eventos.
- **Administradores:** Configuran reglas, gestionan usuarios, operadores y dispositivos.
- **Dispositivos IoT:** Sensores, botones de pánico, detectores de humo, temperatura, humedad, etc.
- **Autoridades externas:** Policía, bomberos y servicios médicos reciben alertas automáticas.
- **Aplicaciones móviles y web:** Interfaces para interacción con el sistema.
- **Base de datos:** Almacena reglas, ubicaciones, eventos y reportes históricos.

### Diagrama Funcional

```plaintext

+-------------------+      +---------------------------------+
|     Clientes      |----->| 1. Gestión de Ubicaciones       |
+-------------------+      +---------------------------------+
        |                  |                                 |
        +----------------->| 2. Monitoreo y Visualización de |
        |                  |    Datos                        |
        +----------------->+---------------------------------+
        |                  |                                 |
        +----------------->| 3. Detección y Gestión de       |
        |                  |    Alertas                      |
        +----------------->+---------------------------------+
        |                  |                                 |
        +----------------->| 6. Generación de Reportes       |
                           +---------------------------------+
+-------------------+
|    Operadores     |----->| 2. Monitoreo y Visualización de |
+-------------------+      |    Datos                        |
        |                  +---------------------------------+
        +----------------->| 3. Detección y Gestión de       |
        |                  |    Alertas                      |
        +----------------->+---------------------------------+
                           |                                 |
                           | 6. Generación de Reportes       |
                           +---------------------------------+

+-------------------+
|  Administradores  |----->| 4. Configuración de Reglas      |
+-------------------+      +---------------------------------+
        |                  |                                 |
        +----------------->| 5. Gestión de Usuarios          |
        |                  |                                 |
        +----------------->+---------------------------------+
                           | 6. Generación de Reportes       |
                           +---------------------------------+

+-------------------+      +---------------------------------+
| Dispositivos IoT  |----->| 7. Comunicación con Dispositivos|
+-------------------+      +---------------------------------+



------------------------------------------------------------------------

### Diagrama Conceptual

                                              +-------------------------+
                                              | Autoridades Externas    |
                                              | (Policía, Bomberos)     |
                                              +-------------------------+
                                                       ^
                                                       | Alertas de Emergencia
+-------------------------+                 +---------+-----------+
|    IoT Devices          |   Datos de      |                     |        
| (Sensores, Botones)     |   Sensores      |                     |<---------------------> [Base de datos]
+-------------------------+---------------->| Sistema de Monitoreo|
                                            |        IoT          |<------------------+
                                            |                     |                   |
                                            +---------------------+                   |
                                                                                      |
                                                                                      |
                                                                                      |
+-------------------------+      Web/APP                                              |
|         Clientes        |<----------+-----+---------------------------------------->+
| (Gestiona Ubicaciones,  |   Alertas,|     |                                  
|  Consulta Reportes)     |   Reportes|     |                               
+-------------------------+           |     |  Alertas,                                        
                                      |     |  Reportes                                
                                      v     v                                         
                                  +-------------------------------+
                                  |         Operadores            |
                                  | (Monitorea, Gestiona Alertas) |
                                  +-------------------------------+-------+
                                  |       Administradores                 |
                                  | (Configura Reglas, Gestiona Usuarios) |
                                  +---------------------------------------+
