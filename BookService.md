# BookService

## 1. Información general

BookService es el microservicio responsable de administrar los recursos académicos de los usuarios de Nootra.

Su propósito es proporcionar un espacio organizado para almacenar libros de estudio, notas y archivos adjuntos relacionados con el aprendizaje.

El servicio permite crear, consultar, actualizar y eliminar estos recursos. También incorpora mecanismos para organizarlos mediante estados de favoritos, archivado y visibilidad pública.

Además, proporciona funcionalidades de paginación, filtrado, almacenamiento de archivos, cifrado de información y caché mediante Redis.

### Información del servicio

| Propiedad | Valor |
|---|---|
| Nombre | BookService |
| Versión de API | 1.1.0 |
| Lenguaje | Python |
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Migraciones | Alembic |
| Base de datos | PostgreSQL |
| Caché | Redis |
| Autenticación | JWT Bearer |
| Cifrado | Fernet |
| Documentación interactiva | `/docs` |
| Documentación alternativa | `/redoc` |

Las rutas se registran directamente en la aplicación, sin un prefijo global adicional.

Los grupos principales de endpoints son:

- `/books`
- `/notes`
- `/attachments`

## 2. Responsabilidades principales

BookService administra tres tipos de recursos.

### 2.1 Libros

Los libros representan espacios de organización académica en los que los usuarios pueden almacenar información relacionada con sus materias o temas de estudio.

Cada libro puede contener:

- Título.
- Descripción.
- Contenido.
- Color e icono.
- Categoría.
- Semestre.
- Etiquetas.
- Notas asociadas.
- Archivos adjuntos.
- Configuración de visibilidad.

También permite marcar libros como favoritos, archivarlos y publicar su contenido.

### 2.2 Notas

Las notas permiten almacenar información relacionada con un libro específico.

Cada nota cuenta con un título y contenido, además de estados para administrar su visibilidad, archivado y condición de favorito.

Las notas mantienen una asociación con el libro al que pertenecen.

### 2.3 Archivos adjuntos

El módulo de archivos permite almacenar documentos y otros recursos asociados a los libros.

Administra los metadatos del archivo, su ubicación física, tamaño, tipo MIME, visibilidad y estado de favorito.

También permite consultar archivos públicos y aplicar filtros para localizar recursos.

## 3. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python | Lenguaje de programación |
| FastAPI | Framework para construir la API |
| SQLAlchemy | ORM para acceso a datos |
| Alembic | Administración de migraciones |
| PostgreSQL | Persistencia de información |
| Redis | Caché de recursos consultados |
| PyJWT | Validación de tokens JWT |
| Fernet | Cifrado de información sensible |
| Pydantic | Validación y serialización de datos |
| SlowAPI | Limitación de solicitudes |
| Uvicorn | Servidor ASGI |

## 4. Autenticación y autorización

BookService utiliza los tokens JWT emitidos por AuthService para identificar a los usuarios que realizan solicitudes.

Los endpoints requieren autenticación mediante el encabezado:

```http
Authorization: Bearer <ACCESS_TOKEN>
```

El servicio utiliza la dependencia `get_current_user` para validar el token y obtener el identificador UUID del usuario autenticado.

La validación contempla:

- Firma del token.
- Algoritmo de firma configurado.
- Emisor (`issuer`).
- Audiencia (`audience`).
- Vigencia del token.

El identificador del usuario se utiliza para filtrar los recursos privados y comprobar la propiedad de los registros antes de permitir operaciones sobre ellos.

Las consultas de recursos públicos también requieren un token válido, aunque permiten obtener información publicada por otros usuarios.

## 5. Protección de información mediante Fernet

BookService utiliza cifrado simétrico Fernet para proteger determinados campos almacenados en PostgreSQL.

Los campos cifrados se distribuyen de la siguiente manera:

**Libros:**

- `title`
- `description`
- `content`
- `category`
- `semester`
- `tags`

**Notas:**

- `title`
- `content`

Los datos se descifran antes de construir las respuestas de la API, permitiendo que el cliente reciba la información en su formato legible.

La clave de cifrado se obtiene de la configuración del servicio y debe mantenerse fuera del código fuente y del repositorio público.

Los archivos adjuntos se almacenan físicamente en el directorio:

```text
storage/attachments
```

## 6. Administración de caché con Redis

Redis se utiliza para almacenar temporalmente información consultada individualmente.

