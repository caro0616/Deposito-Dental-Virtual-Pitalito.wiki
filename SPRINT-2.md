# SEGUNDA VERSION DEL CASO DE NEGOCIO

## 4. Finanzas
### 4.1 Presupuesto Pre-Operación

| RUBROS                         | UNIDAD        | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|--------------------------------|--------------|---------------|----------|----------|
| PERSONAL (Desarrolladores)     | Persona/mes  | $800.000      | 5        | $4.000.000 |
| EQUIPOS (Computadores)         | Unidad       | $2.000.000    | 2        | $4.000.000 |
| LICENCIAS / ACTIVOS DIGITALES  | Mensual      | $50.000       | 3        | $150.000 |
| TRANSPORTE                     | Mensual      | $100.000      | 2        | $200.000 |
| REGISTRO DE PROPIEDAD INTELECTUAL | Proceso   | $300.000      | 1        | $300.000 |
| PUBLICIDAD                     | Campaña      | $250.000      | 1        | $250.000 |
| **TOTAL**                      |              |               |          | **$8.900.000** |

### 4.2 Presupuesto de la Operación
#### 4.2.1 Costos Fijos

| Rubro                           | Valor mensual |
|---------------------------------|--------------|
| Hosting y servidor              | $40.000      |
| Dominio web                     | $10.000      |
| Mantenimiento de la plataforma  | $200.000     |
| Servicios (internet, energía)   | $100.000     |
| Licencias de software           | $50.000      |
| Publicidad básica digital       | $100.000     |
| **Total**                       | **$500.000** |

#### 4.2.2 Costos Variables

| Rubro                              | Valor por unidad o cliente |
|------------------------------------|----------------------------|
| Comisión por transacción           | $1.000                     |
| Costos de envío (promedio)         | $8.000                     |
| Empaque de productos               | $2.000                     |
| Pasarela de pago (comisión)        | $1.500                     |
| Soporte por cliente                | $1.000                     |

**Nota:** Los valores son estimaciones basadas en costos promedio del mercado colombiano para una plataforma digital en etapa MVP.

## 5. Riesgos
### 5.1 Inventario de Riesgos

| Código | Riesgo                         | Descripción |
|--------|--------------------------------|------------|
| R1     | Falla del servidor             | Interrupción del servicio por caída del hosting o fallas eléctricas que afecten la disponibilidad de la plataforma |
| R2     | Inventario desactualizado      | Diferencias entre el stock real y el registrado en el sistema que pueden generar ventas sin disponibilidad |
| R3     | Error en el proceso de pago    | Fallos en la integración con la pasarela de pago que impidan completar transacciones |
| R4     | Fallas en autenticación        | Problemas en el login (incluyendo Google) que impidan el acceso de usuarios |
| R5     | Pérdida de información         | Eliminación o corrupción de datos por errores del sistema o falta de respaldos |
| R6     | Baja adopción del sistema      | Los clientes continúan usando WhatsApp y no migran a la plataforma |
| R7     | Problemas de usabilidad        | Interfaz poco intuitiva que dificulta la navegación o el proceso de compra |
| R8     | Errores en el carrito          | Cálculos incorrectos en totales o cantidades que afectan la compra |
| R9     | Fallas en el despliegue        | Errores al subir nuevas versiones que afecten el funcionamiento del sistema |
| R10    | Problemas de conectividad      | Usuarios con mala conexión que no puedan usar correctamente la plataforma |

### 5.2 Matriz de Probabilidad e Impacto

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Seguro** | <kbd>🟢 Bajo</kbd> | <kbd>🟡 Mod</kbd> | <kbd>🟠 Alto</kbd> | <kbd>🔴 Extr</kbd> | <kbd>🔴 Extr</kbd> |
| **Muy Probable** | <kbd>🟢 Mín</kbd> | <kbd>🟢 Bajo</kbd> **R7** | <kbd>🟡 Mod</kbd> **R2, R8** | <kbd>🟡 Mod</kbd> **R3** | <kbd>🔴 Extr</kbd> |
| **Posible** | <kbd>🟢 Mín</kbd> | <kbd>🟢 Bajo</kbd> **R10** | <kbd>🟡 Mod</kbd> **R4** | <kbd>🟡 Mod</kbd> **R6** | <kbd>🟠 Alto</kbd> **R5** |
| **Poco Probable** | <kbd>🟢 Mín</kbd> | <kbd>🟢 Bajo</kbd> | <kbd>🟢 Bajo</kbd> **R9** | <kbd>🟡 Mod</kbd> **R1** | <kbd>🟠 Alto</kbd> |
| **Raro** | <kbd>🟢 Mín</kbd> | <kbd>🟢 Mín</kbd> | <kbd>🟢 Bajo</kbd> | <kbd>🟡 Mod</kbd> | <kbd>🟠 Alto</kbd> |

