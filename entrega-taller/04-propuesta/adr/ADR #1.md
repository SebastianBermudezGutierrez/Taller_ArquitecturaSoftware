# ADR-001: Decisión sobre Descomposición en Microservicios

## Estado
Propuesto

## Contexto

El sistema actual concentra múltiples responsabilidades en un único backend
monolítico, incluyendo gestión de encuestas, registro de votos y configuración
de infraestructura. Esto genera:

- Alto acoplamiento
- Dificultad para escalar componentes específicos
- Problemas de mantenibilidad
- Despliegues riesgosos (todo se actualiza junto)

Se requiere una separación basada en dominios de negocio (Bounded Contexts).

---

## Decisión

Se adoptará una arquitectura basada en microservicios,
dividida en los siguientes **Bounded Contexts**:

---

### 1️⃣ Survey Management Context (survey-service)

**Justificación:**  
La gestión de encuestas es un dominio de negocio distinto con sus propias reglas
de validación y ciclo de vida.

**Responsabilidades:**
- Creación de encuestas
- Lectura de encuestas
- Actualización
- Eliminación
- Gestión de estado

**Datos:**
- id
- pregunta
- fecha_creacion
- estado

---

### 2️⃣ Voting Context (voting-service)

**Justificación:**  
El proceso de votación y conteo de resultados tiene diferentes requisitos de
consistencia y escalabilidad.

**Responsabilidades:**
- Registro de votos
- Cálculo de resultados
- Estadísticas
- (Futuro) Asociación con usuarios

**Datos:**
- survey_id
- opcion
- timestamp
- user_id (futuro)

---

### 3️⃣ Gateway Context (api-gateway)

**Justificación:**  
Se requiere un punto centralizado para manejar preocupaciones transversales.

**Responsabilidades:**
- Autenticación
- Rate limiting
- Routing
- Logging
- Seguridad

---

## Justificación Técnica

### Escalabilidad Independiente
El servicio de votación puede escalar horizontalmente durante picos de tráfico
sin afectar la gestión de encuestas.

### Separación de Datos
Cada servicio maneja sus propias tablas y base de datos,
evitando acoplamiento a nivel de persistencia.

### Despliegue Independiente
Actualizaciones en la lógica de encuestas no impactan el servicio de votación.

---

