# ADR-002: Decisión Técnica sobre Stack Tecnológico

## Estado
Propuesto

## Contexto

El sistema actual utiliza SQL crudo dentro del controlador,
configuración hardcodeada y comunicación directa sin una estrategia clara
de integración entre servicios.

Se requiere definir un stack tecnológico consistente que:

- Mejore la mantenibilidad
- Aumente la seguridad
- Permita escalabilidad
- Facilite integración entre microservicios

---

## Decisión

Se adoptan las siguientes tecnologías:

---

## 1️⃣ Persistencia: Spring Data JPA + Hibernate

**Justificación:**

- Reemplaza el SQL crudo actual con un ORM robusto
- Evita vulnerabilidades de inyección SQL
- Proporciona caché de primer nivel
- Gestión automática de esquemas
- Integración nativa con Spring Boot

**Beneficios:**

- Type safety
- Reducción de código boilerplate
- Migraciones automáticas
- Mejor mantenibilidad
- Integración con validaciones mediante anotaciones

---

## 2️⃣ Comunicación entre Servicios: REST + Spring Cloud OpenFeign

**Justificación:**

- Sincronización simple para requerimientos en tiempo real
- Fácil implementación dentro del ecosistema Spring
- Cliente declarativo con bajo acoplamiento

**Alternativa considerada:**
Mensajería asíncrona (RabbitMQ)

**Motivo de descarte:**
Actualmente introduce complejidad innecesaria
dado que el sistema no requiere procesamiento eventual ni eventos distribuidos complejos.

---

## 3️⃣ API Gateway: Spring Cloud Gateway

**Justificación:**

- Integración nativa con Spring Boot
- Soporte para circuit breakers
- Soporte para rate limiting
- Filtros personalizables
- Routing dinámico basado en configuración

**Configuración definida:**

- Routing basado en paths (`/api/surveys/**`, `/api/votes/**`)
- Filtros para autenticación JWT
- Logging centralizado
- Control de tráfico

---
