
# SECCION 1. DESCRIPCION DEL NEGOCIO
## 1.1 Descripción del Negocio
**Depósito Dental Virtual Pitalito** es un proyecto de transformación digital de un negocio tradicional dedicado a la comercialización de insumos odontológicos en Pitalito, Huila, Colombia.

El negocio ofrece:

- Materiales e insumos odontológicos  
- Instrumental clínico  
- Equipos especializados  
- Suministros para clínicas, consultorios y estudiantes  

Actualmente, el modelo operativo funciona principalmente mediante atención directa y canales como WhatsApp, lo que genera:

- Procesos manuales en pedidos
- Dependencia constante del personal
- Tiempos de respuesta prolongados
- Escasa trazabilidad de ventas
- Dificultad para análisis de datos comerciales

La solución planteada es el desarrollo de una **plataforma web B2B** que permita digitalizar el proceso de venta, optimizar la gestión interna y mejorar la experiencia del cliente.

## 1.2 Misión
El Depósito Dental Pitalito tiene como misión proveer materiales, insumos, instrumental y equipos odontológicos de alta calidad a profesionales, clínicas y estudiantes del área de la salud oral en Pitalito y el sur del Huila. Nos comprometemos a ofrecer productos confiables, actualizados con los avances tecnológicos del sector odontológico y respaldados por proveedores reconocidos, garantizando así seguridad, eficiencia y excelencia en cada procedimiento clínico.

Trabajamos con un enfoque centrado en el cliente, brindando asesoría personalizada, atención oportuna y soluciones integrales que respondan a las necesidades específicas de cada profesional. Buscamos contribuir activamente al fortalecimiento del gremio odontológico regional, facilitando el acceso a insumos de calidad a precios competitivos, promoviendo la actualización constante y apoyando el desarrollo sostenible del sector salud en nuestra comunidad.

## 1.3 Vision 
Para el año 2030, el Depósito Dental Pitalito aspira a consolidarse como el principal proveedor de insumos odontológicos en Pitalito y el sur del departamento del Huila, siendo reconocido por su excelencia en servicio, innovación, confiabilidad y compromiso con la calidad.

Nos proyectamos como una empresa líder que integra tecnología, eficiencia logística y relaciones comerciales sólidas con marcas nacionales e internacionales, ampliando continuamente nuestro portafolio de productos y servicios. Buscamos convertirnos en un aliado estratégico para clínicas, consultorios y estudiantes, generando confianza, crecimiento económico regional y aportando al mejoramiento de la salud oral de la población.

# SECCION 2. ANALISIS DE MERCADO
## 2.1 Investigación de mercado
El sector odontológico en Colombia presenta crecimiento sostenido debido a:

- Aumento de profesionales graduados cada año  
- Mayor conciencia sobre salud oral  
- Expansión de clínicas privadas  
- Incremento en la demanda de tratamientos especializados  

En ciudades intermedias como Pitalito, el mercado presenta características específicas:

- Baja digitalización en la compra de insumos  
- Dependencia de proveedores físicos tradicionales  
- Procesos manuales de cotización  
- Necesidad constante de reposición rápida  

Existe una oportunidad clara en:

- Implementar autoservicio digital  
- Ofrecer disponibilidad 24/7  
- Reducir fricción en el proceso de compra  
- Mejorar trazabilidad y control  

## 2.2 Segmentación del Mercado
Clínicas Odontológicas Privadas
- Compras recurrentes
- Volúmenes medios y altos
- Necesidad de control de inventario
- Buscan eficiencia y rapidez

Consultorios Independientes
- Compras frecuentes en menor volumen
- Priorizan disponibilidad inmediata
- Valoran atención personalizada

Estudiantes de Odontología
- Compras puntuales por semestre
- Sensibles al precio
- Prefieren procesos simples y rápidos

## 2.3 Clientes Objetivo
Cliente principal:
Clínicas y consultorios odontológicos de Pitalito y municipios cercanos.

Insights de comportamiento:

- Prefieren procesos ágiles.
- Valoran transparencia en precios y disponibilidad.
- Necesitan reposición frecuente de insumos.
- Buscan confianza y calidad certificada.
- Desean independencia para realizar pedidos sin esperar atención manual.

El comportamiento repetitivo de compra favorece funcionalidades como:

- Historial de pedidos
- Recompra rápida
- Seguimiento de órdenes

# SECCION 3. PRODUCTO O SERVICIO
## 3.1 Descripción del Producto / Servicio
Descripción Técnica

La solución es una **plataforma web B2B** con arquitectura escalable y modular.