El objetivo es reducir consultas repetidas a PostgreSQL y mejorar el tiempo de respuesta de las operaciones de consulta.

Las claves utilizadas siguen estos formatos:

```text
book:{book_id}:{user_id}
note:{note_id}:{user_id}
attachment:{attachment_id}:{user_id}
```

La inclusión del identificador del usuario permite distinguir las entradas de caché correspondientes a cada propietario.

### 6.1 Invalidación de caché

Cuando un recurso cambia, el servicio invalida la entrada correspondiente en Redis.

Esto ocurre durante operaciones como:

- Actualización de libros.
- Eliminación de libros.
- Modificación del estado de libros.
- Actualización de notas.
- Eliminación de notas.
- Modificación del estado de notas.
- Actualización de archivos.
- Eliminación de archivos.
- Modificación de la visibilidad o estado de favorito de archivos.

### 6.2 Manejo de errores de Redis

Si Redis presenta errores, el servicio registra el incidente y continúa utilizando PostgreSQL cuando es posible.

De esta manera, la disponibilidad de Redis no se convierte necesariamente en un requisito absoluto para consultar los datos persistidos.

## 7. API de libros (Books)

El módulo de libros cuenta con diez endpoints.

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/books` | Crear un libro. |
| GET | `/books` | Consultar libros activos con paginación. |
| GET | `/books/archived` | Consultar libros archivados. |
| GET | `/books/public_books` | Consultar libros publicados. |
| GET | `/books/{book_id}` | Consultar un libro específico. |
| PUT | `/books/{book_id}` | Actualizar un libro. |
| DELETE | `/books/{book_id}` | Eliminar un libro. |
| POST | `/books/favorite` | Alternar el estado de favorito. |
| POST | `/books/archive` | Alternar el estado de archivado. |
| POST | `/books/publish` | Alternar la visibilidad pública. |

### Características principales

- Cada libro pertenece a un usuario.
- Los libros pueden tener un libro padre mediante `parent_id`.
- Las consultas de libros activos y archivados son independientes.
- Los resultados de las consultas de colección utilizan paginación.
- Los libros pueden publicarse para permitir su consulta mediante el endpoint de recursos públicos.
- Las operaciones de favorito, archivado y publicación alternan el estado correspondiente.
- Los campos sensibles se cifran mediante Fernet.

## 8. API de notas (Notes)

El módulo de notas cuenta con diez endpoints.

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/notes` | Crear una nota. |
| GET | `/notes/public_notes` | Consultar notas públicas de un libro. |
| GET | `/notes/{book_id}` | Consultar notas activas de un libro. |
| GET | `/notes/{book_id}/archived` | Consultar notas archivadas. |
| GET | `/notes/{book_id}/{note_id}` | Consultar una nota específica. |
| PUT | `/notes/{book_id}/{note_id}` | Actualizar una nota. |
| DELETE | `/notes/{book_id}/{note_id}` | Eliminar una nota. |
| POST | `/notes/favorite` | Alternar el estado de favorito. |
| POST | `/notes/archive` | Alternar el estado de archivado. |
| POST | `/notes/publish` | Alternar la visibilidad pública. |

### Características principales

- Cada nota está asociada a un libro mediante `book_id`.
- Las operaciones verifican que el libro y la nota correspondan al usuario autenticado.
- Las consultas distinguen entre notas activas, archivadas y públicas.
- Las colecciones utilizan paginación.
- Los usuarios pueden marcar notas como favoritas.
- Las notas pueden publicarse o retirarse de la consulta pública.
- Los campos `title` y `content` se protegen mediante Fernet.

## 9. API de archivos adjuntos (Attachments)

El módulo de archivos adjuntos cuenta con ocho endpoints.

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/attachments` | Subir un archivo adjunto. |
| GET | `/attachments/public` | Consultar archivos públicos. |
| GET | `/attachments` | Consultar archivos del usuario. |
| GET | `/attachments/{attachment_id}` | Consultar un archivo específico. |
| PUT | `/attachments/{attachment_id}` | Actualizar metadatos. |
| DELETE | `/attachments/{attachment_id}` | Eliminar un archivo. |
| POST | `/attachments/{attachment_id}/favorite` | Alternar el estado de favorito. |
| POST | `/attachments/{attachment_id}/public` | Alternar la visibilidad pública. |

### 9.1 Carga de archivos

La carga utiliza `multipart/form-data`.

Los datos principales son:

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `book_id` | UUID | Sí | Libro al que se asociará el archivo. |
| `is_public` | boolean | No | Define si el archivo será público. |
| `file` | archivo | Sí | Archivo que se desea cargar. |

El tamaño máximo permitido es de 50 MB.

Las extensiones admitidas son:

| Categoría | Extensiones |
|---|---|
| Documentos | `.pdf`, `.doc`, `.docx`, `.txt`, `.ppt`, `.pptx`, `.xls`, `.xlsx`, `.csv` |
| Imágenes | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif` |
| Videos | `.mp4`, `.webm`, `.mov` |
| Otros | `.zip` |

