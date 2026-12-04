# FastNotesService

## 1. Información general

FastNotesService es el microservicio encargado de gestionar las notas rápidas personales de los usuarios dentro de Nootra.

Su propósito es proporcionar una forma sencilla de almacenar información breve que el usuario necesita tener disponible rápidamente, mediante notas similares a post-its digitales.

Cada nota pertenece exclusivamente al usuario que la creó y contiene un texto de hasta 150 caracteres, además de un color seleccionado de una lista predefinida.

El servicio permite crear, consultar y eliminar notas. No contempla operaciones para editar su contenido, marcarlas como completadas o establecer fechas de vencimiento.

FastNotesService es un servicio gratuito e ilimitado, por lo que no necesita comunicarse con SubscriptionService.

### 1.1 Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python | Lenguaje de programación |
| FastAPI | Framework para desarrollar la API REST |
| SQLAlchemy | ORM para interactuar con PostgreSQL |
| Pydantic | Validación de datos y esquemas de respuesta |
| PostgreSQL | Sistema de gestión de base de datos |
| PyJWT | Validación de tokens JWT |
| Uvicorn | Servidor ASGI |

### 1.2 Información de la aplicación

| Propiedad | Valor |
|---|---|
| Nombre | Fast Notes Service |
| Versión | 1.0.0 |
| Framework | FastAPI |
| Etiqueta de endpoints | Fast Notes |
| Base de datos | nootra_fastnotes |

### 1.3 Rutas disponibles

El servicio utiliza el siguiente prefijo para las operaciones relacionadas con notas:

```text
/fast-notes
```

Los endpoints disponibles son:

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/fast-notes/` | Crear una nota rápida. |
| GET | `/fast-notes/` | Consultar las notas del usuario autenticado. |
| DELETE | `/fast-notes/{note_id}` | Eliminar una nota específica. |
| GET | `/health` | Comprobar el estado básico del servicio. |

El router se registra directamente desde `main.py`, sin agregar un prefijo global `/api`.

## 2. Funcionamiento general

FastNotesService permite almacenar información breve mediante notas personales.

Cada nota contiene tres elementos principales:

- Texto de la nota.
- Color seleccionado.
- Fecha de creación.

El identificador del propietario se obtiene del token JWT y no se recibe directamente desde el cliente.

El funcionamiento general comprende:

1. El usuario realiza una solicitud autenticada.
2. FastAPI valida el token JWT.
3. El servicio obtiene el identificador del usuario.
4. Se ejecuta la operación solicitada.
5. El repositorio interactúa con PostgreSQL.
6. El servicio devuelve el resultado correspondiente.

## 3. API de notas rápidas

### 3.1 Crear nota rápida

**Método:** `POST`

**Ruta:** `/fast-notes/`

**Autenticación:** Requerida.

Permite crear una nueva nota rápida asociada al usuario autenticado.

El usuario debe proporcionar el contenido de la nota y seleccionar uno de los colores disponibles.

#### Entrada

```json
{
  "note": "Recordar terminar la actividad de programación.",
  "color": "yellow"
}
```

#### Validaciones

| Campo | Regla |
|---|---|
| `note` | Obligatorio. |
| `note` | Debe contener al menos un carácter. |
| `note` | No puede estar vacío ni contener únicamente espacios. |
| `note` | Máximo 150 caracteres. |
| `note` | Se eliminan los espacios al principio y al final mediante `strip()`. |
| `color` | Obligatorio. |
| `color` | Debe pertenecer a la lista de colores permitidos. |

Colores disponibles:

- `yellow`
- `green`
- `red`
- `pink`
- `blue`
- `purple`
- `orange`

El identificador del propietario se obtiene del claim `sub` del JWT.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Validar que el texto no esté vacío.
3. Comprobar que el texto no supere los 150 caracteres.
4. Eliminar espacios en blanco al principio y al final.
5. Validar que el color sea permitido.
6. Crear el registro en la tabla `fast_notes`.
7. Confirmar la transacción mediante `commit()`.
8. Recuperar los valores actualizados mediante `refresh()`.
9. Devolver la nota creada.

#### Salida

**Código esperado:** `201 Created`.

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "note": "Recordar terminar la actividad de programación.",
  "color": "yellow",
  "created_at": "2026-12-03T16:30:00Z"
}
```

#### Respuestas posibles

| Código | Descripción |
|---|---|
| `201 Created` | Nota creada correctamente. |
| `401 Unauthorized` | Token inválido, expirado o con identificador incorrecto. |
| `403 Forbidden` | No se proporcionaron credenciales o no se utilizó el esquema Bearer requerido. |
| `422 Unprocessable Entity` | Los datos enviados no cumplen las validaciones. |
| `500 Internal Server Error` | Error interno durante la creación. |

