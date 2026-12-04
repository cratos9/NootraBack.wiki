# Arquitectura del sistema

## 1. Descripción general

Nootra utiliza una arquitectura basada en servicios independientes, organizados de acuerdo con las responsabilidades funcionales del producto.

En lugar de concentrar toda la lógica de negocio, las operaciones y la persistencia en una única aplicación, el backend se divide en ocho servicios. Cada uno administra un área específica de Nootra y mantiene su propia base de datos PostgreSQL.

Esta separación permite delimitar las responsabilidades de cada componente, facilitar su mantenimiento y permitir que las diferentes áreas del producto evolucionen sin concentrar todos los cambios en una sola aplicación.

La infraestructura también contempla Redis como recurso compartido para los servicios que requieren mecanismos de caché o almacenamiento temporal.

## 2. Vista general de la arquitectura

La siguiente representación muestra la organización lógica del backend y sus principales dependencias.

```mermaid
flowchart TB
    U["Usuario"]

    FE["Frontend React<br/>(pendiente de desarrollo)"]

    subgraph BACK["Backend de Nootra"]
        direction TB

        subgraph DOTNET["Servicios .NET 8"]
            AUTH["AuthService"]
            MSG["MensajeService"]
        end

        subgraph PYTHON["Servicios Python / FastAPI"]
            BOOK["BookService"]
            IA["IAService"]
            TASK["TaskService"]
            CAL["CalendarService"]
            NOTES["FastNotesService"]
            SUB["SubscriptionService"]
        end
    end

    subgraph DATA["Persistencia independiente"]
        DB1[("PostgreSQL<br/>Auth")]
        DB2[("PostgreSQL<br/>Books")]
        DB3[("PostgreSQL<br/>IA")]
        DB4[("PostgreSQL<br/>Mensajes")]
        DB5[("PostgreSQL<br/>Tasks")]
        DB6[("PostgreSQL<br/>Calendar")]
        DB7[("PostgreSQL<br/>FastNotes")]
        DB8[("PostgreSQL<br/>Subscriptions")]
    end

    REDIS[("Redis compartido")]
    OPENROUTER["OpenRouter Free"]

    U -.-> FE
    FE -.-> AUTH
    FE -.-> MSG
    FE -.-> BOOK
    FE -.-> IA
    FE -.-> TASK
    FE -.-> CAL
    FE -.-> NOTES
    FE -.-> SUB

    AUTH --- DB1
    BOOK --- DB2
    IA --- DB3
    MSG --- DB4
    TASK --- DB5
    CAL --- DB6
    NOTES --- DB7
    SUB --- DB8

    AUTH -.-> REDIS
    BOOK -.-> REDIS
    IA -.-> REDIS
    MSG -.-> REDIS
    TASK -.-> REDIS
    CAL -.-> REDIS
    NOTES -.-> REDIS
    SUB -.-> REDIS

    IA --> OPENROUTER
```

**Consideraciones sobre el diagrama:**

- El frontend se representa como un componente futuro, ya que todavía no se ha desarrollado.
- Cada servicio cuenta con su propia base de datos PostgreSQL.
- Redis representa infraestructura compartida; no significa que todos los servicios utilicen necesariamente las mismas operaciones de caché.
- IAService mantiene la integración externa con OpenRouter.
- Las conexiones del diagrama representan dependencias y relaciones arquitectónicas, no una especificación de todos los flujos de comunicación.

## 3. Organización de los servicios

Los ocho servicios se distribuyen en dos grupos de acuerdo con las tecnologías utilizadas para su implementación.

### 3.1 Servicios desarrollados con .NET

Estos servicios utilizan C# y ASP.NET Core 8.

| Servicio | Responsabilidad | Tecnologías principales |
|---|---|---|
| AuthService | Identidad, autenticación y administración de cuentas. | C#, ASP.NET Core 8, Entity Framework Core, PostgreSQL, JWT y Redis. |
| MensajeService | Contactos, conversaciones y mensajería en tiempo real. | C#, ASP.NET Core 8, Entity Framework Core, PostgreSQL y SignalR. |

Entity Framework Core funciona como ORM para la persistencia relacional de estos servicios.

### 3.2 Servicios desarrollados con Python

Estos servicios utilizan Python y FastAPI.

