# IAService

## 1. Información general

IAService es el microservicio encargado de proporcionar las funcionalidades de inteligencia artificial dentro de Nootra.

Su propósito es permitir que los estudiantes interactúen con un asistente mediante conversaciones, conservando el historial de mensajes y el contexto necesario para dar continuidad a sus consultas.

El servicio administra las conversaciones y sus mensajes, procesa las preguntas de los usuarios, se comunica con un proveedor externo de inteligencia artificial y registra métricas relacionadas con el consumo de tokens y los tiempos de respuesta.

La integración con el proveedor se realiza mediante OpenRouter, utilizando su modalidad gratuita. Esta separación permite mantener la lógica de conversaciones de Nootra independiente de la implementación específica del proveedor o del modelo utilizado.

### Información del servicio

| Propiedad | Valor |
|---|---|
| Nombre | IAService |
| Lenguaje | Python |
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Base de datos | PostgreSQL |
| Caché / infraestructura compartida | Redis |
| Comunicación externa | HTTPX asíncrono |
| Proveedor de IA | OpenRouter |
| Autenticación | JWT Bearer |
| Validación | Pydantic |
| Limitación de solicitudes | SlowAPI |
| Documentación interactiva | `/docs` |
| Documentación alternativa | `/redoc` |

## 2. Responsabilidades principales

IAService concentra las funcionalidades relacionadas con la asistencia mediante inteligencia artificial.

Sus responsabilidades se dividen en dos recursos principales.

### 2.1 Conversaciones

Permite administrar las conversaciones que mantiene cada usuario con el asistente.

Las operaciones disponibles incluyen:

- Crear conversaciones.
- Consultar conversaciones activas.
- Consultar conversaciones archivadas.
- Consultar conversaciones favoritas.
- Obtener una conversación individual.
- Actualizar información de una conversación.
- Eliminar conversaciones.
- Marcar o desmarcar conversaciones como favoritas.
- Archivar o desarchivar conversaciones.

Cada conversación mantiene información relacionada con su propietario, título, estado y estadísticas de uso.

### 2.2 Mensajes

Los mensajes representan las interacciones entre el usuario y el asistente dentro de una conversación.

El servicio permite:

- Consultar el historial de mensajes.
- Obtener un mensaje individual.
- Enviar preguntas al proveedor de inteligencia artificial.
- Almacenar las respuestas recibidas.
- Actualizar información de los mensajes.
- Eliminar mensajes.
- Registrar calificaciones y valoraciones de utilidad.
- Mantener estadísticas relacionadas con tokens y tiempos de respuesta.

## 3. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python | Lenguaje de programación |
| FastAPI | Framework para construir la API |
| SQLAlchemy | ORM para acceso a datos |
| PostgreSQL | Persistencia de conversaciones y mensajes |
| Redis | Infraestructura compartida de caché |
| PyJWT | Validación de tokens JWT |
| Pydantic | Validación y serialización de datos |
| HTTPX | Comunicación HTTP asíncrona con el proveedor |
| SlowAPI | Limitación de solicitudes |
| Uvicorn | Servidor ASGI |

## 4. Arquitectura de integración con inteligencia artificial

IAService funciona como intermediario entre Nootra y el proveedor externo de inteligencia artificial.

Esta separación permite que el resto de la plataforma interactúe con una API propia, sin depender directamente de la estructura de solicitudes o respuestas de OpenRouter.

El flujo general de una consulta es el siguiente:

```mermaid
flowchart TD
    A["Usuario"] --> B["Cliente de Nootra"]
    B --> C["IAService"]
    C --> D["Validación JWT"]
    D --> E["Verificar conversación y propietario"]
    E --> F["Obtener historial"]
    F --> G["Preparar contexto y consulta"]
    G --> H["Cliente HTTPX"]
    H --> I["OpenRouter"]
    I --> H
    H --> J["Procesar respuesta y métricas"]
    J --> K["Guardar mensaje en PostgreSQL"]
    K --> L["Actualizar estadísticas de conversación"]
    L --> B
    B --> A
```