### 3.2 Consultar notas rápidas

**Método:** `GET`

**Ruta:** `/fast-notes/`

**Autenticación:** Requerida.

Permite consultar todas las notas rápidas pertenecientes al usuario autenticado.

La consulta utiliza el identificador obtenido del JWT para recuperar únicamente los registros del propietario.

Los resultados se ordenan por fecha de creación descendente, mostrando primero las notas más recientes.

#### Entrada

No requiere cuerpo de solicitud ni parámetros obligatorios.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Consultar los registros de la tabla `fast_notes`.
3. Filtrar los resultados por el identificador del usuario autenticado.
4. Ordenar las notas por `created_at` de forma descendente.
5. Devolver la lista de resultados.

#### Salida

**Código esperado:** `200 OK`.

Ejemplo cuando existen notas:

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "note": "Recordar terminar la actividad de programación.",
    "color": "yellow",
    "created_at": "2026-12-03T16:30:00Z"
  },
  {
    "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
    "note": "Preparar documentación de Nootra.",
    "color": "blue",
    "created_at": "2026-12-02T11:15:00Z"
  }
]
```

Si el usuario no tiene notas registradas:

```json
[]
```

#### Respuestas posibles

| Código | Descripción |
|---|---|
| `200 OK` | Notas obtenidas correctamente. |
| `401 Unauthorized` | Token inválido o expirado. |
| `403 Forbidden` | No se proporcionaron credenciales o no se utilizó el esquema Bearer requerido. |
| `500 Internal Server Error` | Error interno durante la consulta. |

#### Consideraciones

- Solamente se consultan las notas del usuario autenticado.
- Los resultados se ordenan por fecha de creación descendente.
- No se implementa paginación.
- Si no existen notas, se devuelve una lista vacía.
- La consulta no modifica los registros almacenados.

### 3.3 Eliminar nota rápida

**Método:** `DELETE`

**Ruta:** `/fast-notes/{note_id}`

**Autenticación:** Requerida.

Permite eliminar una nota rápida perteneciente al usuario autenticado.

El identificador de la nota se proporciona mediante el parámetro de ruta `note_id`.

El servicio verifica que el registro exista y que pertenezca al usuario que realiza la solicitud.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `note_id` | UUID | Identificador de la nota que se desea eliminar. |

Ejemplo:

```http
DELETE /fast-notes/a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

No requiere cuerpo de solicitud.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Recibir el identificador de la nota.
3. Buscar el registro mediante su identificador y propietario.
4. Comprobar que la nota exista y pertenezca al usuario.
5. Si no existe o pertenece a otro usuario, devolver un error `404 Not Found`.
6. Eliminar el registro.
7. Confirmar la operación mediante `commit()`.
8. Devolver un mensaje de confirmación.

#### Salida

**Código esperado:** `200 OK`.

```json
{
  "message": "Fast note deleted successfully"
}
```

#### Respuestas posibles

| Código | Descripción |
|---|---|
| `200 OK` | Nota eliminada correctamente. |
| `401 Unauthorized` | Token inválido o expirado. |
| `403 Forbidden` | No se proporcionaron credenciales o no se utilizó el esquema Bearer requerido. |
| `404 Not Found` | La nota no existe o no pertenece al usuario autenticado. |
| `422 Unprocessable Entity` | El identificador no tiene un formato UUID válido. |
| `500 Internal Server Error` | Error interno durante la eliminación. |

#### Consideraciones

- El usuario solamente puede eliminar sus propias notas.
- La búsqueda verifica tanto el UUID como el `user_id`.
- No se revela si un registro existe cuando pertenece a otro usuario.
- La operación se confirma mediante `commit()`.
- Si ocurre una excepción, se realiza un `rollback()`.

## 4. Comprobación de estado

### 4.1 Health Check

**Método:** `GET`

**Ruta:** `/health`

**Autenticación:** No requerida.

Permite comprobar que la aplicación responde correctamente a las solicitudes HTTP.

#### Entrada

No requiere parámetros, headers de autenticación ni cuerpo de solicitud.

#### Salida

**Código esperado:** `200 OK`.

```json
{
  "status": "ok",
  "service": "Fast Notes Service"
}
```

#### Consideraciones

- Es un endpoint público.
- No utiliza la dependencia `get_current_user`.
- No comprueba la conexión con PostgreSQL.
- Su finalidad es comprobar la disponibilidad básica de la aplicación.

## 5. Validaciones y reglas de negocio

