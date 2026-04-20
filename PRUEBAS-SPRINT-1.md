##  Objetivo

Validar el correcto funcionamiento de los módulos principales del sistema **Depósito Dental Virtual Pitalito**, asegurando que las historias de usuario implementadas cumplen con los criterios de aceptación definidos.

---

##  Alcance de Pruebas

Se realizaron pruebas manuales sobre las siguientes historias de usuario:

# Casos de Prueba por Historia de Usuario

## HU02: Como cliente, quiero navegar por categorías odontológicas para encontrar productos rápidamente
 
| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Visualizar categorías odontológicas identificables en catálogo | Existen categorías configuradas y productos en catálogo | El cliente abre la vista de catálogo | Las categorías se muestran con nombres claros (sidebar/título) y pueden ser seleccionadas fácilmente |
| 2 | Filtrar productos al seleccionar una categoría | Existen productos de múltiples categorías | El cliente selecciona una categoría específica (UI o query `?category=...`) | Solo se muestran productos que pertenecen a la categoría elegida |
| 3 | Obtener categorías con conteo de productos | El backend tiene productos activos clasificados | El cliente o sistema consulta `GET /products/categories` | La respuesta devuelve categorías con su conteo correspondiente, útil para navegación y filtros |
| 4 | Navegar entre categorías sin fricción | El cliente cambia de una categoría a otra dentro del catálogo | El cliente selecciona diferentes categorías consecutivamente | La grilla de productos se actualiza de inmediato sin errores, manteniendo una experiencia fluida |
| 5 | Conservar contexto de navegación por categoría desde URL | La aplicación soporta parámetro de categoría en ruta o query (ej. `?cat=instrumental`) | El cliente entra directo por URL con categoría preseleccionada | El catálogo carga con la categoría aplicada y el contenido filtrado correctamente |
| 6 | Limpiar filtros para volver al catálogo completo | El cliente tiene una o más categorías/filtros aplicados | El cliente usa la opción “Limpiar filtros” | Se restablece la vista general de productos y la navegación continúa sin bloqueos |

---

## HU8: Como cliente, quiero modificar cantidades rápidamente en el carrito para ajustar mi pedido

| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Aumentar la cantidad de un producto en el carrito | El usuario tiene al menos un producto en el carrito | El usuario hace clic en el botón "+" junto a un producto | La cantidad del producto aumenta en 1 y el total del carrito se actualiza correctamente |
| 2 | Disminuir la cantidad de un producto en el carrito | El usuario tiene al menos dos unidades de un producto en el carrito | El usuario hace clic en el botón "-" junto a ese producto | La cantidad del producto disminuye en 1 y el total del carrito se actualiza correctamente |
| 3 | Intentar poner una cantidad negativa | El usuario tiene un producto en el carrito | El usuario intenta disminuir la cantidad por debajo de 1 | El sistema no permite cantidades negativas ni cero; muestra un mensaje de error o bloquea la acción |
| 4 | El total se recalcula automáticamente al modificar cantidades | El usuario tiene varios productos en el carrito | El usuario modifica la cantidad de uno o más productos | El total del carrito se actualiza automáticamente reflejando los cambios |

---

## HU09: Como cliente, quiero iniciar sesión con Google para realizar compras sin fricción
 
| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Mostrar opción de inicio de sesión con Google en pantalla de autenticación | La aplicación carga la vista de autenticación en modo login y el flujo Google está habilitado | El cliente ingresa a `/auth` | Se visualiza la opción de Google (botón oficial o alternativa manual según configuración) |
| 2 | Autenticación exitosa con Google | El cliente selecciona login con Google y la identidad es válida | El cliente completa el flujo de Google y el frontend envía perfil a `/auth/google` | El backend responde con token válido, el usuario queda autenticado y es redirigido al inicio |
| 3 | Asociar acceso Google con cuenta existente por correo | Existe un usuario previo con el mismo correo en el sistema | El cliente inicia sesión con Google usando ese correo | El sistema reutiliza/asocia la cuenta existente y entrega sesión autenticada sin duplicar usuarios |
| 4 | Validar acceso seguro a endpoint protegido con token | El usuario dispone de token emitido tras login | El cliente consume un endpoint de verificación de sesión (`/auth/me`) con `Authorization: Bearer token` | El sistema valida firma y expiración del token y retorna el payload del usuario autenticado |
| 5 | Rechazar token inválido o expirado | Se intenta acceder con token manipulado, mal firmado o vencido | El cliente llama `/auth/me` con token inválido | El sistema responde no autorizado y evita autenticación |
| 6 | Persistir sesión para operaciones posteriores | El login con Google fue exitoso | El cliente navega y ejecuta acciones autenticadas (carrito/órdenes) | La sesión permanece activa (token y `user_id` persistidos) y las solicitudes incluyen encabezados de autenticación requeridos |