### 4.1 Proveedor externo

La comunicación con el proveedor se realiza mediante HTTPX de manera asíncrona.

La configuración permite establecer:

- URL del proveedor.
- Modelo de inteligencia artificial.
- Clave de autenticación.
- Instrucciones del sistema.
- Instrucciones adicionales de seguridad.

El servicio utiliza OpenRouter Free, pero el proveedor y el modelo configurados pueden cambiar mediante la configuración del entorno.

Por esta razón, no debe asumirse que existe un modelo fijo ni que la modalidad gratuita garantiza disponibilidad permanente.

### 4.2 Preparación del contexto

Antes de enviar una consulta, el servicio prepara los mensajes que conforman el contexto de la conversación.

El historial utiliza los roles:

- `user`: mensajes enviados por el usuario.
- `assistant`: respuestas del asistente.

También se incorpora un mensaje de sistema que contiene las instrucciones generales del asistente.

La consulta actual se procesa por separado y se integra al contexto enviado al proveedor.

## 5. Autenticación y autorización

Todos los endpoints de IAService requieren autenticación mediante JWT Bearer.

El cliente debe enviar el token en el encabezado:

```http
Authorization: Bearer <ACCESS_TOKEN>
```

El servicio utiliza `HTTPBearer` y la dependencia `get_current_user` para validar las credenciales y obtener el identificador UUID del usuario autenticado.

La validación contempla:

- Firma del token.
- Algoritmo de firma.
- Emisor (`issuer`).
- Audiencia (`audience`).
- Expiración (`exp`), cuando está presente.
- Identificador del usuario mediante el claim `sub`.

El servicio no emite ni renueva tokens. Esa responsabilidad corresponde a AuthService.

### 5.1 Aislamiento de información

Las conversaciones y mensajes se consultan considerando el identificador del usuario autenticado.

Antes de realizar operaciones sobre una conversación, el servicio verifica que pertenezca al usuario correspondiente.

Las consultas y modificaciones de mensajes también comprueban su asociación con la conversación indicada.

Esto evita que un usuario pueda consultar o modificar conversaciones y mensajes pertenecientes a otras cuentas.

## 6. API de conversaciones (Conversations)