FastNotesService utiliza Pydantic para validar los datos recibidos y SQLAlchemy para aplicar restricciones adicionales en la base de datos.

### 5.1 Reglas del contenido

El contenido de una nota debe cumplir las siguientes condiciones:

- Tener al menos un carácter.
- No estar vacío.
- No contener únicamente espacios en blanco.
- No superar los 150 caracteres.
- Eliminar los espacios al principio y al final antes de almacenarse.

### 5.2 Reglas de colores

Los colores permitidos son:

| Color | Valor |
|---|---|
| Amarillo | `yellow` |
| Verde | `green` |
| Rojo | `red` |
| Rosa | `pink` |
| Azul | `blue` |
| Morado | `purple` |
| Naranja | `orange` |

No se permiten colores diferentes a los establecidos.

### 5.3 Reglas generales

| Regla | Descripción |
|---|---|
| Propiedad | Cada nota pertenece exclusivamente a un usuario. |
| Cantidad | No existe un límite de notas por usuario. |
| Edición | No se permite editar una nota después de crearla. |
| Eliminación | El usuario puede eliminar sus propias notas. |
| Vencimiento | Las notas no caducan automáticamente. |
| Completado | No existe una operación para marcar notas como completadas. |
| Suscripciones | No se consulta SubscriptionService. |
| Identificador | Cada nota utiliza un UUID. |
| Fecha | `created_at` se genera automáticamente. |

## 6. Arquitectura interna

FastNotesService mantiene separadas las responsabilidades de sus componentes para facilitar el mantenimiento y la organización del código.

### 6.1 Routes

Las rutas reciben las solicitudes HTTP y coordinan la ejecución de las operaciones correspondientes.

El router de notas se registra directamente en la aplicación FastAPI.

### 6.2 Schemas

Los esquemas Pydantic validan los datos de entrada y establecen la estructura de las respuestas.

Los principales esquemas son:

| Esquema | Responsabilidad |
|---|---|
| `FastNoteCreate` | Validar el contenido y color de una nota nueva. |
| `FastNoteResponse` | Definir los campos devueltos al cliente. |

`FastNoteResponse` utiliza `ConfigDict(from_attributes=True)` para permitir la construcción de respuestas a partir de los atributos de los modelos SQLAlchemy.

### 6.3 Models

El modelo `FastNote` representa la entidad almacenada en PostgreSQL.

Define los campos, tipos de datos y restricciones correspondientes a una nota rápida.

### 6.4 Services

El módulo `services/fast_note.py` contiene la lógica de negocio.

Sus funciones principales son:

| Función | Responsabilidad |
|---|---|
| `create_fast_note()` | Crear una nota y confirmar la transacción. |
| `get_fast_notes()` | Recuperar las notas del usuario. |
| `delete_fast_note()` | Comprobar la propiedad y eliminar una nota. |

También administra el manejo de excepciones y el registro de eventos mediante `logging`.

### 6.5 Repositories

El módulo `repositories/fast_note.py` contiene las operaciones de acceso a datos.

| Función | Responsabilidad |
|---|---|
| `create()` | Construir y agregar una nota a la sesión. |
| `get_all()` | Consultar las notas de un usuario. |
| `get_by_id()` | Buscar una nota por identificador y propietario. |
| `delete()` | Eliminar un registro existente. |

El repositorio concentra las consultas SQLAlchemy y permite mantener separada la persistencia de la lógica de negocio.

### 6.6 Dependencies

Las dependencias proporcionan los recursos necesarios para procesar las solicitudes.

Entre ellas se encuentran:

- La sesión de base de datos.
- La validación del usuario autenticado mediante JWT.

### 6.7 Core

El módulo `core` centraliza la configuración de la aplicación y los mecanismos de seguridad.

Incluye la configuración mediante `pydantic-settings` y la validación de tokens JWT.

### 6.8 Database

El módulo `database` administra la conexión con PostgreSQL y la creación de sesiones SQLAlchemy.

## 7. Base de datos

FastNotesService utiliza PostgreSQL y mantiene su propia base de datos independiente.

**Base de datos:** `nootra_fastnotes`

**Tabla principal:** `fast_notes`

### 7.1 Estructura de la tabla

| Campo | Tipo PostgreSQL | Restricciones | Descripción |
|---|---|---|---|
| `id` | UUID | Primary Key, NOT NULL | Identificador único de la nota. |
| `user_id` | UUID | NOT NULL, indexado | Identificador del propietario. |
| `note` | VARCHAR(150) | NOT NULL | Contenido de la nota. |
| `color` | VARCHAR(20) | NOT NULL | Color asignado. |
| `created_at` | TIMESTAMPTZ | NOT NULL | Fecha de creación. |

