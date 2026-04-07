##  Objetivo

Validar el correcto funcionamiento de los módulos principales del sistema **Depósito Dental Virtual Pitalito**, asegurando que las historias de usuario implementadas cumplen con los criterios de aceptación definidos.

---

##  Alcance de Pruebas

Se realizaron pruebas manuales sobre las siguientes historias de usuario:

- **HU02:** Navegación por categorías  
- **HU08:** Modificación de cantidades en carrito  
- **HU09:** Autenticación con Google  
- **HU10:** Proceso de checkout  
- **HU23:** Gestión de inventario  
- **HU24:** Gestión de órdenes  

---

## Metodología

Las pruebas fueron ejecutadas manualmente simulando escenarios reales de uso por parte de:

- Clientes (usuarios finales)  
- Administradores del sistema  

Se utilizaron los casos de prueba previamente definidos en el Sprint 1.

Cada caso fue validado comparando el resultado esperado con el comportamiento real del sistema.

---

## Resultados de Ejecución

| Historia de Usuario | Resultado | Observaciones |
|--------------------|----------|--------------|
| HU02 - Categorías | ✅ Exitoso | Navegación fluida y filtros funcionando correctamente |
| HU08 - Carrito | ✅ Exitoso | Recalculo automático del total correcto |
| HU09 - Login con Google | ⚠️ Parcial | Dependencia de configuración externa |
| HU10 - Checkout | ⚠️ Parcial | Validaciones incompletas en algunos campos |
| HU23 - Inventario | ✅ Exitoso | Control de stock correcto |
| HU24 - Órdenes | ✅ Exitoso | Gestión de estados funcional |

---

## Detalle de Ejecución de Casos

### HU02 - Navegación por categorías
- Se validó la visualización de categorías
- Se probó el filtrado de productos
- Se comprobó la navegación entre categorías

**Resultado:** Correcto

---

### HU08 - Modificación de cantidades en carrito
- Se aumentaron y disminuyeron cantidades
- Se validó el recalculo automático del total
- Se probó restricción de cantidades negativas

**Resultado:** Correcto

---

### HU09 - Autenticación con Google
- Se probó el flujo de autenticación
- Se validó la persistencia de sesión
- Se verificó acceso a endpoints protegidos

**Resultado:** Parcial (depende de configuración externa)

---

### HU10 - Checkout
- Se probó el flujo de compra
- Se validó el resumen del pedido
- Se intentó confirmar con datos incompletos

**Resultado:** Parcial (validaciones por mejorar)

---

### HU23 - Gestión de inventario
- Se actualizó stock desde panel admin
- Se validó restricción por stock insuficiente
- Se comprobó bloqueo en checkout

**Resultado:** Correcto

---

### HU24 - Gestión de órdenes
- Se visualizaron órdenes
- Se cambiaron estados
- Se validó historial de cambios

**Resultado:** Correcto

---

## Evidencias

A continuación se anexan evidencias de la ejecución de pruebas:

- Captura del catálogo de productos 
<img width="1897" height="467" alt="Captura de pantalla 2026-04-07 111401" src="https://github.com/user-attachments/assets/7b7f9714-f794-4c00-b215-fdebe12ec2dc" />

- Captura del carrito de compras 
<img width="1919" height="315" alt="Captura de pantalla 2026-04-07 111416" src="https://github.com/user-attachments/assets/3692734c-e0aa-499f-921e-b0395432f1e3" />

- Captura del proceso de checkout 
<img width="1919" height="280" alt="Captura de pantalla 2026-04-07 111428" src="https://github.com/user-attachments/assets/7d00dc7f-2e77-467b-8606-63c315211df8" />

- Captura del panel administrativo  
<img width="1916" height="321" alt="Captura de pantalla 2026-04-07 111438" src="https://github.com/user-attachments/assets/85b18433-4b0f-4c78-b07f-156802e3d758" />
<img width="1902" height="758" alt="Captura de pantalla 2026-04-07 111446" src="https://github.com/user-attachments/assets/f01099ea-3470-43ca-a46f-9e3a5daf4581" />

- Captura de gestión de órdenes  
<img width="1917" height="377" alt="Captura de pantalla 2026-04-07 111453" src="https://github.com/user-attachments/assets/ca84a25e-82a9-4ca7-8056-99eaab800b91" />

---

##  Hallazgos

Durante la ejecución de pruebas se identificaron los siguientes puntos:

- Validaciones incompletas en el proceso de checkout  
- Dependencia externa en autenticación con Google  
- Oportunidades de mejora en mensajes de error y experiencia de usuario  

Estos hallazgos fueron registrados en el backlog como bugs y mejoras.

---

##  Conclusiones

Las pruebas realizadas permitieron validar el funcionamiento general del sistema en sus módulos principales.

El sistema cumple con la mayoría de los criterios definidos; sin embargo, se identificaron oportunidades de mejora que serán abordadas en próximos sprints.

El proceso de pruebas contribuyó a mejorar la calidad del sistema y a identificar puntos críticos antes de su despliegue.

---