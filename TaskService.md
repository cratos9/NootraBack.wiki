# TaskService

## 1. Información general

TaskService es el microservicio encargado de administrar las tareas personales y los pendientes de los usuarios dentro de Nootra.

Permite crear, consultar, editar, completar y eliminar tareas. Cada tarea puede contener un título, descripción, prioridad, categoría, etiquetas y fechas de inicio y finalización.

El servicio diferencia tres estados para las tareas:

- `pending`: tarea pendiente.
- `completed`: tarea completada.
- `expired`: tarea vencida.

El estado de vencimiento se determina automáticamente utilizando la fecha límite de la tarea. No se almacena directamente en la base de datos, sino que se calcula al consultar los registros.

TaskService es gratuito e ilimitado, por lo que no necesita comunicarse con SubscriptionService.

### 1.1 Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python | Lenguaje de programación |
| FastAPI | Framework para desarrollar la API REST |
| SQLAlchemy | ORM para interactuar con PostgreSQL |
| Pydantic | Validación de datos y esquemas |
| PostgreSQL | Sistema de gestión de base de datos |
| PyJWT | Validación de tokens JWT |
| Uvicorn | Servidor ASGI |

### 1.2 Información del servicio

| Propiedad | Valor |
|---|---|
| Nombre | TaskService |
| Tecnología | Python / FastAPI |
| Base de datos | `nootra_tasks` |
| Tabla principal | `tasks` |
| Prefijo de rutas | `/tasks` |
| Autenticación | JWT Bearer |

## 2. Funcionamiento general

TaskService administra los pendientes personales de cada usuario.

Cada tarea se almacena de manera independiente y queda asociada al identificador del usuario autenticado.

El funcionamiento general comprende:

1. El usuario realiza una solicitud HTTP.
2. FastAPI valida el token JWT.
3. Se obtiene el identificador del usuario desde el claim `sub`.
4. Se ejecuta la operación solicitada.
5. Se valida la propiedad de la tarea cuando corresponde.
6. Se interactúa con PostgreSQL mediante SQLAlchemy.
7. Se devuelve la información solicitada.

El servicio mantiene aislada la información de cada usuario, evitando que una cuenta pueda consultar o modificar las tareas de otra.

## 3. API de tareas

TaskService dispone de siete endpoints para administrar las tareas personales.

### 3.1 Crear tarea

**Método:** `POST`

**Ruta:** `/tasks/`

**Autenticación:** Requerida.

Permite registrar una nueva tarea asociada al usuario autenticado.

Una tarea puede incluir título, descripción, prioridad, categoría, etiquetas y fechas de inicio y finalización.

#### Entrada

| Campo | Descripción | Obligatorio |
|---|---|---|
| `title` | Título de la tarea. | Sí |
| `description` | Descripción de la tarea. | No |
| `priority` | Prioridad asignada. | No |
| `category` | Categoría de la tarea. | No |
| `tags` | Lista de etiquetas. | No |
| `start_datetime` | Fecha y hora de inicio. | No |
| `end_datetime` | Fecha y hora límite. | No |
| `all_day` | Indica si la tarea corresponde a un día completo. | No |

La prioridad predeterminada es `medium`.

Las fechas pueden omitirse. Si no se proporciona `end_datetime`, la tarea no caduca automáticamente.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Validar los campos obligatorios.
3. Validar la prioridad y las fechas.
4. Crear la tarea con estado inicial `pending`.
5. Registrar `created_at` y `updated_at`.
6. Devolver la información completa de la tarea creada.

#### Salida

**Código esperado:** `201 Created`.

Se devuelve la información completa de la tarea, incluyendo su identificador, propietario, datos registrados, estado y fechas correspondientes.

### 3.2 Consultar tareas

**Método:** `GET`

**Ruta:** `/tasks/`

**Autenticación:** Requerida.

Permite recuperar las tareas pertenecientes al usuario autenticado.

Admite filtros opcionales que pueden combinarse para obtener resultados específicos.

#### Parámetros de consulta

