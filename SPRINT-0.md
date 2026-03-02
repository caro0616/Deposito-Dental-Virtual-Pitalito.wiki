# DEFINICION DEL PRODUCTO

# SECCION 1. GENERALIDADES DEL PROYECTO

## 1.1 Descripción del problema y su solución software

El **Depósito Dental Virtual Pitalito** es un negocio dedicado a la comercialización de insumos odontológicos para clínicas, consultorios y profesionales de la salud oral.

Actualmente, su operación se apoya principalmente en canales tradicionales como **WhatsApp**, **asesor comercial** y **gestión manual de pedidos**. Este modelo genera una alta dependencia de la atención humana para cotizar productos, confirmar disponibilidad, tomar pedidos y realizar seguimiento, lo que incrementa los tiempos de respuesta y limita la escalabilidad del negocio.

Adicionalmente, los clientes no cuentan con un canal digital unificado que les permita consultar el catálogo completo, repetir compras frecuentes o conocer el estado de sus solicitudes. Esto dificulta la digitalización del inventario y de las ventas, afectando tanto la eficiencia operativa como la experiencia del cliente.

Como solución a esta problemática, se propone el desarrollo de una **plataforma web B2B** orientada a la compra autoservicio de insumos odontológicos, enfocada en compras rápidas, repetitivas y técnicas.

La plataforma permitirá centralizar el catálogo de productos, automatizar el proceso de compra y mejorar la gestión de pedidos e inventario, reduciendo significativamente la intervención manual y optimizando los procesos comerciales.

La solución software contempla:

- Catálogo público navegable y buscable  
- Compra autoservicio mediante carrito y proceso de checkout  
- Gestión de pedidos e inventario  
- Arquitectura escalable para futuras funcionalidades como chatbot semántico y analítica avanzada  

---

## 1.2 Personas y roles del proyecto

Dentro del proyecto se identifican los siguientes roles:

### Cliente (odontólogo, clínica o consultorio)
Usuario final de la plataforma. Consulta el catálogo, busca productos, realiza compras y gestiona sus pedidos.

### Administrador del sistema
Encargado de la gestión de productos, inventario, órdenes y control general de la plataforma.

### Equipo de desarrollo
Responsable del análisis, diseño, implementación y mantenimiento del sistema software.

### Stakeholders del negocio
Propietarios y responsables del **Depósito Dental Virtual Pitalito**, quienes definen los objetivos comerciales y estratégicos del sistema.

### Equipo del proyecto

- Leidy Carolina Obando Figueroa  
- Diego Eduardo Chourio Garcia  
- Juan Pablo Padilla Carvajal  
- Tomás Posada Suarez  
- Juan Sebastian Rave Martinez  

---

## 1.3 Público objetivo y contexto

El público objetivo de la plataforma está conformado por:

- Odontólogos  
- Clínicas odontológicas  
- Consultorios dentales  
- Profesionales del sector salud oral  

Se trata de un entorno **B2B**, donde los usuarios:

- Conocen los productos y sus referencias técnicas  
- Realizan compras frecuentes y repetitivas  
- Priorizan la velocidad, claridad y funcionalidad sobre una experiencia visual compleja  

El sistema no está orientado a un ecommerce retail tradicional, sino a un **modelo de autoservicio profesional**, enfocado en eficiencia operativa y reducción de tiempos en el proceso de compra.

---

## 1.4 Descripción del proceso de interacción

El proceso de interacción entre el usuario y la plataforma se describe de la siguiente manera:

1. El usuario accede a la plataforma web.  
2. Consulta el catálogo público sin necesidad de autenticarse.  
3. Navega por categorías o utiliza el buscador para encontrar productos específicos.  
4. Visualiza la ficha técnica del producto, incluyendo imágenes, especificaciones e información INVIMA.  
5. Se autentica mediante Google para realizar compras.  
6. Agrega productos al carrito y modifica cantidades según su necesidad.  
7. Finaliza el proceso de compra mediante el checkout.  
8. Recibe confirmación del pedido y puede consultar su historial de órdenes.  

### Por parte del administrador:

1. Accede al sistema con credenciales autorizadas.  
2. Gestiona productos, inventario y variantes.  
3. Administra órdenes y sus estados.  
4. Supervisa métricas básicas del sistema (en fases posteriores).  

---

## 1.5 Glosario de términos

**B2B (Business to Business):**  
Modelo de negocio donde las transacciones se realizan entre empresas.

**MVP (Minimum Viable Product):**  
Versión inicial del sistema que incluye solo las funcionalidades esenciales.

**Catálogo:**  
Conjunto de productos disponibles para consulta y compra en la plataforma.

**Checkout:**  
Proceso mediante el cual el usuario finaliza una compra.

**CRUD:**  
Operaciones básicas de creación, lectura, actualización y eliminación de datos.

**OAuth:**  
Protocolo de autenticación que permite el inicio de sesión mediante servicios externos como Google.

**INVIMA:**  
Entidad reguladora de medicamentos y dispositivos médicos en Colombia.

**Autoservicio:**  
Modelo en el que el usuario realiza todo el proceso de compra sin intervención humana directa.

# SECCIÓN 2. DETERMINACIÓN DE NECESIDADES

### 2.1 Elicitación de Requerimientos

#### Técnicas utilizadas