### 5.3 Matriz RACI

| Actividad de gestión de riesgos     | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder | Equipo de Desarrollo |
|------------------------------------|:------------------:|:-----------------:|:--------------:|:-----------:|:--------------------:|
| **1. Identificar riesgos**          | A                  | R                 | C              | I           | C                    |
| **2. Analizar riesgos**             | A                  | R                 | R              | I           | C                    |
| **3. Evaluar impacto y probabilidad** | A               | R                 | R              | I           | C                    |
| **4. Definir estrategias de mitigación** | A            | R                 | R              | C           | C                    |
| **5. Implementar acciones de mitigación** | I           | R                 | A              | I           | R                    |
| **6. Monitorear riesgos**           | A                  | R                 | C              | I           | C                    |
| **7. Comunicar riesgos**            | A                  | R                 | C              | I           | I                    |

### 5.4 Estrategias de Mitigación

Después de identificar y analizar los riesgos del proyecto, se establecen las siguientes estrategias de mitigación:

| Código | Riesgo                         | Estrategia de mitigación |
|--------|--------------------------------|--------------------------|
| R1     | Falla del servidor             | Implementar servicios de hosting confiables con alta disponibilidad y realizar copias de seguridad periódicas. |
| R2     | Inventario desactualizado      | Sincronizar automáticamente el stock y validar disponibilidad antes de cada compra. |
| R3     | Error en el proceso de pago    | Integrar pasarelas de pago confiables y realizar pruebas constantes del flujo de pago. |
| R4     | Fallas en autenticación        | Validar correctamente tokens y sesiones; implementar manejo de errores en login. |
| R5     | Pérdida de información         | Realizar backups automáticos diarios y almacenamiento seguro en la nube. |
| R6     | Baja adopción del sistema      | Capacitar a usuarios, ofrecer soporte inicial y promover el uso mediante incentivos. |
| R7     | Problemas de usabilidad        | Realizar pruebas de usuario y mejorar la interfaz según retroalimentación. |
| R8     | Errores en el carrito          | Validar cálculos en frontend y backend; realizar pruebas funcionales constantes. |
| R9     | Fallas en el despliegue        | Implementar entornos de prueba (staging) antes de pasar a producción. |
| R10    | Problemas de conectividad      | Optimizar la aplicación para bajo consumo de datos y manejar errores de red. |

## 6. Desarrollo de código

El Sprint 2 se enfocó en la implementación de funcionalidades clave relacionadas con el flujo de pedidos y compra dentro del sistema “Depósito Dental Virtual Pitalito”, consolidando un MVP funcional.

---

| Desarrollo Sprint 2 | |
| :--- | :--- |
| **Cumplimiento funcional** | • Las historias de usuario planificadas para el Sprint 2 fueron implementadas en el MVP, incluyendo funcionalidades como historial de pedidos, estado del pedido, confirmación de compra y selección de método de pago.<br>• El sistema permite al usuario completar el flujo básico de compra de manera funcional.<br>• Se validó el correcto funcionamiento mediante pruebas manuales, evidenciando el cumplimiento de los criterios de aceptación en la mayoría de los casos.<br>• Algunas funcionalidades presentan oportunidades de mejora, las cuales fueron registradas en el backlog como bugs y mejoras. |
| **Gestión técnica del desarrollo** | • Se utilizó Git como sistema de control de versiones, permitiendo la colaboración entre los integrantes del equipo.<br>• Se gestionaron ramas para el desarrollo de funcionalidades y se realizaron integraciones progresivas al repositorio principal.<br>• El repositorio contiene el código fuente del MVP, organizado por módulos (frontend y backend).<br>• Se realizaron commits frecuentes que evidencian el avance del desarrollo durante el sprint.<br>• Se utilizaron buenas prácticas básicas como control de versiones, organización del código y seguimiento de tareas mediante GitHub Projects. |