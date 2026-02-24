Actividad 1.2: Pruebas Funcionales

A continuación, se presentan los casos de prueba realizados para verificar el correcto funcionamiento del sistema de encuestas.

| Caso      | Descripción                                   | Resultado Obtenido                                                                                                    |
| --------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **CP-01** | Crear una encuesta válida                     | La encuesta se crea correctamente y el sistema redirige a la página de votación correspondiente.                      |
| **CP-02** | Crear encuesta con texto menor a 3 caracteres | Al ingresar un texto con menos de 3 caracteres, el sistema muestra el mensaje de error: **“Escribe algo más largo”**. |
| **CP-03** | Votar “SI” en una encuesta                    | Al seleccionar la opción **“SI”**, el contador de votos incrementa correctamente.                                     |
| **CP-04** | Votar “NO” en una encuesta                    | Al seleccionar la opción **“NO”**, el contador de votos incrementa correctamente.                                     |
| **CP-05** | Listar todas las encuestas                    | En la sección **“Ver Respuestas de Encuestas”** se muestra el listado completo de todas las encuestas registradas.    |
| **CP-06** | Probar SQL Injection: `' OR '1'='1`           | Al intentar la inyección SQL, el sistema muestra el mensaje **“Error raro”** y no permite crear la encuesta.          |

Actividad 2.1: Análisis del Backend (Java / Spring Boot)

A continuación, se identifican los principales problemas y anti-patrones encontrados en el archivo del backend, junto con su justificación y el impacto que pueden generar en el sistema.

| Categoría             | Anti-Patrón                                         | Líneas de Código                           | Justificación del Problema                                                                                                                              |
| --------------------- | --------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Seguridad**         | SQL Injection (concatenación SQL)                   | 41, 78, 101–105, 109                       | La construcción de consultas mediante concatenación permite la ejecución de código malicioso y compromete la seguridad de la base de datos.             |
| **Seguridad**         | Credenciales hardcodeadas                           | 16–18                                      | Las credenciales están expuestas en el código fuente, lo que representa un riesgo de seguridad y dificulta el despliegue en diferentes entornos.        |
| **Arquitectura**      | Falta de capas (Service, Repository)                | Todo el archivo                            | Tener toda la lógica dentro del controlador dificulta el mantenimiento, las pruebas unitarias y la escalabilidad del proyecto.                          |
| **SOLID**             | Violación del principio SRP (Single Responsibility) | El controlador realiza todas las funciones | El controlador maneja múltiples responsabilidades: validación de datos, lógica de negocio, acceso a la base de datos y construcción de respuestas HTTP. |
| **Clean Code**        | Código duplicado (validaciones)                     | 33, 60, 75, 90, 96                         | Existen validaciones repetidas en varios métodos, lo que aumenta el riesgo de errores y dificulta el mantenimiento.                                     |
| **Manejo de errores** | Uso de `printStackTrace()` y `return null`          | 51–53, 66–68, 82–84, 112–114               | No se proporciona información clara al cliente ni un manejo adecuado de excepciones, lo que afecta la trazabilidad y la experiencia del usuario.        |
| **Tipado**            | Uso de `Map` genérico en lugar de DTOs              | 30, 46, 72, 87                             | El uso de estructuras genéricas sin tipado fuerte reduce la claridad del código y aumenta la probabilidad de errores.                                   |
| **Rendimiento**       | Conexión a BD recreada en cada solicitud            | 20–27 (método `jdbc()`)                    | Crear una nueva conexión en cada llamada consume muchos recursos y afecta negativamente el rendimiento del sistema.                                     |

## Actividad 2.2: Análisis del Frontend (Angular)

| Categoría   | Anti-Patrón                          | Líneas de Código | Justificación / Problema |
|------------|--------------------------------------|------------------|---------------------------|
| Seguridad  | URL de API hardcodeada               | crear.component.ts: 18<br>encuesta.component.ts: 17<br>respuestas.component.ts: 25 | Las URLs de la API están hardcodeadas en múltiples componentes, lo que dificulta el mantenimiento y puede causar problemas de seguridad. |
| Arquitectura | Uso directo de HttpClient           | crear.component.ts: 22<br>encuesta.component.ts: 38<br>respuestas.component.ts: 25 | El acceso a datos está acoplado directamente en los componentes, lo cual no cumple con el principio de responsabilidad única y dificulta el mantenimiento. |
| Arquitectura | Falta de servicios                  | Todos los componentes | No hay servicios para manejar la lógica de negocio y el acceso a datos, lo que genera código duplicado. |
| SOLID      | Violación del principio SRP          | encuesta.component.ts: 27-29 | El componente maneja tanto la lógica de presentación como la lógica de negocio. |
| Clean Code | Uso excesivo de `any`                | crear.component.ts: 14-16<br>encuesta.component.ts: 13-17<br>respuestas.component.ts: 13-15 | Falta de tipos e interfaces definidas, lo que reduce la seguridad de tipos y la mantenibilidad. |
| Clean Code | Manipulación directa del DOM         | home.component.ts: 18<br>crear.component.ts: 29<br>encuesta.component.ts: 45 | Uso de `document.getElementById` e `innerHTML` en lugar de los mecanismos de data binding de Angular. |
| Rendimiento | Polling manual                      | encuesta.component.ts: 27-29 | Uso de `setInterval` para actualizaciones periódicas en lugar de WebSockets o Server-Sent Events. |