Para la determinación de los requisitos funcionales del sistema se utilizaron las siguientes técnicas de elicitación:

- Entrevista semiestructurada  
- Análisis de referencias proporcionadas por el cliente  
- Análisis del contexto operativo del negocio  

#### Descripción del proceso de elicitación

##### Entrevista con el cliente

- **Técnica:** Entrevista semiestructurada  
- **Duración:** 30 minutos  
- **Modalidad:** Llamada virtual  
- **Fecha:** Jueves 5 de enero 2026

**Participantes:**
- Representante del Depósito Dental Virtual Pitalito  
- Equipo de desarrollo del proyecto  

Durante la entrevista se identificaron los principales problemas del modelo actual de operación, los objetivos del negocio y las expectativas frente a la plataforma digital a desarrollar.

El cliente expuso que actualmente los pedidos se gestionan de forma manual mediante WhatsApp y asesor comercial, lo cual genera demoras, dependencia humana y dificultad para escalar el negocio a nivel nacional.

#### Principales necesidades identificadas

A partir de la entrevista se identificaron las siguientes necesidades:

- Automatizar el proceso de pedidos  
- Permitir compras autoservicio sin intervención humana  
- Facilitar compras repetitivas  
- Digitalizar el inventario  
- Ofrecer seguimiento de pedidos  
- Mejorar la eficiencia operativa  
- Incorporar un chatbot que apoye la compra técnica  
- Mantener una experiencia rápida y funcional (enfoque B2B)  

#### Requisitos Funcionales Identificados

| Código | Requisito Funcional |
|------|---------------------|
| RF-01 | El sistema debe mostrar un catálogo público de productos |
| RF-02 | El sistema debe permitir búsqueda por texto |
| RF-03 | El sistema debe permitir filtrado por categorías |
| RF-04 | El sistema debe mostrar ficha técnica de los productos |
| RF-05 | El sistema debe permitir agregar productos al carrito |
| RF-06 | El sistema debe permitir autenticación con Google |
| RF-07 | El sistema debe permitir finalizar compras |
| RF-08 | El sistema debe permitir consultar historial de pedidos |
| RF-09 | El sistema debe permitir reordenar pedidos frecuentes |
| RF-10 | El sistema debe mostrar el estado y tracking de pedidos |
| RF-11 | El sistema debe incluir un chatbot de asistencia técnica |
| RF-12 | El sistema debe permitir gestión de productos (Admin) |
| RF-13 | El sistema debe permitir gestión de inventario |
| RF-14 | El sistema debe mostrar dashboard de ventas |

#### Evidencias

- Registro de llamada virtual de aproximadamente 30 minutos con el cliente  
- Notas tomadas durante la entrevista  
- Listado de referencias entregadas directamente por el cliente  

---

### 2.2 Análisis de la Competencia

Para el análisis de la competencia se tomaron como referencia plataformas mencionadas directamente por los clientes del depósito dental, las cuales se consideran soluciones representativas del mercado odontológico.

#### Aplicación 1: Eufar

- **Empresa:** Eufar S.A.  
- **Costo:** No público (modelo comercial directo)  

**Descripción:**  
Plataforma enfocada en la comercialización de insumos odontológicos, con catálogo digital y contacto comercial tradicional.

**Diferenciador de nuestra solución:**  
La solución propuesta incorpora automatización del pedido, reordenamiento de compras frecuentes y un chatbot semántico que guía la compra técnica, funcionalidades no presentes de forma integrada en Eufar.

---

#### Aplicación 2: Holandina

- **Empresa:** Holandina Colombia  
- **Costo:** No público  

**Descripción:**  
Sitio web corporativo con catálogo de productos odontológicos, orientado principalmente a información y contacto comercial.

**Diferenciador de nuestra solución:**  
A diferencia de Holandina, el sistema propuesto permite compra autoservicio completa, seguimiento de pedidos y gestión digital del historial del cliente, orientado a compras recurrentes.

---

#### Aplicación 3: Macrodent

- **Empresa:** Macrodent  
- **Costo:** No público  

**Descripción:**  
Plataforma de venta de productos odontológicos con presencia nacional y enfoque tradicional de ecommerce.

**Diferenciador de nuestra solución:**  
El proyecto propuesto se diferencia al enfocarse en un modelo B2B ligero, priorizando velocidad, recompra y eficiencia, además de integrar un chatbot inteligente especializado en el catálogo, lo cual no es una funcionalidad central en Macrodent.

---

#### Conclusión del análisis competitivo

Las plataformas analizadas ofrecen funcionalidades básicas de catálogo y venta; sin embargo, la solución propuesta se diferencia por:

- Enfoque en compras repetitivas  
- Automatización del proceso comercial  
- Integración de inteligencia artificial  
- Orientación a compradores técnicos  
- Optimización de tiempos de compra  


# SECCION 3. USER STORY MAPPING Y BACKLOG DEL PRODUCTO

### 3.1 Story Mapping

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/959d72ef-2fcb-4888-9569-9ac05b0e9fa8" />


### 3.2 Backlog
[Link Backlog](https://github.com/users/caro0616/projects/4)

### 3.3 Sprint 1 Planning
[Link Sprint 1](https://github.com/caro0616/Deposito-Dental-Virtual-Pitalito/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22Sprint%201%20–%20MVP%20Compra%20Básica%22)




