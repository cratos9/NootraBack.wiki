# CalendarService

## 1. Información general

CalendarService es el microservicio encargado de administrar los eventos y acontecimientos programados en el calendario personal de los usuarios de Nootra.

Permite registrar reuniones, clases, citas, cumpleaños, actividades y otros acontecimientos que ocurrirán en una fecha y hora determinada.

A diferencia de TaskService, que administra pendientes y actividades por realizar, CalendarService se enfoca en eventos programados que tienen una fecha de inicio y una fecha de finalización.

El servicio permite crear, consultar, editar, completar y eliminar eventos. También administra prioridades, colores y eventos de día completo.

CalendarService es gratuito e ilimitado, por lo que no necesita comunicarse con SubscriptionService.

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
| Nombre | CalendarService |
| Tecnología | Python / FastAPI |
| Base de datos | `nootra_calendar` |
| Tabla principal | `events` |
| Prefijo de rutas | `/calendar/events` |
| Autenticación | JWT Bearer |

## 2. Funcionamiento general

CalendarService administra los eventos personales de cada usuario.

Cada evento se almacena de manera independiente y queda asociado al identificador del usuario autenticado.

El funcionamiento general comprende:

1. El usuario realiza una solicitud HTTP.
2. FastAPI recibe la solicitud.
3. Se valida el token JWT.
4. Se obtiene el identificador del usuario autenticado.
5. Se ejecuta la operación solicitada.
6. Se valida la propiedad del evento cuando corresponde.
7. Se interactúa con PostgreSQL mediante SQLAlchemy.
8. Se devuelve la información solicitada.

El servicio mantiene aislada la información de cada usuario, evitando que una cuenta pueda consultar o modificar eventos pertenecientes a otra.

## 3. API de eventos

CalendarService dispone de siete endpoints para administrar los eventos del calendario personal.

### 3.1 Crear evento

**Método:** `POST`

**Ruta:** `/calendar/events/`

**Autenticación:** Requerida.

Permite registrar un nuevo evento en el calendario del usuario autenticado.

Cada evento debe contar con un título, una fecha de inicio y una fecha de finalización.

#### Entrada

| Campo | Descripción | Obligatorio |
|---|---|---|
| `title` | Título del evento. | Sí |
| `description` | Descripción del evento. | No |
| `priority` | Prioridad asignada. | No |
| `color` | Color utilizado para identificar el evento. | No |
| `start_datetime` | Fecha y hora de inicio. | Sí |
| `end_datetime` | Fecha y hora de finalización. | Sí |
| `all_day` | Indica si el evento corresponde a un día completo. | No |

Valores predeterminados:

- `priority`: `medium`.
- `color`: `blue`.
- `all_day`: `false`.
- `is_completed`: `false`.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Validar los campos obligatorios.
3. Validar la prioridad, el color y las fechas.
4. Crear el evento con `is_completed = false`.
5. Registrar `created_at` y `updated_at`.
6. Devolver la información completa del evento.

#### Salida

**Código esperado:** `201 Created`.

Se devuelve la información completa del evento creado, incluyendo su identificador, propietario, fechas, prioridad, color y estado.

### 3.2 Consultar eventos

**Método:** `GET`

**Ruta:** `/calendar/events/`

**Autenticación:** Requerida.

Permite recuperar los eventos pertenecientes al usuario autenticado.

Admite filtros opcionales que pueden combinarse para obtener resultados específicos.

#### Parámetros de consulta

| Parámetro | Descripción |
|---|---|
| `status` | Filtra por estado: `pending`, `completed` o `expired`. |
| `priority` | Filtra por prioridad. |
| `start_date_from` | Fecha inicial del filtro. |
| `start_date_to` | Fecha final del filtro. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Consultar únicamente los eventos del usuario autenticado.
3. Aplicar los filtros proporcionados.
4. Calcular el estado de los eventos.
5. Ordenar los resultados por fecha de inicio ascendente.
6. Devolver la lista de eventos.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve una lista de eventos con sus campos y el estado calculado correspondiente.

Si no existen eventos que cumplan los filtros, se devuelve una lista vacía.

#### Consideraciones

- Todos los filtros son opcionales.
- Los filtros pueden combinarse.
- Los eventos se ordenan por fecha de inicio ascendente.
- El estado `expired` se calcula durante la consulta.
- La consulta solamente incluye eventos del usuario autenticado.

### 3.3 Consultar evento individual

**Método:** `GET`

**Ruta:** `/calendar/events/{event_id}`

**Autenticación:** Requerida.

Permite consultar la información completa de un evento específico.