El módulo de conversaciones cuenta con nueve endpoints.

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/conversations` | Crear una conversación. |
| GET | `/conversations` | Consultar conversaciones activas. |
| GET | `/conversations/archived` | Consultar conversaciones archivadas. |
| GET | `/conversations/favorites` | Consultar conversaciones favoritas. |
| GET | `/conversations/{conversation_id}` | Obtener una conversación específica. |
| PUT | `/conversations/{conversation_id}` | Actualizar una conversación. |
| DELETE | `/conversations/{conversation_id}` | Eliminar una conversación. |
| POST | `/conversations/{conversation_id}/favorite` | Alternar el estado de favorito. |
| POST | `/conversations/{conversation_id}/archive` | Alternar el estado de archivado. |

### 6.1 Crear una conversación

**Endpoint**

```http
POST /conversations
```

Permite crear una conversación asociada al usuario autenticado.

El cuerpo de la solicitud contiene el título de la conversación.

El título debe tener al menos un carácter.

**Respuesta exitosa:** `201 Created`.

### 6.2 Consultar conversaciones activas

**Endpoint**

```http
GET /conversations
```

Obtiene las conversaciones que no se encuentran archivadas.

Admite paginación mediante los siguientes parámetros:

| Parámetro | Tipo | Predeterminado | Restricciones |
|---|---|---|---|
| `page` | integer | `1` | Mínimo 1 |
| `page_size` | integer | `25` | Entre 1 y 100 |

Los resultados se ordenan considerando:

1. Estado de favorito.
2. Fecha de actualización descendente.
3. Identificador de la conversación.

### 6.3 Consultar conversaciones archivadas

**Endpoint**

```http
GET /conversations/archived
```

Obtiene las conversaciones cuyo estado `is_archived` está habilitado.

Utiliza los mismos parámetros de paginación que la consulta de conversaciones activas.

### 6.4 Consultar conversaciones favoritas

**Endpoint**

```http
GET /conversations/favorites
```

Obtiene las conversaciones marcadas como favoritas, independientemente de que estén archivadas o activas.

También permite paginación.

### 6.5 Obtener una conversación individual

**Endpoint**

```http
GET /conversations/{conversation_id}
```

Obtiene la información de una conversación específica.

El servicio verifica que la conversación exista y pertenezca al usuario autenticado.

**Respuesta exitosa:** `200 OK`.

**Respuesta de error:** `404 Not Found` cuando la conversación no existe o no pertenece al usuario.

### 6.6 Actualizar una conversación

**Endpoint**

```http
PUT /conversations/{conversation_id}
```

Permite modificar información de una conversación.

Los campos disponibles son:

- `id`
- `title`
- `is_archived`
- `is_favorite`

El identificador `id` es obligatorio en el cuerpo de la solicitud.

Los demás campos son opcionales y pueden ser nulos.

Aunque utiliza el método PUT, su comportamiento es de actualización parcial: los campos omitidos no se modifican.

Si no se proporciona ningún campo modificable, el servicio devuelve el registro actual sin realizar cambios.

### 6.7 Eliminar una conversación

**Endpoint**

```http
DELETE /conversations/{conversation_id}
```

Elimina una conversación perteneciente al usuario autenticado.

La operación devuelve `true` cuando se completa correctamente.

**Respuesta de error:** `404 Not Found` cuando la conversación no existe o no pertenece al usuario.

La eliminación de los mensajes asociados depende de la relación y configuración de cascada establecida en los modelos de persistencia.

### 6.8 Alternar favorito

**Endpoint**

```http
POST /conversations/{conversation_id}/favorite
```

Alterna el estado `is_favorite` de una conversación.

No requiere cuerpo de solicitud.

Devuelve la conversación actualizada.

### 6.9 Alternar archivado

**Endpoint**

```http
POST /conversations/{conversation_id}/archive
```

Alterna el estado `is_archived` de una conversación.

Permite archivar una conversación o devolverla a la lista de conversaciones activas.

No requiere cuerpo de solicitud.

Devuelve la conversación actualizada.

## 7. API de mensajes (Messages)

El módulo de mensajes cuenta con cinco endpoints.

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/conversations/{conversation_id}/messages` | Consultar mensajes de una conversación. |
| GET | `/conversations/{conversation_id}/messages/{message_id}` | Obtener un mensaje individual. |
| POST | `/conversations/{conversation_id}/messages` | Enviar una consulta al asistente. |
| PUT | `/conversations/{conversation_id}/messages/{message_id}` | Actualizar un mensaje. |
| DELETE | `/conversations/{conversation_id}/messages/{message_id}` | Eliminar un mensaje. |

### 7.1 Consultar historial de mensajes

**Endpoint**

```http
GET /conversations/{conversation_id}/messages
```

Obtiene los mensajes asociados a una conversación del usuario autenticado.

Los resultados se ordenan de manera ascendente según su posición dentro de la conversación.

Esta consulta no utiliza paginación.

### 7.2 Obtener un mensaje individual

**Endpoint**

```http
GET /conversations/{conversation_id}/messages/{message_id}
```

Obtiene un mensaje específico.

El servicio verifica:

- Que la conversación exista.
- Que pertenezca al usuario autenticado.
- Que el mensaje exista.
- Que el mensaje corresponda a la conversación indicada.

**Respuesta de error:** `404 Not Found` cuando no se cumple alguna de estas condiciones.

