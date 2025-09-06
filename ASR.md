# 📌 Priorización de ASR mediante Escenarios de Calidad

La priorización de los *ASR* se basa en los objetivos del negocio, los requerimientos no funcionales (RNF) y la criticidad de cada atributo de calidad.  
Los escenarios permiten evaluar *cómo reacciona el sistema* ante eventos clave.

---

## 📊 Tabla de Priorización

| *ASR*                              | *Atributo de Calidad* | *Escenario de Calidad*                                                                                              | *Prioridad* |
| ------------------------------------ | ----------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------- |
| *Rendimiento y Tiempo de Respuesta* | Rendimiento             | El usuario solicita ver sus ubicaciones y el sistema debe responder en *≤2 segundos*.                               | ⭐⭐⭐⭐⭐ Alta    |
| *Seguridad y Protección de Datos*   | Seguridad              | Un usuario intenta acceder a reglas de otro cliente y el sistema debe *bloquearlo* y registrar el intento.          | ⭐⭐⭐⭐⭐ Alta    |
| *Alta Disponibilidad y Tolerancia a Fallos* | Disponibilidad      | Si un servidor falla, el sistema debe seguir funcionando con un *uptime ≥99.95%*.                                   | ⭐⭐⭐⭐⭐ Alta    |
| *Escalabilidad y Soporte IoT*      | Escalabilidad           | El sistema debe soportar *50,000 señales por minuto* en escenarios de picos extremos.                               | ⭐⭐⭐⭐ Media-Alta |
| *Interoperabilidad con Dispositivos y Plataformas* | Interoperabilidad | Un nuevo sensor IoT se conecta y debe integrarse al sistema *sin cambios mayores en la arquitectura*.              | ⭐⭐⭐⭐ Media-Alta |
| *Mantenibilidad y Evolutividad*    | Mantenibilidad         | Un desarrollador debe agregar un nuevo país con su moneda y leyes en *≤40 horas/hombre*.                            | ⭐⭐⭐ Media    |
| *Usabilidad y Experiencia de Usuario* | Usabilidad           | Un operador necesita ver el estado de las ubicaciones en el mapa *en ≤2 segundos* con colores y estados claros.    | ⭐⭐⭐ Media    |

---

## 🧠 Análisis de Priorización

1. *ASR Críticos (Alta prioridad — ⭐⭐⭐⭐⭐):*
   - *Rendimiento y tiempo de respuesta:* Vital para el monitoreo en tiempo real.
   - *Seguridad y protección de datos:* Datos de clientes y dispositivos son altamente sensibles.
   - *Alta disponibilidad y tolerancia a fallos:* La plataforma debe estar activa *24/7*.

2. *ASR Importantes (Media-Alta prioridad — ⭐⭐⭐⭐):*
   - *Escalabilidad y soporte IoT:* ABC proyecta pasar de *2,500 a 30,000 clientes* en 12 meses.
   - *Interoperabilidad:* Permite integrar nuevos sensores, botones de pánico y dispositivos IoT sin rediseñar todo.

3. *ASR Moderados (Media prioridad — ⭐⭐⭐):*
   - *Mantenibilidad y evolutividad:* Necesaria para actualizaciones rápidas.
   - *Usabilidad y experiencia de usuario:* Relevante para la adopción, pero no bloqueante para la arquitectura.

---

## 🎯 Conclusiones

- Los *ASR más críticos* son:  
  *Rendimiento, Seguridad y Alta Disponibilidad*.
- El diseño de arquitectura debe enfocarse en garantizar *procesamiento rápido, protección de datos y operación continua*.
- Los demás ASR se implementarán de forma progresiva para garantizar un sistema escalable y fácil de mantener.