# MensajeService

## 1. Información general

MensajeService es el microservicio encargado de administrar la comunicación entre usuarios dentro de Nootra.

Su propósito es proporcionar funcionalidades de mensajería persistente y comunicación en tiempo real, permitiendo establecer contactos, crear conversaciones individuales y grupales, enviar mensajes y consultar sus estados de entrega y lectura.

El servicio combina una API REST para la administración de recursos con SignalR para gestionar la comunicación en tiempo real entre los participantes.

También incorpora funcionalidades para administrar archivos adjuntos, controlar el acceso a las conversaciones y gestionar los bloqueos entre usuarios.

### Información del servicio

| Propiedad | Valor |
|---|---|
| Nombre | MensajeService |
| Lenguaje | C# |
| Framework | ASP.NET Core 8 |
| ORM | Entity Framework Core |
| Base de datos | PostgreSQL |
| Proveedor de base de datos | Npgsql |
| Comunicación en tiempo real | SignalR |
| Autenticación | JWT Bearer |
| Documentación de API | Swagger / OpenAPI |
| Almacenamiento de archivos | Sistema de archivos local |
| Documentación interactiva | Swagger UI |

## 2. Responsabilidades principales

MensajeService concentra las funcionalidades de comunicación entre usuarios.

Sus responsabilidades principales son:

- Administrar contactos y solicitudes de contacto.
- Crear conversaciones individuales.
- Crear y administrar conversaciones grupales.
- Administrar participantes y roles.
- Enviar y consultar mensajes.
- Editar y eliminar mensajes propios.
- Registrar estados individuales de entrega y lectura.
- Transmitir eventos en tiempo real mediante SignalR.
- Administrar archivos adjuntos.
- Bloquear usuarios.
- Gestionar reportes.

## 3. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| C# | Lenguaje de programación |
| ASP.NET Core 8 | Framework backend |
| Entity Framework Core | ORM y persistencia |
| Npgsql | Integración con PostgreSQL |
| PostgreSQL | Base de datos |
| SignalR | Comunicación en tiempo real |
| JWT Bearer | Autenticación |
| Swagger / Swashbuckle | Documentación de la API |

## 4. Arquitectura de comunicación

MensajeService utiliza dos mecanismos complementarios para administrar la mensajería.

### 4.1 API REST

La API REST se utiliza para las operaciones de administración y consulta de recursos.

Entre sus responsabilidades se encuentran:

- Enviar y administrar solicitudes de contacto.
- Consultar contactos.
- Crear conversaciones.
- Administrar grupos y participantes.
- Consultar el historial de mensajes.
- Editar y eliminar mensajes.
- Subir y descargar archivos adjuntos.

### 4.2 SignalR

SignalR proporciona comunicación bidireccional en tiempo real entre el servidor y los clientes conectados.

Se utiliza para transmitir mensajes y notificaciones relacionadas con las conversaciones.

El Hub se encuentra disponible en:

```http
/hubs/messages
```

Los clientes se conectan al Hub utilizando autenticación JWT.

### 4.3 Flujo general de mensajería

```mermaid
flowchart TD
    A["Usuario emisor"] --> B["Cliente de Nootra"]
    B --> C["SignalR Hub"]
    C --> D["Validar identidad y permisos"]
    D --> E["Verificar conversación"]
    E --> F["Persistir mensaje"]
    F --> G["PostgreSQL"]
    F --> H["Notificar participantes"]
    H --> I["SignalR"]
    I --> J["Usuario receptor"]
    G --> K["Historial de mensajes"]
```

La persistencia permite conservar los mensajes aunque los participantes no se encuentren conectados.

SignalR se utiliza para distribuir los eventos a los usuarios conectados.

## 5. Autenticación y autorización

MensajeService utiliza los tokens JWT emitidos por AuthService.

Los endpoints protegidos utilizan el atributo `[Authorize]` para exigir autenticación.

En las solicitudes HTTP se debe enviar:

```http
Authorization: Bearer <ACCESS_TOKEN>
```

El identificador del usuario autenticado se obtiene del claim `sub`.

El servicio utiliza esta identidad para determinar qué operaciones puede realizar el usuario.

### 5.1 Autorización sobre recursos

Las operaciones verifican los permisos correspondientes sobre:

- Contactos.
- Solicitudes de contacto.
- Conversaciones.
- Participantes.
- Mensajes.
- Archivos adjuntos.

En las conversaciones se comprueba que el usuario tenga participación activa antes de permitir operaciones que requieren acceso al recurso.