### 7.3 Enviar una consulta al asistente

**Endpoint**

```http
POST /conversations/{conversation_id}/messages
```

Permite enviar una pregunta al asistente dentro de una conversación existente.

El servicio recupera el historial de la conversación, prepara el contexto y realiza una solicitud al proveedor de inteligencia artificial.

Posteriormente almacena la consulta y la respuesta como parte del historial.

**Request Body**

```json
{
    "conversation_id": "550e8400-e29b-41d4-a716-446655440000",
    "query_text": "Explícame qué es la programación orientada a objetos."
}
```

**Campos**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `conversation_id` | UUID | Sí | Identificador de la conversación. |
| `query_text` | string | Sí | Consulta enviada al asistente. |

El campo `conversation_id` también se encuentra en la ruta. El esquema de entrada lo solicita nuevamente en el cuerpo de la petición.

#### Proceso de ejecución

1. Obtener el identificador del usuario autenticado.
2. Buscar la conversación solicitada.
3. Verificar que pertenezca al usuario.
4. Recuperar el historial de mensajes.
5. Preparar el contexto y las instrucciones del sistema.
6. Enviar la consulta al proveedor mediante HTTPX.
7. Procesar la respuesta recibida.
8. Registrar el tiempo de respuesta y los tokens reportados.
9. Guardar la consulta y la respuesta.
10. Actualizar las estadísticas de la conversación.
11. Devolver el mensaje creado.

**Respuesta exitosa:** `201 Created`.

#### Consideración sobre el proveedor

Si ocurre un problema de conexión, respuesta HTTP, procesamiento JSON u otra falla durante la comunicación con el proveedor, el cliente de IA puede devolver el siguiente mensaje alternativo:

```text
No fue posible comunicarse con el servicio de IA.
```

Esta respuesta puede almacenarse como una respuesta normal del asistente.

Por lo tanto, recibir `201 Created` significa que IAService procesó y almacenó la operación, pero no garantiza que OpenRouter haya generado una respuesta válida.

### 7.4 Actualizar un mensaje

**Endpoint**

```http
PUT /conversations/{conversation_id}/messages/{message_id}
```

Permite modificar información de un mensaje existente.

Los campos disponibles son:

- `id`
- `conversation_id`
- `query_text`
- `rating`
- `is_helpful`
- `subject`

Los identificadores `id` y `conversation_id` son obligatorios en el cuerpo de la solicitud.

Los demás campos son opcionales.

El campo `rating` admite valores entre 1 y 5.

Aunque utiliza PUT, su comportamiento es de actualización parcial: los campos omitidos conservan sus valores.

Si no se proporcionan campos modificables, el servicio devuelve el mensaje actual sin realizar cambios.

### 7.5 Eliminar un mensaje

**Endpoint**

```http
DELETE /conversations/{conversation_id}/messages/{message_id}
```

Elimina un mensaje perteneciente a la conversación indicada.

Después de eliminarlo, el servicio:

1. Elimina el registro correspondiente.
2. Reorganiza la numeración de los mensajes restantes.
3. Recalcula las estadísticas de la conversación.
4. Devuelve `true` cuando la operación termina correctamente.

## 8. Integración con OpenRouter

IAService utiliza OpenRouter como proveedor externo para procesar las consultas de inteligencia artificial.

La comunicación se realiza mediante HTTPX asíncrono, utilizando los datos de configuración del entorno.

### 8.1 Configuración del proveedor

Los principales parámetros de configuración son:

| Parámetro | Función |
|---|---|
| `API_IA_URL` | Dirección del proveedor de IA. |
| `API_IA_MODEL` | Modelo utilizado. |
| `API_IA_KEY` | Clave de autenticación del proveedor. |
| `SYSTEM_PROMPT` | Instrucciones generales del asistente. |
| `DANGEROUS_PROMPT` | Instrucciones adicionales para determinados patrones de solicitudes peligrosas. |

