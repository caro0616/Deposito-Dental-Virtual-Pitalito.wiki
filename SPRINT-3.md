# Sprint 3 - Entrega Final Wiki

## 0. Resumen Ejecutivo
El proyecto **Deposito Dental Virtual Pitalito** culmina el Sprint 3 con un MVP funcional desplegado en nube publica, con flujo de compra operativo, administracion de inventario y ordenes, autenticacion por roles, pruebas automatizadas y documentacion tecnica.

La solucion se encuentra en estado apto para lanzamiento controlado y validacion con usuarios reales, con un plan claro de mejoras para Sprint 4.

---

## 1. Alcance del Sprint 3

### 1.1 Objetivo del sprint
Implementar un MVP funcional del canal digital para el deposito dental, cubriendo proceso de compra y operacion basica administrativa.

### 1.2 Funcionalidades entregadas
- Catalogo de productos con categorias y busqueda.
- Autenticacion local (email/password) y Google Sign-In.
- Manejo de roles: cliente y administrador.
- Carrito persistente por usuario.
- Checkout y creacion de ordenes.
- Gestion de estados de orden por administrador.
- Gestion de stock desde panel admin.
- Publicacion de noticias/notificaciones.
- Soporte por chatbot para orientacion de compra.

### 1.3 Estado de cumplimiento
Se cumple el MVP definido para Sprint 3, incluyendo flujo completo de compra y capacidad de operacion administrativa.

---

## 2. Seccion 6. Viabilidad del Proyecto

### 2.1 Matriz de Viabilidad del Proyecto

| Dimension | Analisis | Evidencia del proyecto | Estado |
|---|---|---|---|
| Viabilidad tecnica | Arquitectura moderna y desacoplada de 3 capas: Angular 17, NestJS y MongoDB Atlas. Tecnologias maduras, mantenibles y con soporte amplio. | MVP implementado y desplegado en GCP con Nginx y PM2. Flujos funcionales validados: catalogo, autenticacion, carrito, checkout, ordenes y panel admin. | Cumple |
| Viabilidad operativa | El sistema reduce carga manual del negocio y habilita operacion digital basica sin ampliar estructura de personal. | Gestion de stock y estados desde panel admin, atencion de pedidos centralizada, notificaciones y trazabilidad operativa. | Cumple |
| Viabilidad economica | Costo inicial bajo, con infraestructura en planes gratuitos y escalamiento progresivo por demanda. | Compute Engine e2-micro (free tier), MongoDB Atlas M0, costos incrementales identificados para dominio, HTTPS y evolucion de pagos. | Cumple |
| Sostenibilidad tecnica | El equipo resolvio incidentes reales de despliegue y dejo trazabilidad de solucion. | Ajustes de entorno, conectividad a Atlas, persistencia con PM2 y control de configuracion documentados. | Cumple |

### 2.2 Analisis Tecnico Detallado

| Item tecnico | Situacion actual Sprint 3 | Impacto |
|---|---|---|
| Frontend | Angular 17 con arquitectura modular por componentes, servicios e interceptores | Facil mantenimiento y evolucion de funcionalidades |
| Backend | NestJS modular por dominios (auth, catalog, orders, notifications) | Separacion de responsabilidades y escalabilidad |
| Base de datos | MongoDB Atlas | Flexibilidad de modelo y bajo costo de entrada |
| Despliegue | GCP + Nginx + PM2 | Disponibilidad publica y operacion continua |
| Calidad tecnica | Lint, build y pruebas automatizadas ejecutadas en CI | Reduccion de regresiones y mayor estabilidad |

### 2.3 Analisis Operativo Detallado

| Proceso operativo | Estado previo | Estado con la solucion | Resultado esperado |
|---|---|---|---|
| Consulta de inventario | Manual y dependiente de atencion directa | Catalogo digital con stock visible y actualizable | Menor tiempo de respuesta |
| Toma de pedidos | Conversacional y no estandarizada | Flujo de carrito + checkout + orden | Mayor trazabilidad |
| Seguimiento de pedidos | Control disperso | Ordenes con estados administrables | Mejor control logistico |
| Comunicacion de novedades | No centralizada | Modulo de noticias/notificaciones | Mayor contacto con clientes |