Los permisos administrativos de los grupos también se verifican cuando una operación requiere el rol correspondiente.

### 5.2 Autenticación de SignalR

La conexión al Hub utiliza el token JWT.

Para clientes que utilizan WebSockets, el token puede enviarse mediante el parámetro `access_token`:

```text
/hubs/messages?access_token=<ACCESS_TOKEN>
```

El Hub obtiene la identidad autenticada y utiliza el identificador del usuario para organizar las conexiones.

Los usuarios se incorporan a grupos internos con el formato:

```text
user:{userId}
```

Esto permite enviar notificaciones a las conexiones asociadas a un usuario.

## 6. API de contactos (Contact)

El módulo de contactos permite administrar las relaciones entre usuarios.

Incluye el envío, consulta, aceptación, rechazo y cancelación de solicitudes, además de la eliminación de contactos existentes.

### 6.1 Endpoints

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/Contact` | Enviar una solicitud de contacto. |
| GET | `/api/Contact` | Consultar los contactos. |
| GET | `/api/Contact/requests/received` | Consultar solicitudes recibidas. |
| GET | `/api/Contact/requests/sent` | Consultar solicitudes enviadas. |
| PUT | `/api/Contact/{id}/accept` | Aceptar una solicitud. |
| PUT | `/api/Contact/{id}/reject` | Rechazar una solicitud. |
| DELETE | `/api/Contact/requests/{id}` | Cancelar una solicitud enviada. |
| DELETE | `/api/Contact/{id}` | Eliminar un contacto. |

### 6.2 Funcionamiento

Las solicitudes de contacto permiten establecer una relación entre dos usuarios.

El flujo general contempla:

1. El usuario emisor envía una solicitud.
2. El servicio valida los usuarios involucrados.
3. Se registra la solicitud.
4. El destinatario puede consultar las solicitudes recibidas.
5. El emisor puede consultar las solicitudes enviadas.
6. El destinatario puede aceptar o rechazar la solicitud.
7. Una solicitud enviada puede cancelarse mientras corresponda.

Una vez aceptada, la relación permite utilizar las funcionalidades que requieren que los usuarios sean contactos.

El servicio también contempla restricciones relacionadas con los bloqueos entre usuarios.

## 7. API de conversaciones (Conversation)

El módulo de conversaciones administra los espacios donde los usuarios intercambian mensajes.

Se contemplan dos modalidades:

- Conversaciones individuales.
- Conversaciones grupales.

### 7.1 Endpoints

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/Conversation/direct` | Crear una conversación individual. |
| POST | `/api/Conversation/groups` | Crear una conversación grupal. |
| GET | `/api/Conversation` | Consultar las conversaciones del usuario. |
| GET | `/api/Conversation/{id}` | Obtener una conversación específica. |
| GET | `/api/Conversation/{id}/participants` | Consultar participantes. |
| PUT | `/api/Conversation/{id}/group` | Actualizar información del grupo. |
| POST | `/api/Conversation/{id}/participants` | Agregar participantes. |
| DELETE | `/api/Conversation/{id}/participants/{userId}` | Eliminar un participante. |
| PUT | `/api/Conversation/{id}/participants/{userId}/role` | Modificar el rol de un participante. |
| POST | `/api/Conversation/{id}/leave` | Abandonar una conversación grupal. |
| DELETE | `/api/Conversation/{id}` | Eliminar una conversación. |

### 7.2 Conversaciones individuales

Una conversación individual permite la comunicación entre dos usuarios.

Su creación requiere identificar al otro usuario mediante `OtherUserId`.

La operación valida las condiciones necesarias para establecer la conversación, incluyendo las restricciones de contacto y bloqueo.

El servicio utiliza una clave de identificación de pareja (`DirectKey`) para representar la relación entre los participantes de una conversación directa.

### 7.3 Conversaciones grupales

Las conversaciones grupales permiten reunir a varios usuarios dentro de un mismo espacio de comunicación.

La creación y administración contempla información como:

- Nombre del grupo.
- Descripción.
- Usuario creador.
- Participantes.
- Roles de los participantes.

Los roles disponibles son:

| Rol | Descripción |
|---|---|
| `Admin` | Participante con permisos administrativos. |
| `Member` | Participante regular. |

Las operaciones administrativas verifican que el usuario tenga los permisos necesarios.

Entre las operaciones disponibles se encuentran agregar participantes, modificar roles, actualizar información del grupo y abandonar la conversación.

### 7.4 Validaciones de grupos