El servicio valida que el archivo no esté vacío, que tenga un nombre válido y que su extensión esté permitida.

También verifica que el libro asociado exista y pertenezca al usuario autenticado.

Los archivos se almacenan físicamente en `storage/attachments`, utilizando un nombre generado mediante UUID para evitar conflictos entre archivos.

### 9.2 Consulta y filtrado

El endpoint de consulta de archivos del usuario permite aplicar filtros por:

- Libro asociado.
- Categoría del archivo.
- Tipo MIME.
- Visibilidad pública.
- Estado de favorito.
- Nombre del archivo.

La consulta de archivos públicos permite filtrar por categoría, tipo MIME y nombre.

Ambas consultas utilizan paginación.

### 9.3 Eliminación

Al eliminar un archivo, el servicio realiza las siguientes operaciones:

1. Localiza el registro y verifica su propiedad.
2. Elimina el registro de PostgreSQL.
3. Invalida la entrada correspondiente en Redis.
4. Intenta eliminar el archivo físico del almacenamiento.
5. Registra el incidente si no es posible eliminar el archivo físico.

La eliminación del registro de base de datos no se revierte si falla la eliminación física del archivo.

## 10. Persistencia y modelos de información

BookService utiliza PostgreSQL como sistema de persistencia y SQLAlchemy para administrar las operaciones sobre los registros.

La base de datos utilizada es:

```text
nootra_books
```

Los principales recursos administrados son:

- Libros.
- Notas.
- Archivos adjuntos.

Los identificadores de los recursos utilizan UUID.

Los modelos incluyen información de propiedad mediante `user_id`, permitiendo filtrar los registros de acuerdo con el usuario autenticado.

Las operaciones de modificación utilizan transacciones para confirmar los cambios o realizar rollback cuando ocurre un error.

### 10.1 Migraciones

Alembic se utiliza para administrar la evolución del esquema de la base de datos.

Las migraciones permiten registrar y aplicar cambios estructurales sin depender de modificaciones manuales directas sobre las tablas.

Las operaciones de migración se administran desde el directorio del propio BookService.

## 11. Validación y manejo de errores

BookService utiliza Pydantic para validar los parámetros y cuerpos de las solicitudes.

También incorpora manejadores globales de excepciones para mantener una estructura uniforme de respuesta.

La estructura de error incluye los siguientes campos:

| Campo | Descripción |
|---|---|
| `type` | Identificador del tipo de error. |
| `title` | Descripción general. |
| `status` | Código HTTP. |
| `detail` | Explicación del problema. |
| `instance` | Ruta donde ocurrió el error. |
| `code` | Código interno del error. |
| `traceId` | Identificador de seguimiento. |
| `errors` | Detalles de validación, cuando corresponda. |

Los principales códigos de respuesta contemplados son:

| Código HTTP | Descripción |
|---|---|
| `200 OK` | Operación completada correctamente. |
| `201 Created` | Recurso creado correctamente. |
| `400 Bad Request` | Solicitud incorrecta o datos inválidos. |
| `401 Unauthorized` | Autenticación ausente o inválida. |
| `404 Not Found` | Recurso inexistente o no accesible para el usuario. |
| `429 Too Many Requests` | Se superó el límite de solicitudes. |
| `500 Internal Server Error` | Error inesperado del servidor. |

Los errores de validación de solicitudes se transforman en respuestas `400 Bad Request`, en lugar de utilizar el comportamiento predeterminado `422` de FastAPI.

## 12. Limitación de solicitudes

El servicio utiliza SlowAPI para controlar la frecuencia de solicitudes.

Los límites dependen del endpoint y de la operación.

Entre los límites documentados se encuentran:

| Operación | Límite |
|---|---|
| Crear libros | 20 solicitudes por minuto |
| Consultar libros activos | 50 solicitudes por minuto |
| Consultar libros individuales | 50 solicitudes por minuto |
| Crear notas | 20 solicitudes por minuto |
| Consultar notas individuales | 50 solicitudes por minuto |
| Cargar archivos | 10 solicitudes por minuto |
| Consultar archivos | 30 solicitudes por minuto |
| Consultar archivos individuales | 50 solicitudes por minuto |

Cuando se supera el límite, el servicio devuelve `429 Too Many Requests` e incluye información para indicar cuándo puede reintentarse la operación.

## 13. Seguimiento de solicitudes

BookService incorpora un middleware para registrar información relacionada con las solicitudes HTTP.

Cada solicitud cuenta con un identificador de seguimiento que permite relacionar los registros asociados a su procesamiento.

El identificador se devuelve mediante el encabezado:

```http
X-Request-ID: <REQUEST_ID>
```

La información registrada incluye:

- Identificador de solicitud.
- Ruta solicitada.
- Método HTTP.
- Código de respuesta.
- Tiempo de procesamiento.

Esta información facilita la identificación de errores y el análisis del comportamiento del servicio.

## 14. Integración con SubscriptionService

BookService administra los libros, notas y archivos adjuntos, mientras que SubscriptionService administra los planes y límites de consumo asociados a estos recursos.

La coordinación del consumo se contempla desde el cliente de Nootra.

El flujo definido para crear un libro es:

1. El cliente consulta a SubscriptionService si puede crear otro libro.
2. SubscriptionService verifica el límite del plan.
3. Si la operación está permitida, el cliente solicita la creación a BookService.
4. BookService procesa la creación.
5. Si la operación termina correctamente, el cliente notifica a SubscriptionService.
6. SubscriptionService incrementa el contador correspondiente.

Si BookService no consigue crear el recurso, no debe incrementarse el consumo.

Este mecanismo también contempla la actualización de los contadores cuando se eliminan recursos.

La comprobación de límites se coordina desde el cliente y no constituye por sí sola una protección que impida omitir la validación mediante llamadas directas a BookService.

## 15. Documentación y exploración de la API

BookService utiliza la documentación automática de FastAPI.

Las rutas disponibles son:

| Recurso | Ruta |
|---|---|
| Swagger UI | `/docs` |
| ReDoc | `/redoc` |
| OpenAPI JSON | `/openapi.json` |

Estas herramientas permiten consultar los endpoints, parámetros, esquemas de entrada y salida y probar las operaciones disponibles.

## 16. Consideraciones y límites de implementación

Es importante distinguir las funcionalidades documentadas de las capacidades que no están expuestas mediante endpoints.

- Los archivos adjuntos cuentan con operaciones de carga, consulta de metadatos, actualización y eliminación.
- La API documentada no incluye un endpoint específico para descargar archivos.
- Los campos `view_count`, `download_count` y `last_accessed_at` forman parte de los modelos, pero no se documentan endpoints específicos para incrementar esos contadores.
- Las consultas públicas requieren autenticación JWT.
- Redis funciona como caché y no sustituye a PostgreSQL como almacenamiento persistente.
- Los campos sensibles de libros y notas se cifran; no se debe asumir que todos los metadatos o archivos físicos utilizan el mismo mecanismo de cifrado.

## 17. Resumen técnico

| Característica | Descripción |
|---|---|
| Nombre | BookService |
| Versión | 1.1.0 |
| Lenguaje | Python |
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Migraciones | Alembic |
| Base de datos | `nootra_books` |
| Motor de base de datos | PostgreSQL |
| Caché | Redis |
| Autenticación | JWT Bearer |
| Cifrado | Fernet |
| Limitación de solicitudes | SlowAPI |
| Recursos administrados | Libros, notas y archivos adjuntos |
| Endpoints de libros | 10 |
| Endpoints de notas | 10 |
| Endpoints de archivos | 8 |
| Total de endpoints | 28 |
| Tamaño máximo de archivo | 50 MB |

BookService constituye el componente académico de almacenamiento y organización de Nootra. Su implementación permite administrar recursos de estudio de manera independiente, manteniendo la propiedad de los datos, el cifrado de información seleccionada y mecanismos de caché para optimizar las consultas.

Para conocer el contrato completo de cada operación, incluyendo parámetros, modelos, ejemplos de solicitudes y respuestas, debe consultarse el documento **BookService API Documentation**.