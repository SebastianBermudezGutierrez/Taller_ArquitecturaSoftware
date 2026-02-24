## Actividad 3.1 – Propuesta de Patrones de Arquitectura

| Problema Actual | Patrón Sugerido | Implementación | Justificación |
|---|---|---|---|
| Todo en un controlador | Layered Architecture / MVC | Controller → Service → Repository | Separar responsabilidades: `EncuestaController.java:13-116` contiene lógica de negocio, acceso a datos y validaciones mezcladas. |
| SQL directo en controlador | Repository Pattern | JPA/Hibernate + Spring Data | `EncuestaController.java:41,63,78,101,104` contiene SQL concatenado vulnerable a inyección. |
| Maps genéricos | DTO Pattern + Entity | `EncuestaDTO`, `VotoRequest`, etc. | `EncuestaController.java:30,57,72,87` usa `Map` sin tipo seguro y sin validación. |
| Configuración hardcodeada | Externalized Configuration | `application.yml` + Environment | `EncuestaController.java:16-18` contiene credenciales hardcodeadas. |
| HttpClient en componentes | Service Layer (Angular) | `EncuestaService` injectable | `crear.component.ts:21` inyecta `HttpClient` directamente en el componente, acoplando la lógica de comunicación. |
| Manejo de errores pobre | Global Exception Handler | `@ControllerAdvice` + `ResponseEntity` | `EncuestaController.java:50,65,80,111` solo usa `printStackTrace()`, sin respuestas HTTP estructuradas. |


## Actividad 3.2 – Tabla de Mejoras Clean Code

| Problema Actual (Archivo + Línea) | Propuesta de Mejora | Snippet de Código |
|---|---|---|
| EncuestaController.java:34 Variable `r` no descriptiva | Renombrar a `response` | ```java\n// Antes:\nMap r = new HashMap();\n// Después:\nMap response = new HashMap();\n``` |
| EncuestaController.java:46 Variable `resp` no descriptiva | Renombrar a `surveyResponse` | ```java\n// Antes:\nMap resp = new HashMap();\n// Después:\nMap surveyResponse = new HashMap();\n``` |
| EncuestaController.java:50 Variable `e` genérica | Renombrar a `exception` | ```java\n// Antes:\ncatch (Exception e) {\n// Después:\ncatch (Exception exception) {\n``` |
| crear.component.ts:28 Variable `x` sin significado | Renombrar a `messageElement` | ```ts\n// Antes:\nconst x = document.getElementById('msg');\n// Después:\nconst messageElement = document.getElementById('msg');\n``` |
| encuesta.component.ts:44 Variable `t` ambigua | Renombrar a `titleElement` | ```ts\n// Antes:\nconst t = document.getElementById('tituloEncuesta');\n// Después:\nconst titleElement = document.getElementById('tituloEncuesta');\n``` |
| encuesta.component.ts:53 Parámetro `v` no descriptivo | Renombrar a `vote` | ```ts\n// Antes:\nvotar(v: any) {\n// Después:\nvotar(vote: string) {\n``` |
| EncuestaController.java:30-54 Método `crear()` muy largo | Extraer a métodos pequeños | ```java\n@PostMapping(\"/crear\")\npublic Map crear(@RequestBody Map body) {\n    try {\n        validateSurveyRequest(body);\n        String pregunta = body.get(\"pregunta\").toString();\n        Integer surveyId = insertSurvey(pregunta);\n        return createSurveyResponse(surveyId, pregunta);\n    } catch (ValidationException e) {\n        return createErrorResponse(e.getMessage());\n    }\n}\n``` |
| EncuestaController.java:87-115 Método `votar()` muy largo | Extraer lógica de validación y voto | ```java\n@PostMapping(\"/votar\")\npublic Map votar(@RequestBody Map body) {\n    try {\n        validateVoteRequest(body);\n        Integer id = Integer.valueOf(body.get(\"id\").toString());\n        String vote = body.get(\"voto\").toString();\n        processVote(id, vote);\n        return getSurveyById(id);\n    } catch (ValidationException e) {\n        return createErrorResponse(e.getMessage());\n    }\n}\n``` |
| EncuestaController.java:33,60,75,90 Validaciones duplicadas | Crear clase `SurveyValidator` centralizada | ```java\n@Component\npublic class SurveyValidator {\n    public static void validateSurveyRequest(Map body) {\n        if (body == null) {\n            throw new ValidationException(\"Request vacío\");\n        }\n    }\n}\n``` |
| crear.component.ts:26-31 Validación repetida | Mover a método privado | ```ts\nprivate validateQuestion(): boolean {\n  return this.pregunta && this.pregunta.toString().trim().length >= 3;\n}\n``` |
| EncuestaController.java:50-53 Retorno `null` en catch | Usar excepciones personalizadas | ```java\npublic class ValidationException extends RuntimeException {\n    public ValidationException(String message) {\n        super(message);\n    }\n}\n``` |
| EncuestaController.java:65-68 Retorno `null` en lugar de error | Manejo con `@ExceptionHandler` | ```java\n@ExceptionHandler(ValidationException.class)\n@ResponseStatus(HttpStatus.BAD_REQUEST)\npublic Map handleValidationException(ValidationException e) {\n    Map response = new HashMap();\n    response.put(\"error\", e.getMessage());\n    return response;\n}\n``` |
| EncuestaController.java:15 Comentario de anti-patrón | Eliminar comentario y usar configuración externa | ```java\n@Value(\"${database.url}\")\nprivate String databaseUrl;\n``` |
| EncuestaController.java:40 SQL concatenado (vulnerabilidad) | Usar `PreparedStatement` | ```java\nprivate static final String INSERT_SURVEY_SQL =\n    \"INSERT INTO encuestas(pregunta, si_count, no_count) VALUES (?, 0, 0)\";\njdbc().update(INSERT_SURVEY_SQL, pregunta);\n``` |
| EncuestaController.java:16-18 Configuración hardcodeada | Externalizar a `application.properties` | ```properties\ndatabase.url=jdbc:postgresql://db:5432/encuestas\ndatabase.username=espagueti\ndatabase.password=espagueti\n``` |
| EncuestaController.java:78,101,104 SQL concatenado en consultas | Usar parámetros preparados | ```java\nprivate static final String SELECT_SURVEY_BY_ID_SQL =\n    \"SELECT id, pregunta, si_count, no_count FROM encuestas WHERE id = ?\";\nreturn jdbc().queryForMap(SELECT_SURVEY_BY_ID_SQL, id);\n``` |
| crear.component.ts:18 URL hardcodeada | Mover a `environment` | ```ts\nexport const environment = {\n  production: false,\n  apiUrl: 'http://localhost:8080'\n};\n``` |
| encuesta.component.ts:18 URL duplicada | Usar servicio centralizado | ```ts\n@Injectable({ providedIn: 'root' })\nexport class SurveyService {\n  private apiUrl = environment.apiUrl;\n\n  getSurvey(id: number) {\n    return this.http.get(`${this.apiUrl}/encuesta/${id}`);\n  }\n}\n``` |