Las operaciones de administración contemplan restricciones como:

- Identificadores de usuario no vacíos.
- Nombre del grupo de hasta 100 caracteres.
- Descripción de hasta 500 caracteres.
- Relaciones de contacto aceptadas cuando son necesarias.
- Ausencia de bloqueos que impidan la operación.
- Participantes activos.
- Permisos administrativos para las operaciones restringidas.

Las operaciones que modifican la estructura de los grupos utilizan transacciones y bloqueos de filas para proteger la consistencia de los datos.

Los participantes que han abandonado una conversación se distinguen mediante su estado de participación, incluyendo el campo `LeftAt`.

## 8. API de mensajes (Message)

El módulo de mensajes administra el historial persistente de las conversaciones.

Permite consultar mensajes, editar mensajes propios, eliminarlos y administrar los archivos adjuntos asociados.

El envío de mensajes de texto se realiza mediante SignalR.

### 8.1 Endpoints REST

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/Message/conversation/{conversationId}` | Consultar mensajes de una conversación. |
| PUT | `/api/Message/{messageId}` | Editar un mensaje. |
| DELETE | `/api/Message/{messageId}` | Eliminar un mensaje. |
| POST | `/api/Message/conversation/{conversationId}/attachments` | Subir archivos adjuntos. |
| GET | `/api/Message/attachments/{attachmentId}/download` | Descargar un archivo adjunto. |

### 8.2 Envío de mensajes

El envío de mensajes de texto se realiza mediante el método `SendText` del Hub de SignalR.

El servicio valida la identidad del usuario y sus permisos sobre la conversación.

Una vez aceptada la operación, el mensaje se persiste en PostgreSQL y se notifica a los participantes conectados.

### 8.3 Edición de mensajes

La edición permite modificar mensajes propios.

El servicio verifica la propiedad del mensaje antes de permitir la operación.

La entidad de mensajes contempla los campos `IsEdited` y `UpdatedAt` para representar las modificaciones realizadas.

### 8.4 Eliminación de mensajes

Los usuarios pueden eliminar sus propios mensajes.

La entidad contempla `DeletedAt` para representar la eliminación mediante una marca temporal.

Esto permite distinguir un mensaje eliminado de uno que continúa disponible en el historial.

## 9. Comunicación en tiempo real con SignalR

El Hub de mensajería permite que los clientes intercambien información sin tener que consultar constantemente la API mediante solicitudes HTTP.

### 9.1 Métodos del cliente

Los clientes pueden invocar los siguientes métodos del Hub:

| Método | Descripción |
|---|---|
| `SendText` | Enviar un mensaje de texto. |
| `MarkDelivered` | Registrar la entrega de un mensaje. |
| `MarkRead` | Registrar la lectura de un mensaje. |
| `StartTyping` | Indicar que un usuario comenzó a escribir. |
| `StopTyping` | Indicar que un usuario dejó de escribir. |

### 9.2 Eventos enviados por el servidor

El servidor transmite los siguientes eventos:

| Evento | Descripción |
|---|---|
| `MessageReceived` | Notifica la recepción de un mensaje. |
| `MessageDelivered` | Notifica que un mensaje fue entregado. |
| `MessageRead` | Notifica que un mensaje fue leído. |
| `UserTyping` | Indica que un usuario está escribiendo. |
| `UserStoppedTyping` | Indica que un usuario dejó de escribir. |

### 9.3 Indicadores de escritura

Los indicadores de escritura permiten informar a los participantes cuando otro usuario está redactando un mensaje.

Se utilizan los métodos:

- `StartTyping`
- `StopTyping`

Estos eventos son transitorios: no se almacenan como mensajes persistentes en PostgreSQL.

Su propósito es proporcionar información inmediata sobre la actividad de los participantes.

## 10. Estados de entrega y lectura

MensajeService contempla estados individuales de entrega y lectura para los destinatarios de los mensajes.

Los registros de confirmación permiten conocer cuándo un mensaje fue entregado y cuándo fue leído por cada participante.

Las fechas se representan mediante:

- `DeliveredAt`
- `ReadAt`

### 10.1 Confirmación de entrega

El cliente utiliza `MarkDelivered` para informar al servidor que un mensaje fue recibido.

El servicio registra el estado correspondiente y puede notificar a los participantes mediante `MessageDelivered`.

### 10.2 Confirmación de lectura

El cliente utiliza `MarkRead` para informar que un mensaje fue leído.

El servicio registra la fecha correspondiente y puede notificar a los participantes mediante `MessageRead`.

### 10.3 Estados individuales

Las confirmaciones se administran por destinatario, permitiendo distinguir la entrega y lectura de un mensaje en conversaciones con múltiples participantes.

Esto evita representar el estado de un mensaje grupal mediante un único indicador compartido por todos los destinatarios.

## 11. Archivos adjuntos

MensajeService permite enviar y descargar archivos asociados a las conversaciones.

La carga se realiza mediante el endpoint:

```http
POST /api/Message/conversation/{conversationId}/attachments
```

La solicitud utiliza `multipart/form-data`.

### 11.1 Extensiones admitidas

| Categoría | Extensiones |
|---|---|
| Imágenes | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp` |
| Documentos | `.pdf`, `.txt`, `.csv`, `.docx`, `.xlsx`, `.pptx` |