Las claves y credenciales deben mantenerse en archivos de configuración local o mecanismos seguros de administración de secretos.

Nunca deben incluirse valores reales en el repositorio o en la documentación pública.

### 8.2 Preparación de las solicitudes

Antes de enviar la información al proveedor, el cliente de IA realiza diferentes controles:

- Elimina etiquetas HTML del texto.
- Limita la longitud de la consulta actual a 1000 caracteres.
- Limita el contenido de cada mensaje del historial a 700 caracteres.
- Acepta únicamente los roles `user` y `assistant`.
- Incorpora las instrucciones generales del sistema.
- Añade instrucciones adicionales para determinados patrones peligrosos.
- Delimita la consulta actual para identificarla como entrada del usuario.

### 8.3 Tiempo de espera y respuesta

La comunicación HTTP utiliza un tiempo máximo de espera de 60 segundos.

La respuesta del proveedor se limita a un máximo de 5000 caracteres.

Si la comunicación falla, el servicio utiliza el mensaje alternativo documentado para representar la imposibilidad de obtener una respuesta del proveedor.

## 9. Métricas y estadísticas

IAService registra información relacionada con el consumo y rendimiento de las conversaciones.

Estas métricas permiten conocer el uso de tokens y el tiempo requerido para procesar las consultas.

### 9.1 Estadísticas de conversación

La entidad de conversación contempla los siguientes campos:

| Campo | Descripción |
|---|---|
| `message_count` | Cantidad de mensajes registrados. |
| `total_tokens` | Consumo total de tokens. |
| `total_response_time` | Tiempo acumulado de respuesta. |
| `average_response_time` | Tiempo promedio de respuesta. |

### 9.2 Estadísticas de mensajes

Cada mensaje contempla información relacionada con su procesamiento:

| Campo | Descripción |
|---|---|
| `query_tokens` | Tokens utilizados por la consulta. |
| `response_tokens` | Tokens utilizados por la respuesta. |
| `response_time_ms` | Tiempo de respuesta en milisegundos. |
| `rating` | Calificación del mensaje. |
| `is_helpful` | Indicador de utilidad. |

Los valores de tokens se obtienen de la información reportada por el proveedor.

El tiempo de respuesta se mide dentro del servicio.

Cuando el proveedor no proporciona valores válidos para determinadas métricas, la implementación contempla el uso de cero para esos valores.

## 10. Modelos de información

IAService administra principalmente las entidades `Conversation` y `Message`.

### 10.1 Conversation

Representa una conversación entre un usuario y el asistente.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | UUID | Identificador de la conversación. |
| `user_id` | UUID | Propietario de la conversación. |
| `title` | string | Título de la conversación. |
| `is_archived` | boolean | Estado de archivado. |
| `is_favorite` | boolean | Estado de favorito. |
| `message_count` | integer | Cantidad de mensajes. |
| `total_tokens` | integer | Tokens acumulados. |
| `total_response_time` | número | Tiempo acumulado de respuesta. |
| `average_response_time` | número | Tiempo promedio de respuesta. |
| `created_at` | datetime | Fecha de creación. |
| `updated_at` | datetime | Fecha de actualización. |

### 10.2 Message

Representa una interacción registrada dentro de una conversación.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | UUID | Identificador del mensaje. |
| `conversation_id` | UUID | Conversación asociada. |
| `order` | integer | Posición del mensaje. |
| `query_text` | string | Consulta del usuario. |
| `response_text` | string | Respuesta del asistente. |
| `query_type` | string | Tipo de consulta. |
| `query_tokens` | integer | Tokens de entrada. |
| `response_time_ms` | número | Tiempo de respuesta. |
| `response_tokens` | integer | Tokens de salida. |
| `rating` | integer / null | Calificación del mensaje. |
| `is_helpful` | boolean / null | Indicador de utilidad. |
| `created_at` | datetime | Fecha de creación. |
| `updated_at` | datetime | Fecha de actualización. |