| Parámetro | Descripción |
|---|---|
| `status` | Filtra por estado: `pending`, `completed` o `expired`. |
| `priority` | Filtra por prioridad. |
| `due_date_from` | Fecha inicial para filtrar por fecha límite. |
| `due_date_to` | Fecha final para filtrar por fecha límite. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Consultar únicamente las tareas del usuario autenticado.
3. Aplicar los filtros proporcionados.
4. Calcular el estado `expired` cuando corresponda.
5. Ordenar los resultados por fecha de creación descendente.
6. Devolver la lista de tareas.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve una lista de tareas con sus campos y el estado calculado correspondiente.

Si no existen tareas que cumplan los filtros, se devuelve una lista vacía.

#### Consideraciones

- Todos los filtros son opcionales.
- Los filtros pueden combinarse.
- Las tareas se ordenan de la más reciente a la más antigua.
- El estado `expired` se calcula durante la consulta.
- La consulta solamente incluye tareas del usuario autenticado.

### 3.3 Consultar tarea individual

**Método:** `GET`

**Ruta:** `/tasks/{task_id}`

**Autenticación:** Requerida.

Permite consultar la información completa de una tarea específica.

El identificador se proporciona mediante el parámetro de ruta `task_id`.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `task_id` | UUID | Identificador de la tarea que se desea consultar. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la tarea mediante su identificador y propietario.
3. Calcular su estado actual.
4. Devolver la información completa.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información completa de la tarea, incluyendo su estado actual.

La consulta verifica que la tarea pertenezca al usuario autenticado.

### 3.4 Editar tarea

**Método:** `PUT`

**Ruta:** `/tasks/{task_id}`

**Autenticación:** Requerida.

Permite modificar la información de una tarea existente.

#### Entrada

| Campo | Descripción |
|---|---|
| `title` | Nuevo título. |
| `description` | Nueva descripción. |
| `priority` | Nueva prioridad. |
| `category` | Nueva categoría. |
| `tags` | Nueva lista de etiquetas. |
| `start_datetime` | Nueva fecha de inicio. |
| `end_datetime` | Nueva fecha límite. |
| `all_day` | Indicador de tarea de día completo. |

El parámetro `task_id` identifica la tarea que se desea modificar.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la tarea.
3. Validar que pertenezca al usuario autenticado.
4. Validar los campos y las fechas.
5. Actualizar la información proporcionada.
6. Actualizar `updated_at`.
7. Devolver la información actualizada.

Este endpoint no modifica el estado de completado de la tarea.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada de la tarea.

### 3.5 Eliminar tarea

**Método:** `DELETE`

**Ruta:** `/tasks/{task_id}`

**Autenticación:** Requerida.

Permite eliminar una tarea perteneciente al usuario autenticado.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `task_id` | UUID | Identificador de la tarea que se desea eliminar. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la tarea.
3. Validar que pertenezca al usuario autenticado.
4. Eliminar el registro.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve un mensaje de confirmación de la eliminación.

### 3.6 Completar tarea

**Método:** `PATCH`

**Ruta:** `/tasks/{task_id}/complete`

**Autenticación:** Requerida.

Permite marcar una tarea como completada.

Esta operación actualiza el estado de la tarea y registra la fecha en que fue completada.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `task_id` | UUID | Identificador de la tarea. |

No requiere cuerpo de solicitud.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la tarea.
3. Validar que pertenezca al usuario autenticado.
4. Cambiar `status` a `completed`.
5. Registrar la fecha actual en `completed_at`.
6. Actualizar `updated_at`.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada de la tarea.

#### Consideraciones

Una tarea completada conserva su estado `completed`, incluso si su fecha límite ya pasó.

Por lo tanto, completar una tarea prevalece sobre la condición de vencimiento.

### 3.7 Desmarcar tarea

**Método:** `PATCH`

**Ruta:** `/tasks/{task_id}/uncomplete`

**Autenticación:** Requerida.

Permite volver a marcar como pendiente una tarea que anteriormente fue completada.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `task_id` | UUID | Identificador de la tarea. |

