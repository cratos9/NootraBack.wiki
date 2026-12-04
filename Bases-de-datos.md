# Bases de datos de NootraBack

## 1. Introducción

NootraBack utiliza PostgreSQL como sistema de gestión de bases de datos relacional.

La persistencia está organizada siguiendo la arquitectura de microservicios del proyecto. Cada servicio dispone de su propia base de datos y es responsable de administrar la información correspondiente a su dominio funcional.

Esta organización permite mantener separados los datos de usuarios, libros, conversaciones, mensajes, tareas, eventos, notas rápidas y suscripciones.

La separación también establece un límite de responsabilidad: un microservicio no debe asumir que puede consultar directamente las tablas administradas por otro.

## 2. Organización de las bases de datos

Nootra cuenta con ocho microservicios:

| Microservicio | Responsabilidad | Base de datos |
|---|---|---|
| AuthService | Usuarios y autenticación | Configurada independientemente |
| BookService | Libros, notas y archivos adjuntos | `nootra_books` |
| IAService | Conversaciones y mensajes de IA | Configurada independientemente |
| MensajeService | Contactos, conversaciones y mensajes | `nootra_messages` |
| FastNotesService | Notas rápidas personales | `nootra_fastnotes` |
| TaskService | Tareas y pendientes | `nootra_tasks` |
| CalendarService | Eventos y calendario | `nootra_calendar` |
| SubscriptionService | Planes, suscripciones y pagos | `nootra_subscriptions` |

Cada servicio utiliza su propia cadena de conexión y administra sus operaciones de persistencia de manera independiente.

Los nombres de las bases de datos de AuthService e IAService deben consultarse en sus respectivas configuraciones de conexión.

## 3. Responsabilidad de los microservicios

La separación de bases de datos implica que cada servicio es responsable de sus propios registros.

Por ejemplo:

- AuthService administra la información relacionada con las cuentas de usuario.
- BookService administra libros, notas y archivos adjuntos.
- IAService administra conversaciones y mensajes relacionados con la asistencia mediante inteligencia artificial.
- MensajeService administra la información relacionada con la comunicación entre usuarios.
- FastNotesService administra las notas rápidas.
- TaskService administra las tareas.
- CalendarService administra los eventos.
- SubscriptionService administra los planes, suscripciones, métodos de pago y transacciones.

Los demás servicios no deben modificar directamente las tablas de un microservicio diferente.

Cuando se necesita información administrada por otro componente, la interacción debe realizarse mediante los mecanismos de integración correspondientes.

## 4. Modelado y persistencia

Nootra utiliza diferentes herramientas para trabajar con PostgreSQL, dependiendo de la tecnología de cada microservicio.

| Tecnología | Aplicación |
|---|---|
| PostgreSQL | Sistema de gestión de bases de datos. |
| SQLAlchemy | ORM utilizado por los servicios Python. |
| Alembic | Administración de migraciones en los servicios Python que lo utilizan. |
| Entity Framework Core | ORM utilizado por los servicios .NET. |
| Npgsql | Proveedor de PostgreSQL para .NET. |

El uso de un ORM permite trabajar con entidades y modelos de aplicación sin tener que construir manualmente todas las operaciones SQL.

Las migraciones permiten controlar los cambios realizados sobre la estructura de las bases de datos.

## 5. Base de datos de BookService

**Nombre:** `nootra_books`

BookService administra la información académica relacionada con libros, notas y archivos adjuntos.

Su persistencia utiliza PostgreSQL mediante SQLAlchemy.

Las principales entidades administradas por el servicio son:

| Entidad | Responsabilidad |
|---|---|
| Books | Información de los libros del usuario. |
| Notes | Notas asociadas a los libros. |
| Attachments | Archivos adjuntos relacionados con los recursos académicos. |

El servicio aplica cifrado Fernet a determinados campos de libros y notas.

Entre los campos protegidos se encuentran títulos, descripciones, contenido y otros datos de información académica.

### 5.1 Migraciones

BookService utiliza Alembic para administrar los cambios de estructura de la base de datos.

Las migraciones permiten crear y actualizar las tablas conforme evoluciona el modelo de datos.

Los cambios estructurales deben mantenerse mediante revisiones de Alembic, evitando modificar manualmente la base de datos sin actualizar el historial de migraciones.

## 6. Base de datos de IAService

IAService administra la información necesaria para conservar las conversaciones de los usuarios con el proveedor de inteligencia artificial.

Su persistencia utiliza PostgreSQL y SQLAlchemy.

Las principales entidades funcionales son:

| Entidad | Responsabilidad |
|---|---|
| Conversations | Información y configuración de las conversaciones. |
| Messages | Mensajes asociados a las conversaciones. |

El servicio también conserva información relacionada con el consumo de tokens y los tiempos de respuesta.

Entre las métricas contempladas se encuentran:

- Tokens de consulta.
- Tokens de respuesta.
- Tokens totales.
- Tiempo de respuesta.
- Tiempo total de respuesta.
- Tiempo promedio de respuesta.

La información persistida permite mantener el historial y recuperar el contexto de las conversaciones.

## 7. Base de datos de MensajeService

**Nombre:** `nootra_messages`

MensajeService administra la persistencia de las funciones de comunicación entre usuarios.

Está desarrollado con ASP.NET Core 8 y utiliza Entity Framework Core junto con PostgreSQL mediante Npgsql.

El modelo contempla información relacionada con:

- Contactos y solicitudes de contacto.
- Conversaciones.
- Mensajes.
- Estados de entrega y lectura.
- Archivos adjuntos.
- Bloqueos entre usuarios.

La persistencia permite conservar los mensajes y sus estados, mientras que SignalR proporciona la comunicación en tiempo real.

Los archivos adjuntos utilizan almacenamiento de archivos y su información correspondiente es administrada por el servicio.

## 8. Base de datos de FastNotesService

**Nombre:** `nootra_fastnotes`

FastNotesService administra las notas rápidas personales de los usuarios.

Su tabla principal es:

**Tabla: `fast_notes`**

| Campo | Tipo PostgreSQL | Restricciones |
|---|---|---|
| `id` | UUID | Clave primaria, generado automáticamente. |
| `user_id` | UUID | Obligatorio. |
| `note` | VARCHAR(150) | Obligatorio, máximo 150 caracteres. |
| `color` | VARCHAR(20) | Obligatorio, valor permitido. |
| `created_at` | TIMESTAMPTZ | Obligatorio, fecha actual. |

Los colores permitidos son:

- yellow
- green
- red
- pink
- blue
- purple
- orange

La tabla utiliza un índice por `user_id` para facilitar la consulta de las notas pertenecientes a un usuario.

No requiere una tabla adicional para almacenar los colores ni una llave foránea hacia AuthService, debido a que las bases de datos son independientes.

Las notas rápidas no tienen fecha de vencimiento y no se editan ni se marcan como completadas.

## 9. Base de datos de TaskService

**Nombre:** `nootra_tasks`

TaskService administra las tareas y pendientes de los usuarios.

Su tabla principal es:

**Tabla: `tasks`**

La información de las tareas pertenece al dominio del servicio y se consulta utilizando la identidad del usuario autenticado.

El diseño contempla la administración de pendientes, prioridades, categorías, etiquetas y fechas de vencimiento.

Cada registro debe asociarse con su propietario mediante el identificador de usuario obtenido del JWT.

Los detalles de los campos, tipos y restricciones deben mantenerse de acuerdo con el modelo implementado por TaskService.

Los estados de vencimiento se calculan al consultar las tareas; no se almacenan como un estado persistente.

## 10. Base de datos de CalendarService

**Nombre:** `nootra_calendar`

CalendarService administra los eventos y fechas relevantes para los usuarios.

Su tabla principal es:

**Tabla: `events`**

La información del evento contempla aspectos como:

- Identificador del evento.
- Usuario propietario.
- Título.
- Descripción.
- Prioridad.
- Color.
- Fecha y hora de inicio.
- Fecha y hora de finalización.
- Indicador de evento de día completo.
- Estado de completado.
- Fecha de completado.
- Fechas de creación y actualización.

Las fechas se manejan en UTC.

El servicio no implementa eventos recurrentes y no consulta SubscriptionService para administrar los eventos.

El estado de vencimiento se calcula al consultar los registros, considerando su fecha de finalización y si el evento fue completado.

## 11. Base de datos de SubscriptionService

**Nombre:** `nootra_subscriptions`

SubscriptionService administra los planes, suscripciones, límites de uso, métodos de pago y pagos simulados.

Su modelo de datos contempla las siguientes tablas:

| Tabla | Responsabilidad |
|---|---|
| `plans` | Información de los planes disponibles y sus límites. |
| `subscriptions` | Suscripciones asociadas a los usuarios. |
| `usage_counters` | Consumo de recursos y contadores de uso. |
| `payment_methods` | Información identificativa de los métodos de pago ficticios. |
| `payments` | Historial de pagos simulados. |

### 11.1 Planes

La tabla `plans` almacena los planes disponibles y sus límites de uso.

Contempla información como:

- Categoría.
- Tipo de plan.
- Límite mensual de consultas de IA.
- Cantidad máxima de libros.
- Cantidad máxima de notas por libro.
- Cantidad máxima de archivos adjuntos por nota.
- Precio mensual.
- Estado de activación.
- Fecha de creación.

### 11.2 Suscripciones

La tabla `subscriptions` mantiene la relación entre el usuario y el plan contratado.

Permite administrar la suscripción vigente y su información relacionada con los periodos y estados.

La suscripción inicial de los usuarios corresponde al plan Individual Free.

