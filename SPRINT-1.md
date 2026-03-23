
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

#Casos de Prueba
## HU 8-10-24
<html>
<body>
<!--StartFragment-->
ID CP | HU | Nombre corto | Criterio de aceptación (resumen D/C/E) | Resultado (Aprobado/Falló) | Bug asociado
-- | -- | -- | -- | -- | --
CP-HU8-01 | HU8 | Actualizar cantidad de un producto en el carrito | Dado un producto en el carrito con cantidad inicial, cuando el usuario cambia la cantidad, entonces se actualiza el subtotal del ítem y el total del carrito sin errores. |   |  
CP-HU8-02 | HU8 | No permitir cantidades inválidas (0 o negativas) | Dado un producto en el carrito, cuando el usuario intenta poner cantidad 0 o negativa, entonces el sistema no lo permite y mantiene una cantidad válida. |   |  
CP-HU10-01 | HU10 | Checkout exitoso desde carrito con productos | Dado un carrito con productos válidos, cuando el usuario confirma el checkout, entonces se genera una orden con estado inicial, se vacía el carrito y se muestra confirmación. |   |  
CP-HU10-02 | HU10 | Bloquear checkout con carrito vacío | Dado que el carrito está vacío, cuando el usuario intenta ir al checkout, entonces el sistema no permite completar la compra y muestra un mensaje de advertencia. |   |  
CP-HU24-01 | HU24 | Cambiar estado de orden a “En proceso” | Dada una orden en estado “Pendiente”, cuando el administrador cambia el estado a “En proceso”, entonces el sistema actualiza el estado y lo refleja correctamente en la lista. |   |  
CP-HU24-02 | HU24 | Registrar historial de cambios de estado | Dada una orden existente, cuando se cambia su estado, entonces el sistema registra el cambio en el historial de la orden con fecha, hora y nuevo estado. |   |  

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