### 11.2 Restricciones de carga

| Restricción | Límite |
|---|---|
| Tamaño máximo de imágenes | 10 MB |
| Tamaño máximo de otros archivos | 25 MB |
| Archivo vacío | No permitido |
| Extensión | Debe estar permitida |
| Tipo MIME | Debe corresponder con el archivo |

La implementación también establece un límite de solicitud HTTP de 28,311,552 bytes.

El servicio valida tanto la extensión como el tipo MIME para evitar aceptar archivos cuyo contenido no corresponda con su formato declarado.

### 11.3 Metadatos

Los archivos adjuntos conservan información como:

- Nombre original.
- Nombre almacenado.
- Ruta física.
- Tipo MIME.
- Tamaño en bytes.

### 11.4 Descarga de archivos

La descarga se realiza mediante:

```http
GET /api/Message/attachments/{attachmentId}/download
```

Antes de entregar el archivo, el servicio verifica que el usuario tenga participación activa en la conversación correspondiente.

También comprueba que el archivo exista y no haya sido eliminado.

La implementación incorpora protección contra manipulación de rutas y establece el encabezado `X-Content-Type-Options: nosniff` para reducir riesgos relacionados con la interpretación del contenido por parte del navegador.

## 12. Bloqueos y reportes

MensajeService incorpora funcionalidades para administrar bloqueos y reportes entre usuarios.

### 12.1 Bloqueos

Los bloqueos permiten impedir determinadas interacciones entre usuarios.

Las operaciones relacionadas con contactos y conversaciones verifican las restricciones de bloqueo antes de permitir acciones que puedan verse afectadas por ellas.

El modelo de comunicación contempla esta validación para evitar que una relación bloqueada permita establecer nuevas interacciones no autorizadas.

### 12.2 Reportes

El servicio también contempla la administración de reportes relacionados con usuarios o interacciones dentro de la plataforma.

Estas funcionalidades forman parte del alcance implementado de MensajeService.

Los detalles de las rutas, campos de solicitud y estados de los reportes deben consultarse en los contratos específicos de sus controladores.

## 13. Modelos de información

MensajeService utiliza Entity Framework Core para administrar las entidades y sus relaciones con PostgreSQL.

Entre las principales entidades se encuentran:

### 13.1 Contact

Representa la relación entre dos usuarios.

La relación utiliza una pareja de identificadores ordenados para evitar duplicar la misma relación en sentido inverso.

### 13.2 Conversation

Representa una conversación individual o grupal.

Incluye información relacionada con su tipo y, para conversaciones directas, una clave `DirectKey` que identifica la pareja de usuarios.

### 13.3 Participant

Representa la participación de un usuario en una conversación.

Permite administrar roles y distinguir a los participantes activos de quienes han abandonado el grupo mediante `LeftAt`.

### 13.4 Message

Representa un mensaje persistido dentro de una conversación.

Entre sus propiedades se encuentran:

| Campo | Descripción |
|---|---|
| `Id` | Identificador del mensaje. |
| `ConversationId` | Conversación asociada. |
| `SenderId` | Usuario que envió el mensaje. |
| `Content` | Contenido del mensaje, nullable. |
| `MessageType` | Tipo de mensaje. |
| `CreatedAt` | Fecha de creación. |
| `UpdatedAt` | Fecha de actualización. |
| `IsEdited` | Indica si el mensaje fue editado. |
| `DeletedAt` | Fecha de eliminación, cuando corresponde. |

Los tipos de mensaje contemplados son:

| Tipo | Descripción |
|---|---|
| `Text` | Mensaje de texto. |
| `Image` | Mensaje asociado a una imagen. |
| `File` | Mensaje asociado a un archivo. |

