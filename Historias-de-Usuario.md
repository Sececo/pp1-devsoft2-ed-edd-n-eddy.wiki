## Historias de Usuario 🗒️

### **HU-01 — Registrar ubicaciones** 🏡
**Historia:**  
Como **cliente**, quiero registrar mis ubicaciones para poder monitorearlas.

**Criterios de aceptación:**
- El sistema permite **agregar, editar y eliminar** ubicaciones.
- La respuesta debe generarse en **≤2 segundos**.
- No se permiten **direcciones duplicadas**.

---

### **HU-02 — Recibir alertas** 🚨
**Historia:**  
Como **cliente**, quiero recibir alertas por **SMS y correo electrónico** para actuar ante eventos sospechosos.

**Criterios de aceptación:**
- Las alertas se envían de forma **inmediata**.
- El mensaje incluye **ubicación, fecha y hora** del evento.
- Si falla un canal (**SMS**), se envía por otro (**correo**).

---

### **HU-03 — Visualizar ubicaciones en mapa** 🗺️
**Historia:**  
Como **operador**, quiero visualizar en un **mapa** todas las ubicaciones para monitorear incidentes rápidamente.

**Criterios de aceptación:**
- El mapa debe cargar en **≤2 segundos**.
- Los íconos cambian de color según el **estado** *(normal, alerta, emergencia)*.
- El operador puede hacer **zoom por ciudad o sector**.

---

### **HU-04 — Activar botón de pánico** 🆘
**Historia:**  
Como **cliente**, quiero activar el **botón de pánico** para solicitar ayuda inmediata.

**Criterios de aceptación:**
- El botón puede ser **físico o virtual**.
- La alerta llega a la **central y autoridades** en **≤1 segundo**.
- La app confirma visualmente que la **alarma fue enviada**.

---

### **HU-05 — Definir reglas personalizadas** ✍️
**Historia:**  
Como **administrador**, quiero definir **reglas personalizadas** para automatizar las alertas.

**Criterios de aceptación:**
- Las reglas pueden configurarse por **usuario y ubicación**.
- Deben ser efectivas en **≤5 segundos**.
- El sistema valida que **no existan conflictos** entre reglas.

---

### **HU-06 — Generar reportes históricos**  📊
**Historia:**  
Como **cliente**, quiero generar **reportes filtrados por fechas** para analizar patrones de seguridad.

**Criterios de aceptación:**
- La generación del reporte debe tomar **≤3 segundos**.
- Los reportes incluyen **fecha, hora, evento y ubicación**.
- El usuario puede **exportarlos en PDF**.

---

### **HU-07 — Pérdida de comunicación** 📡
**Historia:**  
Como **operador**, quiero recibir **notificaciones** cuando una ubicación **pierda comunicación** para tomar acciones rápidas.

**Criterios de aceptación:**
- La alerta debe generarse en **≤1 segundo**.
- El mapa destaca la **ubicación en color rojo**.
- Se **notifica también al cliente**.

---

### **HU-08 — Monitorear signos vitales**❤️
**Historia:**  
Como **cliente**, quiero **monitorear los signos vitales** de adultos mayores para proteger su salud.

**Criterios de aceptación:**
- La app muestra **ritmo cardíaco, oxígeno y presión arterial**.
- Si un valor es **crítico**, se dispara una **alerta inmediata**.
- Los datos históricos pueden **consultarse por fecha**.

---

### **HU-09 — Monitorear variables ambientales**💚
**Historia:**  
Como **cliente**, quiero **monitorear el estado de mi casa**, si hay fugas de gas, humedad, humo, entre otras.

**Criterios de aceptación:**
- La app muestra **humedad, niveles de Co2, presencia de gas natural, humo y temperatura**.
- Si un valor es **crítico**, se dispara una **alerta inmediata**.
- Los datos históricos pueden **consultarse por fecha**.

---

### **HU-10 — Gestionar operadores** 👥
**Historia:**  
Como **administrador**, quiero **gestionar los operadores** de la central para optimizar la **capacidad de atención**.

**Criterios de aceptación:**
- Se pueden **agregar, editar y eliminar** operadores.
- Se registran **todas las actividades** para auditoría. 🕵️‍♂️
- Máximo **100 operadores simultáneos**.

---

### **HU-11 — Gestionar dispositivos** ⚙️
**Historia:**  
Como **cliente**, quiero **consultar y administrar mis dispositivos** conectados para validar su **correcto funcionamiento**.

**Criterios de aceptación:**
- El sistema muestra **todos los dispositivos activos**.
- Se permite **agregar, reemplazar o eliminar** sensores.
- Los cambios deben **reflejarse en ≤2 segundos**.