### 2.4 Analisis Costo-Beneficio

| Componente | Costo estimado inicial | Beneficio principal |
|---|---|---|
| Infraestructura cloud | Bajo / optimizado con free tier | Publicacion real de la aplicacion |
| Base de datos | Bajo / plan gratuito inicial | Persistencia de usuarios, catalogo y ordenes |
| Operacion digital | Baja inversion incremental | Ahorro de tiempo operativo y mayor alcance |
| Evolucion a produccion plena | Costo gradual (dominio, HTTPS, pasarela) | Mayor confianza, conversion y escalabilidad |

### 2.5 Riesgos de Viabilidad y Mitigacion

| Riesgo identificado | Nivel | Mitigacion definida |
|---|---|---|
| Falta de pasarela de pagos en linea | Medio | Integracion en siguiente iteracion con proveedor local |
| Sin HTTPS en fase actual | Medio | Implementar certificado TLS con Let's Encrypt + dominio |
| Crecimiento de trafico sobre free tier | Bajo-Medio | Plan de escalamiento vertical/horizontal en GCP |
| Dependencia de operacion manual en despliegue | Bajo | Evolucion a pipeline CI/CD |

### 2.6 Conclusion del Caso de Negocio
Con base en el analisis tecnico, operativo y economico, el proyecto es viable para lanzamiento controlado. La solucion implementada cumple objetivos del Sprint 3 y presenta una ruta de madurez clara para fase comercial completa.

---

## 3. Resultados de Pruebas de Usabilidad

### 3.1 Protocolo aplicado
Se evaluaron tareas criticas del usuario final y del administrador:

1. Registro e inicio de sesion.
2. Navegacion de catalogo y busqueda.
3. Agregar productos al carrito y actualizar cantidades.
4. Finalizar compra por checkout.
5. Consultar historial de ordenes.
6. (Admin) actualizar stock y estado de orden.

### 3.2 Resultados observados
Hallazgos principales:

- El flujo principal se entiende sin capacitacion extensa.
- Los usuarios completan tareas de compra con una secuencia clara.
- El panel admin permite operacion diaria de inventario y ordenes.
- La experiencia mejora con mensajes de validacion y ayudas visuales.

### 3.3 Analisis de resultados
Los resultados cualitativos son consistentes con el objetivo del sprint: el MVP cumple funcionalmente y es util para pruebas con usuarios reales.

Puntos de mejora priorizados:
- mejorar copy de validaciones en checkout,
- reforzar ayuda contextual para usuarios nuevos,
- ampliar mensajes de estado del sistema en errores de red.

### 3.4 Conclusiones de usabilidad
La usabilidad es suficiente para salida controlada. No se identifican bloqueos funcionales severos; las mejoras pendientes son de optimizacion de experiencia.

---

## 4. Manual de Usuario

### 4.1 Manual para Cliente

#### A. Acceso
1. Ingresar a la URL publica de la aplicacion.
2. Registrar cuenta o iniciar sesion.
3. Opcional: iniciar sesion con Google.

#### B. Compra de productos
1. Ir al catalogo.
2. Usar filtros o buscador.
3. Entrar al detalle del producto.
4. Agregar al carrito.
5. Ajustar cantidades en carrito.
6. Ir a checkout y completar datos.
7. Confirmar orden.

#### C. Seguimiento
1. Ir a la seccion de ordenes.
2. Consultar estado actual de cada pedido.

### 4.2 Manual para Administrador

#### A. Acceso administrativo
1. Iniciar sesion con cuenta de rol admin.
2. Entrar al panel de administracion.

#### B. Operacion diaria
1. Publicar noticias/notificaciones.
2. Revisar inventario y actualizar stock.
3. Consultar ordenes y cambiar su estado.

### 4.3 Cuentas de prueba
- `admin@dentalpitalito.com` / `Admin2024!` (rol admin)
- `doctor@clinicapitalito.com` / `Doctor2024!` (rol cliente)