| Servicio | Responsabilidad | Tecnologías principales |
|---|---|---|
| BookService | Administración de libros y notas de estudio. | Python, FastAPI, SQLAlchemy, Alembic y PostgreSQL. |
| IAService | Administración de conversaciones e integración con inteligencia artificial. | Python, FastAPI, SQLAlchemy, PostgreSQL y HTTPX. |
| TaskService | Administración y seguimiento de tareas. | Python y FastAPI. |
| CalendarService | Administración de eventos y fechas. | Python, FastAPI, SQLAlchemy y PostgreSQL. |
| FastNotesService | Administración de notas rápidas. | Python, FastAPI, SQLAlchemy y PostgreSQL. |
| SubscriptionService | Administración de planes y suscripciones. | Python, FastAPI, SQLAlchemy y PostgreSQL. |

En los servicios Python, SQLAlchemy se utiliza para el acceso a datos y Alembic para administrar las migraciones de las bases de datos.

La tabla presenta las tecnologías principales conocidas. Para consultar las dependencias completas de cada servicio se debe revisar su documentación técnica y sus archivos de configuración.

## 4. Separación y administración de datos

Una de las decisiones principales de la arquitectura consiste en mantener una base de datos PostgreSQL independiente por servicio.

Esto significa que cada componente administra la información correspondiente a su propia responsabilidad funcional.

### 4.1 Bases de datos independientes

La organización de los datos sigue estos principios:

- Cada servicio dispone de su propia base de datos PostgreSQL.
- Las bases de datos no se comparten entre servicios.
- Cada servicio administra las operaciones de persistencia de su información.
- Los demás componentes no deben asumir que pueden consultar directamente las tablas de otro servicio.
- La integración entre componentes debe respetar los mecanismos definidos para el proyecto.

Esta separación permite delimitar la propiedad de los datos y evita concentrar la persistencia de todo el producto en un único esquema compartido.

### 4.2 Acceso a datos

El acceso a PostgreSQL se realiza mediante herramientas ORM, de acuerdo con el lenguaje de cada servicio.

| Tecnología | Aplicación |
|---|---|
| Entity Framework Core | Persistencia en los servicios desarrollados con .NET. |
| SQLAlchemy | Persistencia en los servicios desarrollados con Python. |
| Alembic | Administración de migraciones en los servicios Python. |
| PostgreSQL | Sistema de gestión de bases de datos relacional. |

Las migraciones permiten mantener controlada la evolución de la estructura de las bases de datos conforme cambian los modelos de cada servicio.

## 5. Redis como infraestructura compartida

Nootra utiliza Redis como infraestructura compartida entre los servicios que requieren almacenamiento temporal.

Su utilización contempla principalmente dos responsabilidades:

1. **Caché:** permite conservar temporalmente información para reducir consultas repetidas a la base de datos.
2. **Mecanismos temporales de seguridad:** participa en procesos como la revocación de tokens del servicio de autenticación.

Redis no sustituye a PostgreSQL como mecanismo de persistencia principal. La información permanente del dominio continúa siendo responsabilidad de la base de datos correspondiente a cada servicio.

Cada servicio mantiene su propia lógica de utilización de Redis, de acuerdo con sus necesidades.

## 6. Autenticación e identidad entre servicios

AuthService es el componente responsable de establecer la identidad de los usuarios dentro de Nootra.

La autenticación utiliza JSON Web Tokens (JWT), que permiten representar la identidad del usuario en las solicitudes dirigidas a los servicios que requieren autorización.

De manera general, el mecanismo contempla:

1. El usuario realiza el proceso de autenticación mediante AuthService.
2. AuthService valida las credenciales y emite los tokens correspondientes.
3. El cliente utiliza el token de acceso al realizar solicitudes protegidas.
4. Los servicios que requieren autenticación validan el token recibido.
5. El identificador del usuario autenticado permite aplicar controles de acceso y propiedad sobre los recursos.

Los servicios que validan JWT deben utilizar la configuración correspondiente de clave, algoritmo, emisor y audiencia.

La responsabilidad de emitir y administrar las credenciales de autenticación corresponde a AuthService. Los demás servicios utilizan la identidad proporcionada por el token para aplicar sus controles de autorización.

## 7. Integraciones externas

La arquitectura contempla integraciones con servicios y tecnologías externas que complementan las capacidades de Nootra.

### 7.1 Integración con OpenRouter

IAService funciona como intermediario entre Nootra y un proveedor de modelos de inteligencia artificial.

La integración utiliza OpenRouter Free y permite:

- Enviar consultas al modelo configurado.
- Mantener conversaciones e historial dentro de Nootra.
- Proporcionar contexto a las consultas.
- Registrar información relacionada con el consumo de tokens.
- Medir los tiempos de respuesta.

La lógica de administración de conversaciones permanece dentro de IAService, mientras que la generación de respuestas depende del proveedor externo.

Esta separación permite mantener aislada la integración con el proveedor y facilita la posibilidad de modificarlo posteriormente.

La disponibilidad de OpenRouter Free y los modelos disponibles dependen del proveedor, por lo que no deben considerarse garantías permanentes de la plataforma.

### 7.2 Comunicación en tiempo real

MensajeService utiliza SignalR para proporcionar capacidades de comunicación en tiempo real.

El servicio administra la lógica relacionada con contactos, conversaciones, mensajes y estados de entrega y lectura.

SignalR permite establecer conexiones persistentes y transmitir eventos entre el servidor y los clientes conectados.

La administración de mensajes y conversaciones permanece bajo la responsabilidad de MensajeService.

## 8. Tecnologías principales

La selección tecnológica de Nootra responde a las necesidades de los diferentes componentes del backend.

| Tecnología | Función dentro del proyecto |
|---|---|
| C# | Desarrollo de servicios backend con .NET. |
| ASP.NET Core 8 | Framework para los servicios desarrollados con C#. |
| Python | Desarrollo de servicios backend. |
| FastAPI | Framework para la construcción de APIs en Python. |
| PostgreSQL | Persistencia relacional independiente por servicio. |
| Redis | Caché y mecanismos de almacenamiento temporal compartidos. |
| Entity Framework Core | ORM para servicios .NET. |
| SQLAlchemy | ORM para servicios Python. |
| Alembic | Migraciones de bases de datos en servicios Python. |
| JWT | Representación y validación de identidad. |
| BCrypt | Hash de contraseñas en AuthService. |
| AES-GCM y Fernet | Cifrado de determinados campos de información. |
| SignalR | Comunicación en tiempo real. |
| HTTPX | Comunicación HTTP asíncrona utilizada por IAService. |
| OpenRouter Free | Proveedor externo de modelos de inteligencia artificial. |
| Swagger / OpenAPI | Exploración y documentación de APIs. |
| Postman | Verificación manual de APIs y comunicación en tiempo real. |

Las tecnologías indicadas no necesariamente están presentes en todos los servicios. Cada componente mantiene sus propias dependencias y configuración.

## 9. Principios arquitectónicos

La organización del backend responde a los siguientes principios:

### 9.1 Separación de responsabilidades

Cada servicio tiene un área funcional definida. Esto permite mantener la lógica de negocio organizada y evita concentrar todas las operaciones en un único componente.

### 9.2 Propiedad de los datos

Cada servicio administra su propia base de datos. Los demás componentes deben respetar esa separación y utilizar los mecanismos de integración establecidos.

### 9.3 Modularidad

La división del producto en servicios permite trabajar sobre áreas específicas sin modificar necesariamente todos los componentes del sistema.

### 9.4 Seguridad

La identidad del usuario se representa mediante JWT y los servicios protegidos validan las credenciales recibidas. Además, determinados datos se protegen mediante mecanismos de hash y cifrado.

### 9.5 Extensibilidad

La separación funcional permite incorporar nuevas capacidades y ampliar las existentes sin concentrar toda la evolución del producto en una única aplicación.

### 9.6 Independencia tecnológica

La arquitectura permite utilizar diferentes tecnologías de implementación según las necesidades de cada servicio, manteniendo responsabilidades funcionales delimitadas.

## 10. Estado arquitectónico actual

El backend de Nootra se considera finalizado al 100% dentro del alcance declarado del proyecto.

Actualmente, la arquitectura comprende:

- Ocho servicios backend implementados.
- Dos servicios desarrollados con .NET 8.
- Seis servicios desarrollados con Python y FastAPI.
- Bases de datos PostgreSQL independientes por servicio.
- Redis como infraestructura compartida.
- Autenticación e identidad mediante JWT.
- Integración de inteligencia artificial mediante OpenRouter Free.
- Comunicación en tiempo real mediante SignalR en MensajeService.

El frontend React permanece pendiente de desarrollo. Por lo tanto, la integración de la interfaz de usuario con los servicios constituye una etapa posterior.

La arquitectura descrita representa la organización lógica del backend y no implica que el sistema ya se encuentre desplegado en un entorno de producción.

---

**Nootra**  
*Arquitectura modular basada en servicios independientes.*