El identificador se proporciona mediante el parámetro de ruta `event_id`.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `event_id` | UUID | Identificador del evento que se desea consultar. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el evento mediante su identificador y propietario.
3. Calcular su estado actual.
4. Devolver la información completa.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información completa del evento, incluyendo su estado actual.

La consulta verifica que el evento pertenezca al usuario autenticado.

### 3.4 Editar evento

**Método:** `PUT`

**Ruta:** `/calendar/events/{event_id}`

**Autenticación:** Requerida.

Permite modificar la información de un evento existente.

#### Entrada

| Campo | Descripción |
|---|---|
| `title` | Nuevo título. |
| `description` | Nueva descripción. |
| `priority` | Nueva prioridad. |
| `color` | Nuevo color. |
| `start_datetime` | Nueva fecha de inicio. |
| `end_datetime` | Nueva fecha de finalización. |
| `all_day` | Indicador de evento de día completo. |

El parámetro `event_id` identifica el evento que se desea modificar.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el evento.
3. Validar que pertenezca al usuario autenticado.
4. Validar los campos y las fechas.
5. Actualizar la información proporcionada.
6. Actualizar `updated_at`.
7. Devolver la información actualizada.

Este endpoint no modifica el estado de completado del evento.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada del evento.

### 3.5 Eliminar evento

**Método:** `DELETE`

**Ruta:** `/calendar/events/{event_id}`

**Autenticación:** Requerida.

Permite eliminar un evento perteneciente al usuario autenticado.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `event_id` | UUID | Identificador del evento que se desea eliminar. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el evento.
3. Validar que pertenezca al usuario autenticado.
4. Eliminar el registro.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve un mensaje de confirmación de la eliminación.

### 3.6 Completar evento

**Método:** `PATCH`

**Ruta:** `/calendar/events/{event_id}/complete`

**Autenticación:** Requerida.

Permite marcar un evento como completado.

Esta operación actualiza el estado del evento y registra la fecha en que fue completado.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `event_id` | UUID | Identificador del evento. |

No requiere cuerpo de solicitud.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el evento.
3. Validar que pertenezca al usuario autenticado.
4. Cambiar `is_completed` a `true`.
5. Registrar la fecha actual en `completed_at`.
6. Actualizar `updated_at`.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada del evento.

#### Consideraciones

Un evento completado conserva su estado `completed`, incluso si su fecha de finalización ya pasó.

Por lo tanto, completar un evento prevalece sobre la condición de vencimiento.

### 3.7 Desmarcar evento

**Método:** `PATCH`

**Ruta:** `/calendar/events/{event_id}/uncomplete`

**Autenticación:** Requerida.

Permite volver a marcar como pendiente un evento que anteriormente fue completado.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `event_id` | UUID | Identificador del evento. |

No requiere cuerpo de solicitud.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el evento.
3. Validar que pertenezca al usuario autenticado.
4. Cambiar `is_completed` a `false`.
5. Limpiar `completed_at`.
6. Actualizar `updated_at`.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada del evento.

Después de desmarcarlo, su estado podrá volver a ser `expired` si su fecha de finalización ya pasó.

## 4. Estados de los eventos

CalendarService maneja tres estados para representar la situación de cada evento.

### 4.1 Estados disponibles

| Estado | Descripción | Almacenamiento |
|---|---|---|
| `pending` | El evento no está completado y todavía no vence. | Calculado |
| `completed` | El evento fue marcado como completado. | PostgreSQL |
| `expired` | El evento no está completado y su fecha de finalización ya pasó. | Calculado |

El estado `expired` no se almacena directamente en la base de datos.

### 4.2 Cálculo del estado

El estado se determina mediante las siguientes reglas:

| Condición | Estado resultante |
|---|---|
| `is_completed = true` | `completed` |
| `is_completed = false` y `end_datetime` ya pasó | `expired` |
| `is_completed = false` y `end_datetime` todavía no pasó | `pending` |

La condición de vencimiento se determina utilizando la fecha de finalización del evento.

### 4.3 Ejemplo de funcionamiento

Supongamos que un usuario registra el siguiente evento:

| Propiedad | Valor |
|---|---|
| Título | Reunión de equipo |
| Prioridad | `high` |
| Color | `blue` |
| Fecha de inicio | 2026-12-05 10:00 UTC |
| Fecha de finalización | 2026-12-05 11:00 UTC |
| Estado inicial | `pending` |

Mientras la fecha de finalización no haya pasado, el evento se presenta como `pending`.

Cuando su fecha de finalización queda atrás y continúa sin completarse, su estado calculado pasa a ser `expired`.