Módulos principales:

Autenticación y Gestión de Usuarios
- Registro
- Inicio de sesión
- Perfil del cliente

Catálogo Digital
- Visualización organizada de productos
- Búsqueda avanzada
- Filtros por categoría
- Ficha técnica detallada

Carrito de Compras
- Agregar y eliminar productos
- Cálculo automático de totales

Checkout
- Confirmación de pedido
- Registro de compra
- Generación de orden

Historial de Pedidos
- Consulta de compras anteriores
- Seguimiento de estado

Panel Administrativo
- Gestión de inventario
- Control de productos
- Dashboard de ventas
- Análisis básico de desempeño comercial

Asistente Virtual (Proyección futura)
- Soporte automatizado
- Orientación en compras
- Respuesta a preguntas frecuentes

## 3.2 Propuesta de Valor
La propuesta de valor se centra en cinco pilares fundamentales:

Compra Rápida y Autónoma:
El cliente puede realizar pedidos sin depender de atención manual.

Transparencia y Disponibilidad:
Visualización clara de precios, stock y características técnicas.

Optimización del Tiempo:
Reducción significativa en tiempos de cotización y confirmación.

Control y Trazabilidad:
Historial de pedidos y mejor gestión administrativa.

Innovación con Enfoque Local:
Mantiene cercanía regional, pero con herramientas digitales modernas.

# Casos de Prueba por Historia de Usuario

## HU8: Como cliente, quiero modificar cantidades rápidamente en el carrito para ajustar mi pedido

| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Aumentar la cantidad de un producto en el carrito | El usuario tiene al menos un producto en el carrito | El usuario hace clic en el botón "+" junto a un producto | La cantidad del producto aumenta en 1 y el total del carrito se actualiza correctamente |
| 2 | Disminuir la cantidad de un producto en el carrito | El usuario tiene al menos dos unidades de un producto en el carrito | El usuario hace clic en el botón "-" junto a ese producto | La cantidad del producto disminuye en 1 y el total del carrito se actualiza correctamente |
| 3 | Intentar poner una cantidad negativa | El usuario tiene un producto en el carrito | El usuario intenta disminuir la cantidad por debajo de 1 | El sistema no permite cantidades negativas ni cero; muestra un mensaje de error o bloquea la acción |
| 4 | El total se recalcula automáticamente al modificar cantidades | El usuario tiene varios productos en el carrito | El usuario modifica la cantidad de uno o más productos | El total del carrito se actualiza automáticamente reflejando los cambios |

---

## HU10: Como cliente, quiero finalizar la compra de forma simple y rápida

| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Proceso de checkout en pocos pasos | El usuario tiene productos en el carrito | El usuario inicia el proceso de checkout | El proceso de compra se realiza en máximo 3 pasos (resumen, datos, confirmación) |
| 2 | Mostrar resumen del pedido antes de confirmar | El usuario está en el paso final del checkout | El sistema muestra un resumen con productos, cantidades, precios y total | El usuario puede revisar y confirmar su pedido |
| 3 | Validación de datos antes de confirmar compra | El usuario llena el formulario de datos de envío/pago | El usuario intenta confirmar la compra con datos incompletos o inválidos | El sistema muestra mensajes de error y no permite avanzar hasta corregir los datos |
| 4 | Confirmación exitosa de la compra | El usuario completa todos los pasos y datos correctamente | El usuario confirma la compra | El sistema muestra un mensaje de éxito y el pedido queda registrado |

---

## HU24: Como administrador, quiero gestionar órdenes para controlar el flujo de pedidos

| Caso | Descripción | Precondición | Acción | Resultado esperado |
|------|-------------|--------------|--------|-------------------|
| 1 | Visualizar todas las órdenes | El administrador accede al panel de órdenes | El sistema muestra una lista de todas las órdenes registradas | El administrador puede ver el listado completo con detalles básicos |
| 2 | Cambiar el estado de una orden | El administrador visualiza una orden específica | El administrador cambia el estado (ej: de “pendiente” a “enviado”) | El nuevo estado se guarda y refleja en la lista de órdenes |
| 3 | Mantener historial de cambios de estado | Una orden ha cambiado de estado al menos una vez | El administrador consulta el historial de la orden | El sistema muestra los cambios de estado con fecha y usuario responsable |
| 4 | Filtrar órdenes por estado | Hay órdenes en diferentes estados | El administrador usa un filtro para ver solo órdenes en un estado específico (ej: “pendiente”) | Solo se muestran las órdenes que cumplen el criterio de filtro |

