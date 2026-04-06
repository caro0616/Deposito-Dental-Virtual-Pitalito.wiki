# 🧪 4. Ejecución de Pruebas

## 🎯 Objetivo

Validar el correcto funcionamiento de los módulos principales del sistema **Depósito Dental Virtual Pitalito**, asegurando que las historias de usuario implementadas cumplen con los criterios de aceptación definidos.

---

## 🔍 Alcance de Pruebas

Se realizaron pruebas manuales sobre las siguientes historias de usuario:

- **HU02:** Navegación por categorías  
- **HU08:** Modificación de cantidades en carrito  
- **HU09:** Autenticación con Google  
- **HU10:** Proceso de checkout  
- **HU23:** Gestión de inventario  
- **HU24:** Gestión de órdenes  

---

## ⚙️ Metodología

Las pruebas fueron ejecutadas manualmente simulando escenarios reales de uso por parte de:

- Clientes (usuarios finales)  
- Administradores del sistema  

Se utilizaron los casos de prueba previamente definidos en el Sprint 1.

Cada caso fue validado comparando el resultado esperado con el comportamiento real del sistema.

---

## 📊 Resultados de Ejecución

| Historia de Usuario | Resultado | Observaciones |
|--------------------|----------|--------------|
| HU02 - Categorías | ✅ Exitoso | Navegación fluida y filtros funcionando correctamente |
| HU08 - Carrito | ✅ Exitoso | Recalculo automático del total correcto |
| HU09 - Login con Google | ⚠️ Parcial | Dependencia de configuración externa |
| HU10 - Checkout | ⚠️ Parcial | Validaciones incompletas en algunos campos |
| HU23 - Inventario | ✅ Exitoso | Control de stock correcto |
| HU24 - Órdenes | ✅ Exitoso | Gestión de estados funcional |

---

## 🧾 Detalle de Ejecución de Casos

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

## 📸 Evidencias

A continuación se anexan evidencias de la ejecución de pruebas:

- Captura del catálogo de productos  
- Captura del carrito de compras  
- Captura del proceso de checkout  
- Captura del panel administrativo  
- Captura de gestión de órdenes  

> 📌 Nota: Las evidencias visuales (capturas o videos) deben ser cargadas en esta sección para respaldar la ejecución de pruebas.

---

## 📌 Hallazgos

Durante la ejecución de pruebas se identificaron los siguientes puntos:

- Validaciones incompletas en el proceso de checkout  
- Dependencia externa en autenticación con Google  
- Oportunidades de mejora en mensajes de error y experiencia de usuario  

Estos hallazgos fueron registrados en el backlog como bugs y mejoras.

---

## ✅ Conclusiones

Las pruebas realizadas permitieron validar el funcionamiento general del sistema en sus módulos principales.

El sistema cumple con la mayoría de los criterios definidos; sin embargo, se identificaron oportunidades de mejora que serán abordadas en próximos sprints.

El proceso de pruebas contribuyó a mejorar la calidad del sistema y a identificar puntos críticos antes de su despliegue.

---