Si el usuario lo marca como completado, el estado cambia a `completed`, independientemente de que su fecha de finalización ya haya pasado.

Si posteriormente lo desmarca, vuelve a evaluarse como pendiente o vencido, dependiendo de su fecha de finalización.

## 5. Prioridades, colores y organización

### 5.1 Prioridades

Los eventos utilizan cuatro niveles de prioridad:

| Valor | Descripción |
|---|---|
| `low` | Prioridad baja. |
| `medium` | Prioridad media. |
| `high` | Prioridad alta. |
| `urgent` | Prioridad urgente. |

La prioridad predeterminada es `medium`.

### 5.2 Colores

Cada evento puede utilizar un color para facilitar su identificación visual dentro del calendario.

Los valores permitidos son:

| Valor |
|---|
| `yellow` |
| `green` |
| `red` |
| `pink` |
| `blue` |
| `purple` |
| `orange` |

El color predeterminado es `blue`.

### 5.3 Eventos de día completo

El campo `all_day` permite indicar si un evento corresponde a un día completo.

Su valor predeterminado es `false`.

### 5.4 Fechas y horarios

Cada evento debe contar con:

- `start_datetime`: fecha y hora de inicio.
- `end_datetime`: fecha y hora de finalización.

Ambas fechas son obligatorias y deben manejarse con zona horaria.

Las fechas se almacenan en UTC para mantener consistencia temporal.

La fecha de finalización no puede ser anterior a la fecha de inicio.

## 6. Base de datos

CalendarService utiliza PostgreSQL y mantiene su propia base de datos independiente.

**Base de datos:** `nootra_calendar`

**Tabla principal:** `events`

### 6.1 Estructura de la tabla

| Campo | Tipo PostgreSQL | Restricciones | Descripción |
|---|---|---|---|
| `id` | UUID | Primary Key | Identificador único del evento. |
| `user_id` | UUID | NOT NULL | Identificador del propietario. |
| `title` | VARCHAR(150) | NOT NULL | Título del evento. |
| `description` | TEXT | NULL | Descripción del evento. |
| `priority` | VARCHAR(20) | NOT NULL, default `medium` | Prioridad. |
| `color` | VARCHAR(20) | NOT NULL, default `blue` | Color del evento. |
| `start_datetime` | TIMESTAMPTZ | NOT NULL | Fecha y hora de inicio. |
| `end_datetime` | TIMESTAMPTZ | NOT NULL | Fecha y hora de finalización. |
| `all_day` | BOOLEAN | NOT NULL, default `false` | Indicador de día completo. |
| `is_completed` | BOOLEAN | NOT NULL, default `false` | Estado de completado. |
| `completed_at` | TIMESTAMPTZ | NULL | Fecha de finalización del evento. |
| `created_at` | TIMESTAMPTZ | NOT NULL | Fecha de creación. |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Fecha de actualización. |

### 6.2 Restricciones

La tabla incorpora las siguientes reglas:

- El identificador `id` es una llave primaria UUID.
- `user_id` es obligatorio.
- `title` es obligatorio y admite hasta 150 caracteres.
- `description` es opcional.
- La prioridad debe pertenecer a los valores permitidos.
- El color debe pertenecer a los valores permitidos.
- Las fechas de inicio y finalización son obligatorias.
- `end_datetime` no puede ser anterior a `start_datetime`.
- `is_completed` es falso de manera predeterminada.
- `completed_at` permanece nulo mientras el evento no se complete.
- `expired` no se almacena como estado.

### 6.3 Índices

Se utilizan índices para facilitar las consultas por usuario y fecha.

| Índice | Propósito |
|---|---|
| `user_id` | Recuperar los eventos de un usuario. |
| `user_id` + `start_datetime` | Consultar los eventos de un usuario ordenados por fecha de inicio. |
| `user_id` + `is_completed` | Consultar eventos según su estado de completado. |

### 6.4 Independencia de la base de datos

La tabla `events` pertenece exclusivamente a CalendarService.

No comparte tablas con TaskService ni utiliza una llave foránea hacia su base de datos.

Esto permite que ambos microservicios administren sus propios registros sin depender directamente de la estructura interna del otro.

## 7. Arquitectura interna

CalendarService organiza sus responsabilidades para separar la recepción de solicitudes, la lógica de negocio y el acceso a datos.

### 7.1 Routes

Las rutas reciben las solicitudes HTTP y exponen las operaciones disponibles para administrar los eventos.

Son responsables de coordinar la ejecución de las funciones correspondientes y devolver las respuestas de la API.

