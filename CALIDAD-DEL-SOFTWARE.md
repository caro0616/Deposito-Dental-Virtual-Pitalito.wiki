# Calidad del Software

La calidad del software es un pilar fundamental en el desarrollo del Depósito Dental Virtual Pitalito. Para garantizar mantenibilidad, escalabilidad, seguridad y consistencia en el código, el proyecto adopta estándares formales de nombramiento, herramientas de análisis estático, estrategias de control de versiones y automatización mediante integración continua.

---

# 1. Estándares de Nombramiento

## 1.1 Estándar Adoptado

El proyecto adopta los estándares oficiales recomendados por la comunidad del framework y lenguaje utilizados en el desarrollo (JavaScript/TypeScript y Vue, si aplica). Específicamente:

- **Variables y funciones:** camelCase  
- **Clases y componentes:** PascalCase  
- **Constantes globales:** UPPER_SNAKE_CASE  
- **Archivos de componentes:** PascalCase.vue  
- **Archivos utilitarios o servicios:** camelCase.ts  
- **Carpetas:** kebab-case  
- **Interfaces y tipos (TypeScript):** PascalCase  
- **DTOs:** Sufijo `DTO` (Ej: CreateProductDTO)

## 1.2 Justificación

Se adopta este estándar porque:

- Es el recomendado por la documentación oficial de JavaScript y TypeScript.
- Es consistente con las guías de estilo de Vue.
- Es ampliamente reconocido por la comunidad.
- Mejora la legibilidad y mantenibilidad.
- Reduce ambigüedad en el código.
- Facilita el trabajo colaborativo.

Seguir estándares reconocidos evita convenciones arbitrarias y asegura que nuevos desarrolladores puedan integrarse fácilmente al proyecto.

## 1.3 Referencias

- ECMAScript Language Specification
- TypeScript Handbook – Microsoft
- Vue Style Guide – Official Documentation
- Clean Code – Robert C. Martin

---

# 2. Análisis Estático de Código

## 2.1 Herramientas Utilizadas

El proyecto utiliza:

- **ESLint** como herramienta principal de análisis estático.
- **Prettier** como formateador automático de código.
- (Opcional adicional si lo implementan) **TypeScript Strict Mode** para tipado estricto.

## 2.2 Configuración

ESLint se configura en modo recomendado por la comunidad:

- eslint:recommended
- plugin:@typescript-eslint/recommended
- plugin:vue/vue3-recommended (si aplica)

Se habilita:

- Detección de variables no usadas.
- Prohibición de `any` en TypeScript.
- Reglas estrictas de igualdad (`===`).
- Validación de convenciones de nombramiento.
- Reglas para evitar código muerto.

Prettier se integra con ESLint para:

- Corregir automáticamente formato.
- Unificar estilo.
- Eliminar errores estéticos.

## 2.3 Justificación

Se elige ESLint porque:

- Es el estándar de facto en proyectos JavaScript/TypeScript.
- Tiene amplio soporte comunitario.
- Permite personalización avanzada.
- Puede integrarse en pipelines de CI.

Se elige Prettier porque:

- Automatiza formato.
- Reduce discusiones sobre estilo.
- Aumenta consistencia.
- Soporta corrección automática.

## 2.4 Enforcement de Estándares

Las reglas de ESLint refuerzan:

- Convenciones de nombramiento.
- Estructura de funciones.
- Uso correcto de tipos.
- Buenas prácticas del framework.

Prettier corrige automáticamente:

- Espaciado
- Identación
- Uso de comillas
- Longitud de línea

Esto garantiza que el estándar no sea solo teórico, sino aplicado automáticamente en el proyecto.

---

# 3. Estrategia de Branching

## 3.1 Estrategia Adoptada: GitHub Flow

Se adopta **GitHub Flow** por su simplicidad y efectividad en proyectos ágiles.

### Flujo de trabajo:

1. Rama principal: `main`
2. Cada nueva funcionalidad se desarrolla en una rama:
   - feature/nombre-funcionalidad
3. Se crea Pull Request hacia `main`
4. Se ejecuta pipeline automático
5. Se requiere aprobación de revisión de pares
6. Solo se fusiona si el pipeline está en estado "green"

## 3.2 Justificación

Se selecciona GitHub Flow porque:

- Es simple y fácil de mantener.
- Se adapta bien a equipos pequeños.
- Facilita integración continua.
- Reduce complejidad innecesaria frente a GitFlow.

---

# 4. Integración Continua (CI/CD)

## 4.1 Pipeline de Calidad

Se implementa un pipeline de integración continua utilizando GitHub Actions.

El pipeline ejecuta automáticamente:

- Instalación de dependencias
- Análisis estático con ESLint
- Verificación de formato con Prettier
- Compilación del proyecto
- (Opcional) Ejecución de pruebas unitarias

## 4.2 Política de Protección de Ramas

La rama `main` está protegida con:

- Requerimiento de Pull Request
- Revisión obligatoria por al menos un compañero
- Pipeline obligatorio en estado "success"
- Bloqueo de merge si falla el análisis

## 4.3 Justificación

La integración continua:

- Detecta errores tempranamente.
- Evita que código defectuoso llegue a producción.
- Mantiene la estabilidad del proyecto.
- Aumenta la disciplina del equipo.

---

# 5. Seguridad y Análisis de Vulnerabilidades

## 5.1 Herramientas Utilizadas

- GitHub Dependabot
- npm audit
- (Opcional adicional) Snyk

## 5.2 Funcionalidad

Estas herramientas permiten:

- Detectar dependencias vulnerables.
- Alertar sobre riesgos de seguridad.
- Sugerir actualizaciones automáticas.
- Generar reportes de seguridad.

## 5.3 Justificación

El uso de herramientas de seguridad:

- Reduce riesgo de ataques.
- Mantiene dependencias actualizadas.
- Cumple buenas prácticas de desarrollo seguro.
- Protege información del negocio y de los clientes.

