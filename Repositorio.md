# Estructura del repositorio

## 1. Organización general

NootraBack utiliza una estructura de monorepositorio (*monorepo*), en la que los ocho microservicios del backend se mantienen dentro de un mismo repositorio de Git.

Cada servicio cuenta con su propio proyecto, configuración, lógica de negocio y mecanismos de persistencia. Esta organización permite mantener separadas las responsabilidades de cada módulo sin necesidad de administrar repositorios independientes.

El repositorio se encuentra organizado de la siguiente manera:

```text
NootraBack/
└── app/
    ├── AuthService/
    ├── BookService/
    ├── IAService/
    ├── MensajeService/
    ├── FastNotesService/
    ├── TaskService/
    ├── CalendarService/
    └── SubscriptionService/
```

## 2. Descripción de los directorios

### `app/`

Directorio principal que contiene los ocho servicios que conforman el backend de Nootra.

Cada subdirectorio representa un microservicio independiente.

### `app/AuthService/`

Contiene el servicio responsable de la autenticación y administración de cuentas de usuario.

Sus responsabilidades incluyen:

- Registro e inicio de sesión.
- Generación y renovación de tokens JWT.
- Gestión de sesiones y cierre de sesión.
- Administración de información de cuenta.
- Cambio y recuperación de contraseñas.
- Protección de información sensible.
- Administración de imágenes de perfil.

Tecnologías principales: C#, ASP.NET Core 8, Entity Framework Core, PostgreSQL y Redis.

### `app/BookService/`

Contiene el servicio encargado de administrar los libros, notas y archivos relacionados con el estudio.

Sus responsabilidades incluyen:

- Creación y administración de libros.
- Gestión de notas asociadas a los libros.
- Administración de archivos adjuntos.
- Organización de recursos de estudio.
- Control de acceso a los recursos mediante autenticación JWT.

Tecnologías principales: Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL y Redis.

### `app/IAService/`

Contiene el servicio encargado de administrar las conversaciones entre los usuarios y el asistente de inteligencia artificial.

Sus responsabilidades incluyen:

- Creación y administración de conversaciones.
- Consulta del historial de mensajes.
- Envío de consultas al proveedor de inteligencia artificial.
- Almacenamiento de respuestas.
- Registro de métricas de uso y rendimiento.
- Administración de conversaciones favoritas y archivadas.

Tecnologías principales: Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL y HTTPX.

### `app/MensajeService/`

Contiene el servicio responsable de las funcionalidades de comunicación entre usuarios.

Sus responsabilidades incluyen:

- Administración de contactos.
- Gestión de conversaciones.
- Envío y recepción de mensajes.
- Administración de estados de entrega y lectura.
- Gestión de archivos adjuntos.
- Comunicación en tiempo real mediante SignalR.

Tecnologías principales: C#, ASP.NET Core 8, Entity Framework Core, PostgreSQL y SignalR.

### `app/FastNotesService/`

Contiene el servicio encargado de administrar las notas rápidas personales.

Sus responsabilidades incluyen:

- Creación de notas rápidas.
- Consulta de las notas del usuario.
- Eliminación de notas.
- Administración de colores predefinidos.

Tecnologías principales: Python, FastAPI, SQLAlchemy, Alembic y PostgreSQL.

### `app/TaskService/`

Contiene el servicio responsable de la administración de tareas y actividades pendientes.

Sus responsabilidades incluyen la gestión de tareas, sus prioridades, categorías, etiquetas, fechas límite y estados de cumplimiento.

Tecnologías principales: Python, FastAPI, SQLAlchemy, Alembic y PostgreSQL.

### `app/CalendarService/`

Contiene el servicio encargado de administrar los eventos del calendario personal.

Sus responsabilidades incluyen:

- Creación de eventos.
- Consulta y filtrado de eventos.
- Actualización y eliminación de eventos.
- Administración de prioridades y colores.
- Gestión de eventos de día completo.
- Control del estado de cumplimiento.

Tecnologías principales: Python, FastAPI, SQLAlchemy, Alembic y PostgreSQL.

### `app/SubscriptionService/`

Contiene el servicio responsable de administrar las suscripciones y los mecanismos de pago simulados de Nootra.

Sus responsabilidades incluyen:

- Consulta y administración de planes.
- Gestión de suscripciones.
- Administración de métodos de pago.
- Registro y consulta de transacciones.
- Simulación de operaciones de pago.
- Administración de límites y recursos asociados a los planes.

Tecnologías principales: Python, FastAPI, SQLAlchemy, Alembic y PostgreSQL.

## 3. Separación de responsabilidades

Los servicios se organizan de acuerdo con sus responsabilidades funcionales. Esta separación permite que cada uno mantenga su propia lógica de negocio y gestione sus recursos sin depender de una implementación monolítica.

La distribución de responsabilidades entre los servicios es la siguiente:

| Servicio | Responsabilidad principal |
|---|---|
| AuthService | Usuarios y autenticación |
| BookService | Libros, notas y archivos adjuntos |
| IAService | Conversaciones con inteligencia artificial |
| MensajeService | Contactos y mensajería |
| FastNotesService | Notas rápidas |
| TaskService | Tareas y actividades pendientes |
| CalendarService | Eventos y calendario |
| SubscriptionService | Planes y suscripciones |

## 4. Tecnologías y persistencia

Los servicios utilizan tecnologías distintas de acuerdo con sus necesidades de implementación.

| Tecnología | Uso dentro del proyecto |
|---|---|
| C# y ASP.NET Core 8 | Desarrollo de AuthService y MensajeService |
| Python y FastAPI | Desarrollo de los seis servicios restantes |
| PostgreSQL | Persistencia de información |
| Entity Framework Core | Acceso a datos en los servicios .NET |
| SQLAlchemy | Acceso a datos en los servicios Python |
| Alembic | Administración de migraciones en los servicios Python |
| Redis | Infraestructura compartida de caché y mecanismos temporales de seguridad |
| JWT | Autenticación entre los servicios |
| SignalR | Comunicación en tiempo real en MensajeService |
| HTTPX | Comunicación HTTP con el proveedor de inteligencia artificial |

Cada microservicio mantiene su propia base de datos PostgreSQL. Redis funciona como infraestructura compartida para los servicios que lo utilizan.

## 5. Consideraciones para el desarrollo

Al trabajar con el repositorio deben considerarse los siguientes aspectos:

1. Cada servicio debe ejecutarse y configurarse de manera independiente.
2. Los cambios en un servicio deben respetar las responsabilidades de los demás.
3. Las credenciales y claves privadas deben configurarse mediante los mecanismos de configuración correspondientes, sin incorporarlas al código fuente.
4. Las migraciones de cada servicio deben administrarse desde su propio proyecto.
5. Los servicios que requieren autenticación utilizan los tokens emitidos por AuthService.
6. La configuración de PostgreSQL debe apuntar a la base de datos correspondiente a cada servicio.
7. Redis debe estar disponible para los servicios que dependen de esta infraestructura.

## 6. Documentación específica

La documentación general del repositorio se complementa con la documentación técnica individual de cada microservicio.

Cada servicio cuenta con su propia documentación de API, donde se describen sus endpoints, parámetros, validaciones, respuestas, mecanismos de autenticación y comportamiento.

Para conocer el funcionamiento detallado de una funcionalidad, se recomienda consultar la documentación correspondiente al servicio que la implementa.