### 11.3 Contadores de consumo

La tabla `usage_counters` registra el consumo de los recursos sujetos a límites.

Los recursos contemplados son:

- Consultas de inteligencia artificial.
- Libros.
- Notas.
- Archivos adjuntos.

Los contadores de consultas de IA se organizan por periodo mensual.

Los contadores de libros, notas y archivos no se reinician mensualmente.

El campo `scope_id` permite diferenciar el alcance del recurso:

| Recurso | Alcance |
|---|---|
| Consultas de IA | Global. |
| Libros | Global. |
| Notas | UUID del libro. |
| Archivos adjuntos | UUID de la nota. |

Los contadores no deben quedar con valores negativos.

### 11.4 Métodos de pago

La tabla `payment_methods` almacena información identificativa de las tarjetas ficticias registradas por los usuarios.

No se almacena el número completo de la tarjeta ni el CVV.

Se conservan únicamente los datos necesarios para identificar el método de pago simulado, incluyendo los últimos cuatro dígitos.

### 11.5 Pagos

La tabla `payments` conserva el historial de las operaciones de pago simuladas.

Registra información como:

- Usuario.
- Suscripción relacionada.
- Método de pago.
- Importe.
- Moneda.
- Estado.
- Descripción.
- Fecha de creación.

Los pagos no representan transacciones bancarias reales ni utilizan una pasarela de pago externa.

## 12. Reglas de integridad y propiedad de datos

La independencia de las bases de datos requiere mantener reglas claras para evitar inconsistencias.

Las principales consideraciones son:

1. Cada servicio administra exclusivamente sus propios registros.
2. Los registros pertenecientes a usuarios deben asociarse con el `user_id` obtenido del JWT.
3. No se deben recibir identificadores de usuario desde el cuerpo de una petición cuando estos deben obtenerse de la identidad autenticada.
4. Las fechas deben manejarse de acuerdo con las reglas de cada servicio; los servicios de tareas y calendario utilizan UTC.
5. Las restricciones e índices deben proteger la integridad de los datos.
6. Los contadores de consumo no deben adquirir valores negativos.
7. Los cambios relacionados con pagos y suscripciones deben conservar la consistencia de sus registros.

### 12.1 Relaciones entre microservicios

Las bases de datos son independientes, por lo que no se deben crear relaciones de llave foránea entre tablas pertenecientes a servicios diferentes.

Por ejemplo, BookService puede almacenar el identificador del usuario propietario de un libro, pero no necesita establecer una llave foránea directa hacia la tabla de usuarios de AuthService.

La identidad se valida mediante JWT y las operaciones se restringen utilizando el identificador del usuario autenticado.

Esta separación evita que un servicio dependa directamente de la estructura interna de la base de datos de otro.

## 13. Migraciones de base de datos

Las migraciones permiten mantener controlados los cambios realizados sobre las estructuras de persistencia.

En Nootra se utilizan dos mecanismos principales:

### 13.1 Alembic

Alembic administra las migraciones de los servicios Python que utilizan este mecanismo.

Permite:

- Crear revisiones.
- Aplicar cambios a la estructura de las tablas.
- Actualizar el esquema de la base de datos.
- Mantener un historial de modificaciones.

BookService utiliza Alembic para administrar sus migraciones.

Los servicios complementarios desarrollados con SQLAlchemy también contemplan este mecanismo en su organización de persistencia.

### 13.2 Entity Framework Core

Los servicios .NET utilizan Entity Framework Core para administrar la persistencia.

Las modificaciones estructurales deben mantenerse sincronizadas con los modelos y las migraciones correspondientes.

AuthService y MensajeService utilizan este ORM para trabajar con PostgreSQL.

## 14. Redis y PostgreSQL

Redis complementa la persistencia relacional, pero no sustituye a PostgreSQL.

PostgreSQL conserva la información persistente de los microservicios, mientras que Redis se utiliza como infraestructura compartida por los servicios que implementan mecanismos de caché u operaciones temporales.

Por lo tanto:

- PostgreSQL mantiene los datos permanentes.
- Redis proporciona almacenamiento en memoria para los mecanismos que lo requieren.
- Cada servicio conserva su propia base de datos PostgreSQL.
- Redis no implica que los microservicios compartan sus tablas.

Para conocer los mecanismos de caché y sus consideraciones, consulta [Cache con Redis](Cache-con-Redis).

## 15. Consideraciones finales

La persistencia de NootraBack se basa en la independencia de datos por microservicio.

Cada servicio administra sus propias entidades, conexiones y operaciones de almacenamiento. Esta organización permite delimitar responsabilidades y reducir el acoplamiento entre componentes.

PostgreSQL constituye la base de persistencia del sistema, mientras que SQLAlchemy, Alembic y Entity Framework Core proporcionan los mecanismos de acceso y administración de cambios según la tecnología de cada servicio.