No requiere cuerpo de solicitud.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la tarea.
3. Validar que pertenezca al usuario autenticado.
4. Cambiar `status` a `pending`.
5. Limpiar `completed_at`.
6. Actualizar `updated_at`.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada de la tarea.

Después de desmarcarla, su estado podrá volver a ser `expired` si la fecha límite ya pasó.

## 4. Estados de las tareas

TaskService maneja tres estados para representar la situación de cada tarea.

### 4.1 Estados disponibles

| Estado | Descripción | Almacenamiento |
|---|---|---|
| `pending` | La tarea está pendiente y todavía no vence. | PostgreSQL |
| `completed` | La tarea fue marcada como completada. | PostgreSQL |
| `expired` | La tarea está pendiente y su fecha límite ya pasó. | Calculado al consultar |

El estado `expired` no se almacena directamente en la base de datos.

### 4.2 Cálculo del estado

El estado se determina mediante las siguientes reglas:

| Condición | Estado resultante |
|---|---|
| `status = completed` | `completed` |
| `status = pending` y `end_datetime` ya pasó | `expired` |
| `status = pending` y `end_datetime` todavía no pasó | `pending` |
| `status = pending` y no existe `end_datetime` | `pending` |

La condición de vencimiento únicamente se aplica cuando existe una fecha límite.

### 4.3 Ejemplo de funcionamiento

Supongamos que un usuario registra una tarea con los siguientes datos:

| Propiedad | Valor |
|---|---|
| Título | Entregar proyecto de programación |
| Prioridad | `high` |
| Estado almacenado | `pending` |
| Fecha límite | 2026-12-10 |

Mientras la fecha límite no haya pasado, la tarea se presenta como `pending`.

Cuando la fecha límite queda atrás y la tarea continúa sin completarse, su estado calculado pasa a ser `expired`.

Si el usuario completa la tarea, el estado cambia a `completed`, independientemente de que la fecha límite haya pasado.

Si posteriormente la desmarca, vuelve a `pending` y puede calcularse nuevamente como `expired`.

## 5. Prioridades y organización

### 5.1 Prioridades

Las tareas utilizan cuatro niveles de prioridad:

| Valor | Descripción |
|---|---|
| `low` | Prioridad baja. |
| `medium` | Prioridad media. |
| `high` | Prioridad alta. |
| `urgent` | Prioridad urgente. |

La prioridad predeterminada es `medium`.

### 5.2 Categorías

El campo `category` permite asociar una tarea con una categoría personalizada.

Se utiliza para organizar las actividades del usuario de acuerdo con sus necesidades.

El campo es opcional y admite hasta 100 caracteres.

### 5.3 Etiquetas

El campo `tags` permite asociar una lista de etiquetas de texto a una tarea.

Las etiquetas facilitan la clasificación y búsqueda de actividades.

Ejemplo:

```json
{
  "tags": [
    "carniboro",
    "queso",
    "compras"
  ]
}
```

Las etiquetas se almacenan como una lista de cadenas de texto utilizando JSONB en PostgreSQL.

### 5.4 Fechas

Las tareas pueden incluir:

- `start_datetime`: fecha y hora de inicio.
- `end_datetime`: fecha y hora límite.

Ambas fechas son opcionales.

Cuando existen las dos, la fecha de finalización no puede ser anterior a la fecha de inicio.

Las fechas deben manejarse con zona horaria y se recomienda almacenarlas en UTC.

### 5.5 Tareas de día completo

El campo `all_day` permite indicar si una tarea corresponde a un día completo.

Su valor predeterminado es `false`.

## 6. Base de datos

TaskService utiliza PostgreSQL y mantiene su propia base de datos independiente.

**Base de datos:** `nootra_tasks`

**Tabla principal:** `tasks`

### 6.1 Estructura de la tabla