### 7.2 Restricciones e índices

El modelo incorpora las siguientes restricciones:

| Restricción | Descripción |
|---|---|
| `ck_fast_notes_note_not_empty` | Impide almacenar contenido vacío después de aplicar `trim()`. |
| `ck_fast_notes_color` | Limita los colores a los valores permitidos. |

También se crea un índice sobre `user_id` para facilitar las consultas de notas por propietario.

No se necesita una tabla adicional para los colores ni una relación de llave foránea con AuthService, debido a que cada servicio mantiene su propia base de datos independiente.

### 7.3 Gestión de sesiones

SQLAlchemy utiliza un motor configurado con `pool_pre_ping=True` para comprobar la disponibilidad de las conexiones antes de utilizarlas.

La fábrica de sesiones utiliza:

```python
SessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    expire_on_commit=False
)
```

La función `get_db()` proporciona una sesión mediante las dependencias de FastAPI y se encarga de cerrarla al finalizar su uso.

## 8. Seguridad

### 8.1 Autenticación JWT

Todos los endpoints relacionados con las notas requieren un token JWT válido.

La autenticación utiliza `HTTPBearer` y la dependencia `get_current_user`.

El cliente debe enviar el token mediante la cabecera:

```http
Authorization: Bearer {accessToken}
```

### 8.2 Validación del token

El módulo `core/security.py` utiliza PyJWT para validar:

- Firma del token.
- Algoritmo configurado.
- Emisor (`issuer`).
- Audiencia (`audience`).
- Expiración, cuando el token contiene el claim `exp`.
- Existencia del claim `sub`.
- Conversión del identificador del usuario a UUID.

El servicio valida los tokens recibidos, pero no se encarga de emitirlos ni renovarlos.

### 8.3 Aislamiento de información

El identificador del usuario se obtiene del claim `sub`.

Todas las consultas de notas utilizan este identificador para filtrar los registros.

En particular, la eliminación comprueba simultáneamente:

- El identificador de la nota.
- El identificador de su propietario.

Esto impide que un usuario pueda consultar o eliminar notas de otra cuenta.

### 8.4 Manejo de transacciones

Las operaciones de escritura utilizan `commit()` para confirmar los cambios.

Si ocurre una excepción durante una operación, se utiliza `rollback()` para revertir la transacción.

Los errores también se registran mediante el módulo `logging`.

## 9. Configuración del servicio

FastNotesService utiliza `pydantic-settings` para obtener sus parámetros de configuración desde un archivo `.env` o variables de entorno.

Los parámetros utilizados son:

| Variable | Descripción |
|---|---|
| `APP_NAME` | Nombre de la aplicación. |
| `DEBUG` | Modo de depuración. |
| `PORT` | Puerto de ejecución. |
| `DATABASE_URL` | Cadena de conexión con PostgreSQL. |
| `SECRET_KEY` | Clave para validar los JWT. |
| `JWT_ALGORITHM` | Algoritmo de firma autorizado. |
| `JWT_ISSUER` | Emisor esperado del token. |
| `JWT_AUDIENCE` | Audiencia esperada del token. |

Los valores sensibles deben mantenerse fuera del código fuente y no deben publicarse en el repositorio.

## 10. Documentación interactiva

FastAPI genera automáticamente la documentación OpenAPI del servicio.

Las rutas predeterminadas son:

| Ruta | Descripción |
|---|---|
| `/docs` | Interfaz Swagger UI. |
| `/redoc` | Documentación ReDoc. |
| `/openapi.json` | Especificación OpenAPI. |

La interfaz Swagger permite consultar los endpoints, revisar los esquemas y probar las solicitudes.

Para utilizar las operaciones protegidas desde Swagger, se debe proporcionar un token JWT válido.

## 11. Resumen técnico

| Característica | Descripción |
|---|---|
| Servicio | FastNotesService |
| Tecnología | Python / FastAPI |
| ORM | SQLAlchemy |
| Validación | Pydantic |
| Base de datos | PostgreSQL |
| Autenticación | JWT mediante PyJWT |
| Tabla principal | `fast_notes` |
| Endpoints funcionales | 3 |
| Endpoint de salud | 1 |
| Límite de caracteres | 150 |
| Colores disponibles | 7 |
| Paginación | No implementada |
| Edición de notas | No implementada |
| Límite de notas | Ilimitado |
| Integración con SubscriptionService | No requerida |

FastNotesService proporciona un mecanismo independiente para almacenar información breve dentro de Nootra. Su alcance reducido permite mantener una implementación sencilla, con validaciones de entrada, aislamiento de información por usuario y persistencia mediante PostgreSQL.