### 13.5 MessageReceipt

Representa los estados individuales de entrega y lectura de un mensaje.

Incluye las fechas:

- `DeliveredAt`
- `ReadAt`

Esto permite registrar los estados de cada destinatario de manera independiente.

### 13.6 Attachment

Representa un archivo asociado a una conversación o mensaje.

Sus propiedades incluyen:

| Campo | Descripción |
|---|---|
| `OriginalFilename` | Nombre original del archivo. |
| `StoredFilename` | Nombre utilizado en almacenamiento. |
| `FilePath` | Ubicación física del archivo. |
| `MimeType` | Tipo MIME. |
| `FileSizeBytes` | Tamaño en bytes. |

## 14. Persistencia y base de datos

MensajeService utiliza PostgreSQL como sistema de persistencia y Entity Framework Core para administrar las operaciones sobre los registros.

La cadena de conexión se configura mediante:

```text
ConnectionStrings:DefaultConnection
```

La base de datos utilizada en el entorno documentado es:

```text
nootra_messages
```

Las entidades y sus relaciones se administran mediante el contexto de Entity Framework Core.

Las operaciones que requieren modificaciones relacionadas utilizan transacciones para mantener la consistencia de los datos.

## 15. Manejo de errores

MensajeService utiliza respuestas HTTP para representar el resultado de las operaciones.

Entre los códigos contemplados se encuentran:

| Código HTTP | Descripción |
|---|---|
| `200 OK` | Operación completada correctamente. |
| `201 Created` | Recurso creado correctamente. |
| `204 No Content` | Operación completada sin contenido de respuesta. |
| `400 Bad Request` | Solicitud inválida. |
| `401 Unauthorized` | Usuario no autenticado. |
| `403 Forbidden` | Usuario autenticado sin permisos suficientes. |
| `404 Not Found` | Recurso inexistente o no accesible. |
| `409 Conflict` | Conflicto con el estado o restricciones del recurso. |
| `500 Internal Server Error` | Error inesperado del servidor. |

Las operaciones verifican las condiciones de autorización y validación antes de modificar los recursos.

## 16. Documentación y exploración de la API

MensajeService utiliza Swagger y OpenAPI para describir sus endpoints HTTP.

La documentación permite consultar:

- Rutas disponibles.
- Métodos HTTP.
- Parámetros.
- Esquemas de solicitud.
- Respuestas.
- Requisitos de autenticación.

La conexión de SignalR se realiza mediante el Hub:

```text
/hubs/messages
```

La documentación REST y la comunicación en tiempo real representan mecanismos diferentes y complementarios.

## 17. Consideraciones de implementación

- La API REST administra contactos, conversaciones, participantes, historial y archivos.
- SignalR se utiliza para la comunicación en tiempo real.
- Los mensajes se persisten en PostgreSQL.
- Los indicadores de escritura son transitorios y no se almacenan como mensajes.
- Los estados de entrega y lectura se registran individualmente por destinatario.
- Las conversaciones requieren verificar la participación activa del usuario.
- Las operaciones administrativas de grupos requieren permisos adecuados.
- Los mensajes editados conservan información de modificación.
- La eliminación de mensajes utiliza el campo `DeletedAt`.
- Los archivos adjuntos se validan mediante extensión, MIME y tamaño.
- La descarga de archivos requiere participación activa en la conversación.
- Los bloqueos se consideran al validar operaciones de contacto y conversación.

## 18. Resumen técnico

| Característica | Descripción |
|---|---|
| Nombre | MensajeService |
| Lenguaje | C# |
| Framework | ASP.NET Core 8 |
| ORM | Entity Framework Core |
| Base de datos | PostgreSQL |
| Proveedor | Npgsql |
| Comunicación en tiempo real | SignalR |
| Autenticación | JWT Bearer |
| Hub | `/hubs/messages` |
| Tipos de conversación | Directa y grupal |
| Roles de grupo | Admin y Member |
| Tipos de mensaje | Text, Image y File |
| Confirmaciones | Entrega y lectura individuales |
| Archivos | Imágenes y documentos permitidos |
| Almacenamiento | Sistema de archivos local |

MensajeService constituye el componente de comunicación de Nootra. Su implementación combina persistencia de mensajes, administración de contactos y conversaciones, control de participantes y comunicación en tiempo real mediante SignalR.

Para conocer los contratos completos de las operaciones, incluyendo todos los DTO, parámetros, respuestas y validaciones, debe consultarse la documentación técnica de la API de MensajeService.