### 10.3 Modelos de respuesta

Los principales esquemas de respuesta son:

| Modelo | Descripción |
|---|---|
| `ConversationResponse` | Información de una conversación. |
| `ConversationListResponse` | Colección de conversaciones. |
| `MessageResponse` | Información de un mensaje. |
| `MessageListResponse` | Colección de mensajes. |

`ConversationResponse` incluye los identificadores, estados y estadísticas de la conversación.

`MessageResponse` incluye el contenido de la consulta y respuesta, su posición, métricas y datos de valoración.

## 11. Validación de solicitudes

IAService utiliza Pydantic para validar los datos recibidos.

Los principales esquemas de entrada son:

| Esquema | Campos principales |
|---|---|
| `ConversationCreate` | `title` |
| `ConversationUpdate` | `id`, `title`, `is_archived`, `is_favorite` |
| `MessageCreate` | `conversation_id`, `query_text` |
| `MessageUpdate` | `id`, `conversation_id`, `query_text`, `rating`, `is_helpful`, `subject` |

Las validaciones contemplan:

- El título de una conversación debe contener al menos un carácter.
- La consulta de un mensaje debe contener al menos un carácter.
- La calificación de un mensaje debe estar entre 1 y 5.
- Los identificadores deben corresponder al formato UUID esperado.

## 12. Limitación de solicitudes

IAService utiliza SlowAPI para controlar la frecuencia de solicitudes.

Los límites se aplican por dirección IP y varían según la operación.

| Operación | Límite |
|---|---|
| Crear conversación | 20 solicitudes por minuto |
| Consultar conversaciones activas | 50 solicitudes por minuto |
| Consultar conversaciones archivadas | 20 solicitudes por minuto |
| Consultar conversaciones favoritas | 20 solicitudes por minuto |
| Obtener conversación individual | 50 solicitudes por minuto |
| Actualizar conversación | 20 solicitudes por minuto |
| Eliminar conversación | 20 solicitudes por minuto |
| Alternar favorito o archivado | 20 solicitudes por minuto |
| Consultar mensajes | 50 solicitudes por minuto |
| Obtener mensaje individual | 50 solicitudes por minuto |
| Enviar consulta a IA | 10 solicitudes por minuto |
| Actualizar mensaje | 20 solicitudes por minuto |
| Eliminar mensaje | 20 solicitudes por minuto |

Cuando se supera el límite, el servicio devuelve `429 Too Many Requests`.

La respuesta incluye el encabezado:

```http
Retry-After: 60
```

También se incluye información de seguimiento mediante `X-Request-ID`.

## 13. Manejo de errores

IAService utiliza manejadores globales de excepciones para mantener un formato uniforme en las respuestas de error.

La estructura general contempla los siguientes campos:

| Campo | Descripción |
|---|---|
| `type` | Identificador del tipo de error. |
| `title` | Descripción general. |
| `status` | Código HTTP. |
| `detail` | Explicación del problema. |
| `instance` | Ruta donde ocurrió el error. |
| `code` | Código interno. |
| `traceId` | Identificador de seguimiento. |
| `errors` | Detalles de validación, cuando corresponda. |

### 13.1 Códigos HTTP

| Código HTTP | Descripción |
|---|---|
| `200 OK` | Operación completada correctamente. |
| `201 Created` | Recurso creado correctamente. |
| `400 Bad Request` | Datos o parámetros inválidos. |
| `401 Unauthorized` | Token ausente o inválido. |
| `404 Not Found` | Recurso inexistente o no accesible. |
| `429 Too Many Requests` | Se superó el límite de solicitudes. |
| `500 Internal Server Error` | Error inesperado del servidor. |

### 13.2 Errores de validación

Los errores generados por `RequestValidationError` se transforman en respuestas `400 Bad Request`.

