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

### Diagrama Conceptual

```plaintext
         ┌──────────────────────┐
         │   Clientes/Usuarios  │
         └──────────┬───────────┘
                    │ Web / App
                    ▼
         ┌──────────────────────┐
         │   Sistema Central    │
         │      de ABC          │
         └───────┬───────┬─────┘
                 │       │
   ┌─────────────┘       └──────────────┐
   ▼                                    ▼
┌───────────────┐               ┌────────────────┐
│ Dispositivos  │               │ Autoridades    │
│ IoT / Sensores│               │ externas       │
└───────────────┘               └────────────────┘

------------------------------------------------------------------------

Diagrama Funcional

           ┌───────────────────────────────┐
           │       Sistema ABC            │
           └──────────┬─────────────┬─────┘
                      │             │
          ┌───────────┘             └───────────┐
          ▼                                     ▼
┌────────────────────┐                ┌──────────────────────┐
│ Gestión de         │                │ Monitoreo en Tiempo  │
│ Ubicaciones        │                │ Real y Alertas       │
└────────────────────┘                └──────────────────────┘
          │                                     │
          ▼                                     ▼
┌────────────────────┐                ┌──────────────────────┐
│ Gestión de Reglas  │                │ Analítica y Reportes │
└────────────────────┘                └──────────────────────┘
          │                                     │
          ▼                                     ▼
┌────────────────────┐                ┌──────────────────────┐
│ Gestión de         │                │ Integración con      │
│ Usuarios y Ops     │                │ Autoridades Externas │
└────────────────────┘                └──────────────────────┘