---
## HU10: Como cliente, quiero finalizar la compra de forma simple y rápida

| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Proceso de checkout en pocos pasos | El usuario tiene productos en el carrito | El usuario inicia el proceso de checkout | El proceso de compra se realiza en máximo 3 pasos (resumen, datos, confirmación) |
| 2 | Mostrar resumen del pedido antes de confirmar | El usuario está en el paso final del checkout | El sistema muestra un resumen con productos, cantidades, precios y total | El usuario puede revisar y confirmar su pedido |
| 3 | Validación de datos antes de confirmar compra | El usuario llena el formulario de datos de envío/pago | El usuario intenta confirmar la compra con datos incompletos o inválidos | El sistema muestra mensajes de error y no permite avanzar hasta corregir los datos |
| 4 | Confirmación exitosa de la compra | El usuario completa todos los pasos y datos correctamente | El usuario confirma la compra | El sistema muestra un mensaje de éxito y el pedido queda registrado |

---
## HU23: Como administrador, quiero gestionar el inventario para controlar stock disponible
 
| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Actualizar stock de un producto desde panel admin | Existe un producto activo y el administrador tiene acceso a la gestión de productos | El administrador envía una actualización de stock (`PATCH /admin/products/:id/stock`) con un valor entero mayor o igual a 0 | El stock del producto se actualiza correctamente y el nuevo valor queda persistido |
| 2 | Intentar actualizar stock con valor inválido | Existe un producto en catálogo | El administrador intenta enviar stock negativo o no entero en la actualización | El sistema rechaza la operación por validación y no modifica el stock |
| 3 | Evitar agregar al carrito un producto sin stock suficiente | Existe un producto activo con stock menor a la cantidad solicitada | El cliente intenta agregar al carrito una cantidad mayor al stock disponible | El sistema bloquea la acción y muestra/retorna error de stock insuficiente |
| 4 | Bloquear checkout cuando ya no hay inventario disponible | El carrito tiene productos, pero uno o más quedaron sin stock suficiente antes de finalizar la compra | El cliente ejecuta checkout (`POST /orders/checkout`) | La compra no se completa y el sistema retorna error indicando productos sin stock suficiente |
| 5 | Reflejar cambios de stock de forma inmediata en catálogo y detalle | Se actualiza el stock de un producto desde administración o por checkout | El cliente consulta nuevamente catálogo/detalle del producto | El stock mostrado corresponde al valor más reciente; si llega a 0, el botón de compra queda deshabilitado (“Sin stock” / “Agotado”) |
| 6 | Controlar concurrencia de ventas sobre el mismo producto | Dos clientes intentan comprar simultáneamente un producto con stock limitado | Ambos clientes realizan checkout casi al mismo tiempo | Solo se concreta la venta compatible con inventario; la otra transacción se rechaza por stock insuficiente |

---
## HU24: Como administrador, quiero gestionar órdenes para controlar el flujo de pedidos

| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Visualizar todas las órdenes | El administrador accede al panel de órdenes | El sistema muestra una lista de todas las órdenes registradas | El administrador puede ver el listado completo con detalles básicos |
| 2 | Cambiar el estado de una orden | El administrador visualiza una orden específica | El administrador cambia el estado (ej: de “pendiente” a “enviado”) | El nuevo estado se guarda y refleja en la lista de órdenes |
| 3 | Mantener historial de cambios de estado | Una orden ha cambiado de estado al menos una vez | El administrador consulta el historial de la orden | El sistema muestra los cambios de estado con fecha y usuario responsable |
| 4 | Filtrar órdenes por estado | Hay órdenes en diferentes estados | El administrador usa un filtro para ver solo órdenes en un estado específico (ej: “pendiente”) | Solo se muestran las órdenes que cumplen el criterio de filtro |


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