La respuesta utiliza el código interno:

```text
VALIDATION_ERROR
```

También incluye un objeto `errors` con los campos que presentaron problemas y sus respectivos mensajes.

### 13.3 Errores de procesamiento

Las excepciones HTTP conservan su código de estado y utilizan códigos internos con el formato:

```text
HTTP_{status}
```

Los errores inesperados se registran en los logs y devuelven una respuesta genérica con código `500`, evitando exponer información técnica interna.

## 14. Seguimiento y registro de operaciones

IAService incorpora un identificador de solicitud para facilitar el seguimiento de las operaciones.

El identificador se devuelve mediante:

```http
X-Request-ID: <REQUEST_ID>
```

También se incorpora al cuerpo de las respuestas de error mediante el campo `traceId`.

El servicio registra información relacionada con:

- Operaciones de conversaciones.
- Operaciones de mensajes.
- Errores durante el procesamiento.
- Duración de solicitudes HTTP.
- Identificadores de seguimiento.

Esto permite relacionar las operaciones realizadas por el cliente con los registros internos del servicio.

## 15. Documentación y exploración de la API

IAService utiliza la documentación automática de FastAPI.

| Recurso | Ruta |
|---|---|
| Swagger UI | `/docs` |
| ReDoc | `/redoc` |
| OpenAPI JSON | `/openapi.json` |

Estas herramientas permiten consultar los endpoints, parámetros, esquemas de entrada y salida, además de probar las operaciones disponibles.

## 16. Consideraciones y límites de implementación

La implementación de IAService contempla algunas particularidades que deben considerarse al utilizar o extender el servicio.

- El historial de mensajes no utiliza paginación.
- Las consultas de conversaciones sí permiten paginación.
- Los endpoints de actualización utilizan PUT, pero implementan actualizaciones parciales.
- El cuerpo de creación de mensajes solicita `conversation_id`, aunque este identificador también aparece en la ruta.
- El esquema `ConversationListResponse` no declara todos los campos de paginación que construye el servicio.
- Los campos `language` y `subject` tienen usos internos, pero no todos aparecen en el esquema de respuesta `MessageResponse`.
- El mensaje alternativo del proveedor puede almacenarse como una respuesta normal del asistente.
- Una respuesta HTTP `201` no garantiza que el proveedor externo haya generado una respuesta válida.
- La disponibilidad de OpenRouter Free y los límites del modelo dependen del proveedor externo.
- Las métricas de tokens dependen de la información reportada por el proveedor.
- La eliminación de conversaciones depende de la configuración de relaciones entre modelos para eliminar sus mensajes asociados.

## 17. Resumen técnico

| Característica | Descripción |
|---|---|
| Nombre | IAService |
| Lenguaje | Python |
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Base de datos | PostgreSQL |
| Infraestructura compartida | Redis |
| Proveedor de IA | OpenRouter |
| Comunicación externa | HTTPX asíncrono |
| Autenticación | JWT Bearer |
| Validación | Pydantic |
| Limitación de solicitudes | SlowAPI |
| Recursos principales | Conversations y Messages |
| Endpoints de conversaciones | 9 |
| Endpoints de mensajes | 5 |
| Total de endpoints | 14 |
| Tiempo máximo de espera del proveedor | 60 segundos |
| Longitud máxima de consulta | 1000 caracteres |
| Longitud máxima de cada mensaje del historial | 700 caracteres |
| Longitud máxima de respuesta del proveedor | 5000 caracteres |

IAService constituye el componente de asistencia inteligente de Nootra. Su implementación permite mantener conversaciones persistentes, conservar el contexto de las consultas, registrar métricas de uso y aislar la integración con proveedores externos del resto de la arquitectura.

Para conocer el contrato completo de cada operación, incluyendo parámetros, modelos, ejemplos de solicitudes y respuestas, debe consultarse el documento **IAService API Documentation**.