### 4.4 Recomendaciones de uso
- Actualizar stock diariamente.
- Verificar estado de ordenes en cada jornada.
- Mantener configuracion de correo activa para notificaciones.

---

## 5. Despliegue de la Aplicacion

### 5.1 Estado de despliegue
- Repositorio: https://github.com/caro0616/Deposito-Dental-Virtual-Pitalito
- URL publica: http://136.111.25.86
- Stack de despliegue: GCP Compute Engine + Nginx + PM2 + MongoDB Atlas.

### 5.2 Evaluacion por criterio
| Criterio | Estado | Evidencia |
|---|---|---|
| Despliegue en nube publica | Cumple | Aplicacion accesible desde URL publica |
| Accesibilidad desde internet | Cumple | Catalogo, login y API funcionales |
| Proceso manual seguro | Cumple | Variables en `.env`, PM2, restriccion de IP en Atlas |
| Documentacion del despliegue | Cumple | Guia con pasos, errores reales y soluciones |

### 5.3 Riesgos y mitigacion
- Riesgo: caida de proceso backend.
  - Mitigacion: PM2 con arranque automatico.
- Riesgo: acceso no autorizado a DB.
  - Mitigacion: whitelist de IP en MongoDB Atlas.
- Riesgo: trafico futuro superior al free tier.
  - Mitigacion: plan de escalamiento por fase.

### 5.4 Pendientes tecnicos de produccion
1. Configurar HTTPS (Let's Encrypt).
2. Asociar dominio propio.
3. Automatizar despliegue (CI/CD).

---

## 6. Desarrollo de Codigo - Sprint 3

### 6.1 Cumplimiento funcional del MVP
Se implementaron las funcionalidades esenciales del producto y se validaron los flujos de compra y administracion.

### 6.2 Gestion tecnica del desarrollo
- Uso de Git con flujo por ramas y merges controlados.
- Integracion continua con validaciones de lint/build/tests.
- Correcciones de CI en backend (build, lint y formato cross-platform).

### 6.3 Calidad y pruebas

#### Frontend
- Runner: Karma + ChromeHeadless.
- Cobertura alcanzada en Sprint 3 (ultima ejecucion):
  - Statements: 94.38%
  - Branches: 83.9%
  - Functions: 96.39%
  - Lines: 94.81%

#### Backend
- Runner: Jest.
- Build y lint en verde.
- Cobertura enfocada en logica de negocio (configuracion de `jest.config.ts`) con resultados significativamente superiores al baseline inicial.

### 6.4 Casos de prueba funcionales (historias)
Se documentaron casos por HU para:
- modificacion de cantidades en carrito,
- checkout simplificado,
- gestion de ordenes por administrador.

---

## 7. Seguridad y Buenas Practicas

- Secretos y credenciales fuera del repositorio (`.env`).
- Restriccion de acceso a MongoDB Atlas por IP autorizada.
- Tokenizacion de sesion con JWT.
- Linting + formato automatizado para mantener consistencia de codigo.

---

## 8. Plan de Continuidad (Sprint 4)

1. Integrar pasarela de pagos.
2. Activar HTTPS y dominio propio.
3. Mejorar UX de formularios y mensajes de error.
4. Extender pruebas de integracion end-to-end.
5. Automatizar despliegue continuo.

---

## 9. Evidencias y Enlaces

- Repositorio: https://github.com/caro0616/Deposito-Dental-Virtual-Pitalito
- Aplicacion desplegada: http://136.111.25.86
- Viabilidad detallada: `Seccion-6-Viabilidad.md`
- Evaluacion de despliegue: `EVALUACION-DESPLIEGUE.md`
- Casos de prueba por historia: `docs/CASOS_PRUEBA.md`
- Practicas de calidad: `docs/QUALITY.md`

---

## 10. Conclusion General del Sprint 3
Sprint 3 cierra con un MVP funcional, desplegado y verificable, con evidencia tecnica de calidad y una ruta clara de evolucion. El proyecto se considera listo para fase de adopcion controlada con usuarios reales y mejora continua orientada a produccion completa.
