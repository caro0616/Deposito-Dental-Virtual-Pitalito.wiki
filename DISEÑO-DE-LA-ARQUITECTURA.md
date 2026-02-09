# Arquitectura
## Tabla de contenido
- [1. Alcance](#1-alcance)
  - [1.1 Contexto del negocio](#11-contexto-del-negocio)
  - [1.2 Objetivos del sistema](#12-objetivos-del-sistema)
  - [1.3 MVP (Fase 1)](#13-mvp-fase-1)
  - [1.4 Fuera de alcance (Fases 2–4)](#14-fuera-de-alcance-fases-24)
  - [1.5 Backlog (referencia)](#15-backlog-referencia)
- [2. Dimensiones y Requisitos No Funcionales](#2-dimensiones-y-requisitos-no-funcionales)
  - [2.1 Dimensiones del sistema](#21-dimensiones-del-sistema)
  - [2.2 Rendimiento y SEO](#22-rendimiento-y-seo)
  - [2.3 Escalabilidad](#23-escalabilidad)
  - [2.4 Disponibilidad, backups y recuperación](#24-disponibilidad-backups-y-recuperación)
  - [2.5 Seguridad](#25-seguridad)
  - [2.6 Observabilidad](#26-observabilidad)
  - [2.7 Mantenibilidad y evolución](#27-mantenibilidad-y-evolución)
- [3. Modelado del dominio](#3-modelado-del-dominio)
  - [3.1 Entidades y agregados](#31-entidades-y-agregados)
  - [3.2 Contextos/módulos (bounded contexts)](#32-contextosmódulos-bounded-contexts)
  - [3.3 Diagrama ER (alto nivel)](#33-diagrama-er-alto-nivel)
  - [3.4 Diagrama de dominio (clases y relaciones)](#34-diagrama-de-dominio-clases-y-relaciones)
  - [3.5 Estados de orden (modelo de proceso)](#35-estados-de-orden-modelo-de-proceso)
- [4. Componentes y tecnologías](#4-componentes-y-tecnologías)
  - [4.1 Estilo arquitectónico](#41-estilo-arquitectónico)
  - [4.2 Frontend (Angular + SSR)](#42-frontend-angular--ssr)
  - [4.3 Backend (Node.js + TypeScript)](#43-backend-nodejs--typescript)
  - [4.4 Persistencia y cache](#44-persistencia-y-cache)
  - [4.5 Infraestructura y despliegue (multi-cloud)](#45-infraestructura-y-despliegue-multi-cloud)
  - [4.6 Integraciones externas](#46-integraciones-externas)
  - [4.7 Chatbot (Fase 2+)](#47-chatbot-fase-2)
- [5. Diagrama de componentes del sistema](#5-diagrama-de-componentes-del-sistema)
  - [5.1 Diagrama (containers + externos)](#51-diagrama-containers--externos)
  - [5.2 Flujo principal de compra (secuencia)](#52-flujo-principal-de-compra-secuencia)
  - [5.3 Flujo chatbot RAG (Fase 2+)](#53-flujo-chatbot-rag-fase-2)
- [6. Decisiones y trade-offs](#6-decisiones-y-trade-offs)
- [7. Riesgos y mitigación](#7-riesgos-y-mitigación)
- [8. Entregables Sprint 0 (checklist)](#8-entregables-sprint-0-checklist)

---

## 1. Alcance
### 1.1 Contexto del negocio
El depósito dental opera actualmente con canales tradicionales (WhatsApp, asesor comercial y toma manual de pedidos). Aunque ya se realizan envíos nacionales, el proceso depende fuertemente de intervención humana, lo que limita la escalabilidad y aumenta tiempos de respuesta.

El producto a construir es una plataforma web para:
- vender a nivel nacional de forma autoservicio
- reducir fricción en la compra
- automatizar pedidos y seguimiento
- digitalizar inventario y ventas
- mejorar la experiencia del comprador técnico
- diferenciar el negocio con un chatbot semántico

**Tipo de ecommerce**: B2B ligero (compras frecuentes y racionales). Prioriza velocidad y funcionalidad por encima de estética.

### 1.2 Objetivos del sistema
**Objetivo principal**: digitalizar y escalar la operación comercial.

**Objetivos específicos**:
- catálogo online navegable
- compra autoservicio
- seguimiento de pedidos
- administración de inventario
- dashboard de ventas
- chatbot semántico basado en catálogo (fase posterior)
- arquitectura escalable y multi-cloud

### 1.3 MVP (Fase 1)
**Cliente**
- Catálogo público + navegación por categorías.
- Búsqueda por texto y filtros básicos.
- Ficha técnica del producto (imágenes, especificaciones, registro INVIMA visible).
- Autenticación con Google (OAuth).
- Carrito y checkout (pago sandbox o método simple, según priorización).
- Confirmación y estados básicos de orden.

**Administrador**
- CRUD de productos (mínimo viable).
- Gestión de inventario (stock).
- Gestión de órdenes (cambio de estados).

### 1.4 Fuera de alcance en MVP (Fases 2–4)
- Chatbot RAG completo (recomendaciones avanzadas y acciones sobre carrito desde IA).
- Pagos reales y facturación electrónica.
- Dashboards avanzados y KPIs completos.

### 1.5 Backlog (referencia)
Historias relacionadas al MVP:
- Catálogo: US-01, US-02, US-03, US-04, US-05, US-06
- Compra: US-07, US-08, US-09, US-10, US-11, US-12
- Admin: US-22, US-23, US-24
- Chatbot: US-20, US-21 (fase posterior)

---

## 2. Dimensiones del sistema y Requisitos no funcionales

### 2.1 Dimensiones del sistema
- Transacciones: ~100 por día promedio.
- Catálogo: ~5000 SKUs (con variantes).
- Usuarios: compradores técnicos con alta repetición de compra.
- Concurrencia esperada: baja–media (picos en horas laborales).

### 2.2 Rendimiento y SEO
- Objetivo: **p95 < 2s** para lectura de catálogo/búsquedas/detalles (medido en backend).
- SEO: el catálogo público debe ser indexable.
- Estrategia:
  - SSR (Angular Universal) para rutas públicas.
  - CDN para assets estáticos y cache control.
  - Redis para cache de lecturas frecuentes.
  - Paginación + proyecciones en MongoDB (evitar sobrecargar payloads).
  - Índices para búsqueda por texto/categoría (y opcional búsqueda avanzada en fase posterior).

### 2.3 Escalabilidad
- Escalado horizontal mediante réplicas (stateless) detrás de balanceador.
- Sesiones con JWT (evitar estado en servidor).

Se considera escalamiento por:
- aumento de tráfico del catálogo
- picos por campañas/promociones
- futuras capacidades (chatbot, analítica)

### 2.4 Disponibilidad, backups y recuperación
- Alta disponibilidad (objetivo MVP: 99.5%+).
- Backups automáticos (MongoDB Atlas) con retención definida por el equipo.
- RPO/RTO propuestos: RPO ≤ 24h, RTO ≤ 4h.
- Resiliencia:
  - reintentos con backoff en integraciones
  - circuit breaker (cuando aplique)
  - degradación controlada (p. ej. si falla tracking, no tumbar el checkout)

### 2.5 Seguridad
- OAuth Google + JWT.
- RBAC (`customer`, `admin`).
- HTTPS, rate limiting, validación/sanitización.
- Gestión de secretos por variables de entorno/secret manager.

Controles mínimos sugeridos:
- Validación de entrada (DTOs) + sanitización.
- Protección contra enumeración (IDs opacos, paginación).
- Políticas CORS estrictas.
- Auditoría en acciones admin (quién cambió precio/stock/estado orden).

### 2.6 Observabilidad
- Logs estructurados + `requestId`.
- Métricas mínimas: latencia, errores, DB/caché.

### 2.7 Mantenibilidad y evolución
- Monolito modular con límites por módulo (evitar acoplamientos circulares).
- Capa de integraciones como adaptadores (anti-corruption layer) para pagos/envíos/IA.
- Preparación para extraer servicios si hay señales claras:
  - necesidad de despliegue independiente
  - escalado muy distinto por componente
  - cambios frecuentes y aislables

---

## 3. Modelado del dominio
### 3.1 Entidades y agregados
**Core de negocio (MVP)**
- User
- Product (con Variant)
- InventoryItem
- Cart (con CartItem)
- Order (con OrderItem)
- Payment (sandbox inicialmente)
- Shipment (tracking)

**Fase 2+ (IA y crecimiento)**
- ChatSession, ChatMessage
- ProductEmbedding / KnowledgeBase (para RAG)
- Discount/Agreement y Combo (si se implementan))

### 3.2 Contextos/Módulos
- auth, users, catalog, inventory, orders, payments, shipping, admin, analytics
- chatbot (fase 2+)

Diagrama conceptual de bounded contexts (vista DDD simplificada):
<img width="1404" height="398" alt="image" src="https://github.com/user-attachments/assets/fd247a28-ed93-4396-98ed-2a296e4dfda9" />

### 3.3 Diagrama ER (alto nivel)
<img width="1355" height="626" alt="image" src="https://github.com/user-attachments/assets/64c11698-c899-439f-b7b9-99949c301759" />

### 3.4 Diagrama de dominio (clases y relaciones)
Este diagrama ayuda a visualizar el modelo desde la lógica del negocio (sin entrar a detalles de base de datos).
<img width="825" height="732" alt="image" src="https://github.com/user-attachments/assets/603ae4bf-bc93-4d20-94bd-060c1b019458" />

### 3.5 Estados de orden (modelo de proceso)
Estados propuestos (alineados a tu definición): `pendiente`, `pagado`, `enviado`, `entregado`, `cancelado`.
<img width="523" height="558" alt="image" src="https://github.com/user-attachments/assets/0340b75f-a689-4ec4-8ed2-67f2a23dd03f" />

---

## 4. Descripción de los componentes

### 4.1 Estilo arquitectónico
**Decisión clave**: no usar microservicios inicialmente.

**Propuesta**: monolito modular + servicios externos desacoplados.
- Menos infraestructura y menor costo.
- Menos complejidad de despliegue/observabilidad.
- Mayor velocidad de entrega del MVP.
- Posibilidad de extraer servicios a futuro (shipping/chatbot) sin reescribir el core.

### 4.2 Frontend (Angular + SSR)
- Angular (SPA) + Angular Universal (SSR) para SEO y performance.
- Estrategia de UX alineada al negocio:
  - búsqueda dominante
  - “add to cart” rápido
  - mínimo número de pantallas/clics
  - optimización mobile-first

### 4.3 Backend (Node.js + TypeScript)
- Node.js + TypeScript.
- Framework: NestJS (recomendado por modularidad) o Express con estructura equivalente.
- Arquitectura lógica (capas):
  - Controllers (API/DTO/validación)
  - Services / Use Cases (orquestación de casos de uso)
  - Domain (reglas de negocio)
  - Repositories (MongoDB)
  - Integrations (pagos, envíos, OAuth, notificaciones, IA)

### 4.4 Persistencia y cache
- MongoDB Atlas (principal).
- Redis:
  - cache de catálogo/categorías
  - cache de resultados frecuentes
  - rate limiting

Modelo de datos principal (resumen):
- `products`: name, description, categories, images, invima, specs dinámicas, variants
- `users`: oauthId, role, profile, orderHistory (si aplica), frequentOrders (futuro)
- `orders`: userId, items, total, status, paymentMethod, shipping, trackingCode
- `inventory`: productId/variantId, stock, reserved
- `chatbot_embeddings` (fase 2+): productId, vector

### 4.5 Infraestructura y despliegue (multi-cloud)
- Docker para empaquetado.
- Despliegue multi-cloud compatible: Cloud Run (GCP) / ECS (AWS) / Container Apps (Azure).
- CDN/WAF: Cloudflare.
- Observabilidad: logs centralizados (y métricas si el entorno lo soporta).

### 4.6 Integraciones externas
- OAuth (Google).
- Pagos: sandbox en MVP, proveedor real en fases posteriores.
- Envíos: tracking (scraping inicial o manual) → APIs oficiales.
- Notificaciones (futuro): email/WhatsApp.
- Facturación electrónica (futuro).

### 4.7 Chatbot (Fase 2+)
- LLM: OpenAI o Azure OpenAI.
- Orquestación: LangChain / LlamaIndex.
- Vector Search: MongoDB Vector Search o Pinecone.
- Patrón: RAG con límites de uso y registro de logs.

Restricciones recomendadas:
- Responder solo con contexto del catálogo/negocio.
- No inventar información (instrucciones del sistema + validación de contexto).
- Control de costos: límites por usuario, rate limit, caching y monitoreo.

---

## 5. Diagrama de componentes del sistema

### 5.1 Diagrama (containers + externos)
Este diagrama muestra los contenedores principales, sus relaciones y sistemas externos.
<img width="1432" height="603" alt="image" src="https://github.com/user-attachments/assets/dc19f984-6ce7-4a47-b345-5fa8b1973e34" />

### 5.2 Flujo principal de compra (secuencia)
<img width="880" height="580" alt="image" src="https://github.com/user-attachments/assets/da721eb9-9b07-45e4-bdd1-01b5bcd681f1" />

### 5.3 Flujo chatbot RAG (Fase 2+)
<img width="783" height="341" alt="image" src="https://github.com/user-attachments/assets/cb81b19e-e095-4bd2-9672-8b7f90de1417" />

## 6. Conclusión
Esta arquitectura prioriza **velocidad de entrega y simplicidad operativa** para el MVP, sin perder la capacidad de **escalar horizontalmente** y desacoplar componentes (pagos, envíos, chatbot) cuando el crecimiento lo requiera. El siguiente paso es usar este diseño como guía para implementar la estructura del repositorio (módulos/capas) y comenzar el Sprint 1 con las historias de catálogo y compra.