| Campo | Tipo PostgreSQL | Restricciones | Descripción |
|---|---|---|---|
| `id` | UUID | Primary Key | Identificador único de la tarea. |
| `user_id` | UUID | NOT NULL | Identificador del propietario. |
| `title` | VARCHAR(150) | NOT NULL | Título de la tarea. |
| `description` | TEXT | NULL | Descripción de la tarea. |
| `priority` | VARCHAR(20) | NOT NULL, default `medium` | Prioridad. |
| `category` | VARCHAR(100) | NULL | Categoría personalizada. |
| `tags` | JSONB | NOT NULL, default `[]` | Lista de etiquetas. |
| `start_datetime` | TIMESTAMPTZ | NULL | Fecha de inicio. |
| `end_datetime` | TIMESTAMPTZ | NULL | Fecha límite. |
| `all_day` | BOOLEAN | NOT NULL, default `false` | Indicador de día completo. |
| `status` | VARCHAR(20) | NOT NULL, default `pending` | Estado almacenado. |
| `completed_at` | TIMESTAMPTZ | NULL | Fecha de finalización. |
| `created_at` | TIMESTAMPTZ | NOT NULL | Fecha de creación. |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Fecha de actualización. |

### 6.2 Restricciones

La tabla incorpora las siguientes reglas:

- El identificador `id` es una llave primaria UUID.
- `user_id` es obligatorio.
- `title` es obligatorio y admite hasta 150 caracteres.
- `description` es opcional.
- La prioridad debe pertenecer a los valores permitidos.
- El estado almacenado debe ser `pending` o `completed`.
- `tags` debe contener una lista de cadenas de texto.
- Si existen ambas fechas, `end_datetime` no puede ser anterior a `start_datetime`.
- `expired` no se almacena como estado.

### 6.3 Índices

Se utilizan índices para facilitar las consultas por usuario y estado.

| Índice | Propósito |
|---|---|
| `user_id` | Recuperar las tareas de un usuario. |
| `user_id` + `status` | Filtrar tareas por usuario y estado almacenado. |
| `user_id` + `end_datetime` | Consultar tareas por usuario y fecha límite. |

## 7. Arquitectura interna

TaskService organiza sus responsabilidades para separar la recepción de solicitudes, la lógica de negocio y el acceso a datos.

### 7.1 Routes

Las rutas reciben las solicitudes HTTP y exponen las operaciones disponibles para administrar las tareas.

Son responsables de coordinar la ejecución de las funciones correspondientes y devolver las respuestas de la API.

### 7.2 Schemas

Los esquemas Pydantic permiten validar los datos de entrada y definir la estructura de las respuestas.

Se utilizan para controlar los campos permitidos y evitar que se procesen datos que no cumplen las reglas establecidas.

### 7.3 Models

Los modelos SQLAlchemy representan las entidades almacenadas en PostgreSQL.

El modelo principal es `Task`, que define los atributos de las tareas y sus restricciones.

### 7.4 Services

La capa de servicios concentra las reglas de negocio.

Entre sus responsabilidades se encuentran:

- Crear tareas.
- Consultar tareas.
- Aplicar filtros.
- Calcular estados.
- Actualizar información.
- Completar y desmarcar tareas.
- Eliminar registros.

### 7.5 Repositories

La capa de repositorios concentra las operaciones de acceso a datos mediante SQLAlchemy.

Permite mantener separadas las consultas y modificaciones de PostgreSQL respecto de las reglas de negocio.

### 7.6 Dependencies

Las dependencias proporcionan los recursos necesarios para ejecutar las operaciones.

Incluyen la sesión de base de datos y la validación del usuario autenticado mediante JWT.

## 8. Seguridad

### 8.1 Autenticación JWT

Los endpoints protegidos requieren un token JWT válido.

El cliente debe incluirlo en la cabecera HTTP:

```http
Authorization: Bearer <ACCESS_TOKEN>
```

El servicio utiliza PyJWT para validar los tokens emitidos por AuthService.

### 8.2 Validación de identidad

El identificador del usuario se obtiene del claim `sub`.

Este valor permite identificar al propietario de las tareas y aplicar las restricciones de acceso correspondientes.

### 8.3 Aislamiento de información

Todas las operaciones que consultan o modifican tareas consideran el identificador del usuario autenticado.

Esto permite garantizar que:

- Un usuario solamente consulte sus propias tareas.
- Un usuario solamente pueda modificar sus propias tareas.
- Un usuario solamente pueda completar sus propias tareas.
- Un usuario solamente pueda eliminar sus propias tareas.

La validación de propiedad se realiza antes de permitir las operaciones sobre un registro.

### 8.4 Independencia de AuthService

TaskService valida los tokens emitidos por AuthService, pero mantiene su propia base de datos.

No necesita consultar directamente la base de datos de autenticación para identificar al propietario de una tarea.

## 9. Integración con otros servicios

TaskService funciona como un microservicio independiente dentro de Nootra.

### 9.1 AuthService

Utiliza los tokens JWT emitidos por AuthService para autenticar a los usuarios y obtener su identificador.

### 9.2 SubscriptionService

TaskService no consulta SubscriptionService.

Las tareas son gratuitas e ilimitadas, por lo que no requieren comprobar límites de suscripción ni registrar consumo de recursos.

### 9.3 CalendarService

TaskService y CalendarService administran información temporal, pero tienen responsabilidades diferentes.

| TaskService | CalendarService |
|---|---|
| Administra pendientes y actividades por realizar. | Administra eventos y acontecimientos programados. |
| La fecha de inicio es opcional. | La fecha de inicio es obligatoria. |
| La fecha límite es opcional. | La fecha de finalización es obligatoria. |
| No necesita una fecha para existir. | Cada evento debe tener inicio y finalización. |
| Utiliza categorías y etiquetas. | Utiliza colores y prioridades para organizar eventos. |
| No representa eventos recurrentes. | No implementa eventos recurrentes. |

Ambos servicios mantienen sus propios modelos y tablas independientes.

## 10. Reglas de negocio

Las principales reglas que rigen el funcionamiento de TaskService son:

1. No existe un límite de tareas por usuario.
2. No se consulta SubscriptionService.
3. La prioridad predeterminada es `medium`.
4. El estado inicial de una tarea es `pending`.
5. La caducidad se calcula automáticamente.
6. El estado `expired` no se almacena en PostgreSQL.
7. Completar una tarea prevalece sobre su fecha de vencimiento.
8. Al desmarcar una tarea, su estado vuelve a `pending`.
9. Una tarea sin fecha límite no caduca automáticamente.
10. Los filtros de consulta son opcionales y pueden combinarse.
11. Las fechas deben manejarse con zona horaria; se recomienda utilizar UTC.
12. Cada tarea pertenece exclusivamente al usuario que la creó.

## 11. Documentación interactiva

TaskService utiliza FastAPI para generar su documentación OpenAPI.

La documentación permite consultar las rutas, parámetros, esquemas y respuestas disponibles.

Las interfaces de documentación proporcionadas por FastAPI utilizan las rutas predeterminadas:

| Ruta | Descripción |
|---|---|
| `/docs` | Interfaz Swagger UI. |
| `/redoc` | Documentación ReDoc. |
| `/openapi.json` | Especificación OpenAPI. |

Desde Swagger UI se pueden probar las operaciones de la API proporcionando un token JWT válido.

## 12. Resumen técnico

| Característica | Descripción |
|---|---|
| Servicio | TaskService |
| Lenguaje | Python |
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Validación | Pydantic |
| Base de datos | PostgreSQL |
| Base de datos específica | `nootra_tasks` |
| Tabla principal | `tasks` |
| Autenticación | JWT mediante PyJWT |
| Endpoints funcionales | 7 |
| Estados | `pending`, `completed`, `expired` |
| Prioridades | `low`, `medium`, `high`, `urgent` |
| Categorías | Opcionales |
| Etiquetas | Lista de cadenas JSONB |
| Fecha de inicio | Opcional |
| Fecha límite | Opcional |
| Paginación | No especificada |
| Límite de tareas | Ilimitado |
| Integración con SubscriptionService | No requerida |

TaskService proporciona las herramientas necesarias para organizar y dar seguimiento a los pendientes personales de los estudiantes. Su lógica de estados permite distinguir las tareas pendientes, completadas y vencidas sin almacenar estados temporales innecesarios, manteniendo la información organizada y aislada por usuario.