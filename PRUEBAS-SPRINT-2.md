
# 1. Protocolo Pruebas de Usabilidad

Las pruebas de usabilidad se planifican con el objetivo de evaluar la facilidad de uso, eficiencia y satisfacción de los usuarios al interactuar con el sistema “Depósito Dental Virtual Pitalito”.

Estas pruebas serán ejecutadas durante el Sprint 3 con usuarios reales (clientes objetivo: clínicas, consultorios y estudiantes de odontología).

---

| Protocolo | |
| :--- | :--- |
| **Tareas** | • Registrarse en la plataforma<br>• Iniciar sesión en el sistema<br>• Navegar por el catálogo y filtrar productos por categoría<br>• Agregar productos al carrito<br>• Modificar cantidades en el carrito<br>• Finalizar una compra (checkout)<br>• Consultar el historial de pedidos<br>• Ver el estado de un pedido |
| **Hipótesis y Preguntas** | **Hipótesis:**<br>• Los usuarios podrán completar una compra sin ayuda en menos de 5 minutos<br>• Los usuarios entenderán fácilmente la navegación por categorías<br>• El proceso de checkout será claro y sin errores<br><br>**Preguntas de investigación:**<br>• ¿Los usuarios logran completar las tareas sin asistencia?<br>• ¿En qué pasos presentan mayor dificultad?<br>• ¿El flujo de compra es claro e intuitivo?<br>• ¿Los mensajes del sistema son comprensibles?<br><br>**Criterios de evaluación:**<br>• Tiempo de ejecución por tarea<br>• Tasa de éxito (tareas completadas correctamente)<br>• Número de errores cometidos<br>• Nivel de satisfacción del usuario (escala 1 a 5) |

# 2. Pruebas Automáticas de Software

El proyecto implementará una estrategia de pruebas automáticas con el objetivo de garantizar la calidad, estabilidad y correcto funcionamiento del sistema “Depósito Dental Virtual Pitalito”.

Se utilizarán diferentes tipos de pruebas según la naturaleza de cada funcionalidad, asegurando cobertura tanto del flujo principal (*happy path*) como de escenarios alternativos o de error.

---

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| HU02 - Navegación por categorías | Unitarias + E2E | Las pruebas unitarias validan el filtrado de productos, mientras que las E2E verifican la experiencia completa del usuario navegando por el catálogo |
| HU08 - Carrito de compras | Unitarias + Integración | Se validan cálculos (totales, cantidades) y la correcta interacción entre frontend y backend |
| HU09 - Login con Google | Integración + E2E | Se requiere validar la comunicación con servicios externos y el flujo completo de autenticación |
| HU10 - Checkout | E2E + Escenarios | Es un flujo crítico, se prueba todo el proceso de compra y posibles errores en datos |
| HU11 - Método de pago | Integración + Escenarios | Permite validar la selección de pago y errores en datos o fallos en la pasarela |
| HU12 - Confirmación del pedido | E2E + Integración | Verifica que el pedido se registre correctamente y que los datos se guarden |
| HU13 - Historial de pedidos | Unitarias + Integración | Se valida la consulta de datos y su correcta visualización |
| HU14 - Reordenar pedidos | E2E + Escenarios | Se prueba el flujo completo de recompra y posibles errores de stock |
| HU15 - Estado del pedido | Unitarias + Integración | Se valida la lógica de estados y su visualización correcta |
| HU23 - Gestión de inventario | Unitarias + Integración | Se prueba la actualización de stock y restricciones en compras |
| HU24 - Gestión de órdenes | Integración + E2E | Se valida el flujo administrativo completo de órdenes |

---

## 2.1 Cobertura de pruebas

Para cada funcionalidad se contemplan al menos dos tipos de pruebas:

- **Happy Path:** Validación del flujo principal exitoso  
- **Flujos alternativos:** Manejo de errores, datos inválidos o condiciones especiales  

---

## 2.2 Conclusión

Las pruebas automáticas permiten detectar errores de manera temprana, garantizar la estabilidad del sistema y complementar las pruebas manuales, especialmente en funcionalidades críticas como el checkout, autenticación y gestión de pedidos.