### 7.2 Schemas

Los esquemas Pydantic permiten validar los datos de entrada y definir la estructura de las respuestas.

Se utilizan para controlar los campos permitidos y validar los datos de los eventos.

### 7.3 Models

Los modelos SQLAlchemy representan las entidades almacenadas en PostgreSQL.

El modelo principal es `Event`, que define los atributos de los eventos y sus restricciones.

### 7.4 Services

La capa de servicios concentra las reglas de negocio.

Entre sus responsabilidades se encuentran:

- Crear eventos.
- Consultar eventos.
- Aplicar filtros.
- Calcular estados.
- Actualizar información.
- Completar y desmarcar eventos.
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

Este valor permite identificar al propietario de los eventos y aplicar las restricciones de acceso correspondientes.

### 8.3 Aislamiento de información

Todas las operaciones que consultan o modifican eventos consideran el identificador del usuario autenticado.

Esto permite garantizar que:

- Un usuario solamente consulte sus propios eventos.
- Un usuario solamente pueda modificar sus propios eventos.
- Un usuario solamente pueda completar sus propios eventos.
- Un usuario solamente pueda eliminar sus propios eventos.

La validación de propiedad se realiza antes de permitir las operaciones sobre un registro.

### 8.4 Independencia de AuthService

CalendarService valida los tokens emitidos por AuthService, pero mantiene su propia base de datos.

No necesita consultar directamente la base de datos de autenticación para identificar al propietario de un evento.

## 9. Integración con otros servicios

CalendarService funciona como un microservicio independiente dentro de Nootra.

### 9.1 AuthService

Utiliza los tokens JWT emitidos por AuthService para autenticar a los usuarios y obtener su identificador.

### 9.2 SubscriptionService

CalendarService no consulta SubscriptionService.

Los eventos son gratuitos e ilimitados, por lo que no requieren comprobar límites de suscripción ni registrar consumo de recursos.

### 9.3 TaskService

CalendarService y TaskService administran información temporal, pero tienen responsabilidades diferentes.

| CalendarService | TaskService |
|---|---|
| Administra eventos y acontecimientos programados. | Administra tareas y pendientes. |
| La fecha de inicio es obligatoria. | La fecha de inicio es opcional. |
| La fecha de finalización es obligatoria. | La fecha límite es opcional. |
| Utiliza colores para identificar eventos. | Utiliza categorías y etiquetas para organizar tareas. |
| Permite registrar eventos de día completo. | Permite registrar tareas de día completo. |
| No implementa eventos recurrentes. | No requiere fechas para todas las tareas. |

Ambos servicios mantienen sus propios modelos y tablas independientes.

## 10. Reglas de negocio

Las principales reglas que rigen el funcionamiento de CalendarService son:

1. No existe un límite de eventos por usuario.
2. No se consulta SubscriptionService.
3. La prioridad predeterminada es `medium`.
4. El color predeterminado es `blue`.
5. El estado inicial de un evento es `pending`.
6. La fecha de inicio es obligatoria.
7. La fecha de finalización es obligatoria.
8. La fecha de finalización no puede ser anterior a la fecha de inicio.
9. No se implementan eventos recurrentes.
10. La caducidad se calcula automáticamente.
11. El estado `expired` no se almacena en PostgreSQL.
12. Completar un evento prevalece sobre su fecha de vencimiento.
13. Los filtros de consulta son opcionales y pueden combinarse.
14. Las fechas deben almacenarse en UTC.
15. Cada evento pertenece exclusivamente al usuario que lo creó.

## 11. Documentación interactiva

CalendarService utiliza FastAPI para generar su documentación OpenAPI.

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
| Servicio | CalendarService |
| Lenguaje | Python |
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Validación | Pydantic |
| Base de datos | PostgreSQL |
| Base de datos específica | `nootra_calendar` |
| Tabla principal | `events` |
| Autenticación | JWT mediante PyJWT |
| Endpoints funcionales | 7 |
| Estados | `pending`, `completed`, `expired` |
| Prioridades | `low`, `medium`, `high`, `urgent` |
| Colores | 7 valores permitidos |
| Fecha de inicio | Obligatoria |
| Fecha de finalización | Obligatoria |
| Eventos recurrentes | No implementados |
| Límite de eventos | Ilimitado |
| Integración con SubscriptionService | No requerida |

CalendarService proporciona las herramientas necesarias para organizar los acontecimientos programados de los estudiantes. Su manejo de fechas, prioridades, colores y estados permite administrar los eventos de manera independiente, manteniendo la información organizada y aislada por usuario.