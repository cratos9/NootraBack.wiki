# Unidad 3. Ingeniería de Software Basada en Componentes

## 1. Introducción

La Ingeniería de Software Basada en Componentes (ISBC) es un enfoque de desarrollo que organiza un sistema mediante componentes independientes, cada uno con responsabilidades específicas e interfaces definidas. Su propósito es facilitar la construcción, integración, mantenimiento y evolución del software mediante la separación de funcionalidades y la reutilización de elementos existentes.

En Nootra se aplicó este enfoque mediante una arquitectura backend modular compuesta por ocho servicios independientes. Cada servicio atiende un área funcional de la plataforma y mantiene responsabilidades específicas dentro del sistema.

Para el análisis de esta unidad se seleccionó **AuthService como módulo de referencia**, debido a que administra las cuentas de usuario, la autenticación, la autorización y los mecanismos de protección de credenciales. También se identificaron los componentes que conforman los demás servicios, sus interfaces, dependencias y oportunidades de reutilización.

El análisis se divide en dos actividades principales:

- **Ingeniería del dominio:** identifica los conceptos, entidades, responsabilidades y operaciones del sistema.
- **Desarrollo basado en componentes:** define, selecciona, construye, integra y verifica los componentes necesarios para satisfacer los requisitos.

## 2. Objetivo

Analizar y documentar la organización modular de Nootra mediante la identificación de los componentes que conforman sus ocho servicios, sus responsabilidades, interfaces e interacciones, considerando los principios de la ingeniería de software basada en componentes y las oportunidades de reutilización.

## 3. Descripción general de la arquitectura

Nootra utiliza una arquitectura backend modular compuesta por ocho servicios independientes. La separación permite organizar las funcionalidades de acuerdo con su propósito y mantener una estructura en la que cada servicio administra una parte específica del dominio académico.

Los servicios se desarrollaron utilizando dos tecnologías principales:

| Tecnología | Servicios |
|---|---|
| ASP.NET Core con .NET 8 | AuthService, MensajeService |
| FastAPI con Python | BookService, IAService, FastNotesService, TaskService, CalendarService, SubscriptionService |

La persistencia se organiza mediante bases de datos PostgreSQL independientes por servicio. Redis se utiliza como infraestructura compartida para las necesidades de almacenamiento temporal y caché de los servicios que lo requieren.

La autenticación se centraliza en AuthService, que genera los tokens JWT utilizados para identificar a los usuarios en las solicitudes protegidas de los demás servicios.

### 3.1. Organización de componentes

Los componentes principales del sistema son:

| Componente | Responsabilidad |
|---|---|
| AuthService | Administración de cuentas, autenticación, sesiones y protección de credenciales. |
| BookService | Administración de libros, notas asociadas y archivos adjuntos. |
| IAService | Administración de conversaciones y mensajes relacionados con inteligencia artificial. |
| MensajeService | Administración de contactos, conversaciones y mensajes en tiempo real. |
| FastNotesService | Administración de notas rápidas. |
| TaskService | Administración de tareas, prioridades y fechas de vencimiento. |
| CalendarService | Administración de eventos del calendario. |
| SubscriptionService | Administración de planes, suscripciones y transacciones de pago simuladas. |

Cada servicio expone sus operaciones mediante interfaces HTTP. MensajeService también incorpora SignalR para la comunicación en tiempo real.

### 3.2. Diagrama general de componentes

```mermaid
flowchart TB
    CLIENTE[Cliente de Nootra]

    AUTH[AuthService]
    BOOK[BookService]
    IA[IAService]
    MSG[MensajeService]
    NOTES[FastNotesService]
    TASK[TaskService]
    CAL[CalendarService]
    SUB[SubscriptionService]

    REDIS[(Redis compartido)]
    DB1[(PostgreSQL Auth)]
    DB2[(PostgreSQL Books)]
    DB3[(PostgreSQL IA)]
    DB4[(PostgreSQL Mensajes)]
    DB5[(PostgreSQL FastNotes)]
    DB6[(PostgreSQL Tasks)]
    DB7[(PostgreSQL Calendar)]
    DB8[(PostgreSQL Subscription)]

    PROVIDER[Proveedor externo de IA]

    CLIENTE --> AUTH
    CLIENTE --> BOOK
    CLIENTE --> IA
    CLIENTE --> MSG
    CLIENTE --> NOTES
    CLIENTE --> TASK
    CLIENTE --> CAL
    CLIENTE --> SUB

    AUTH --> DB1
    BOOK --> DB2
    IA --> DB3
    MSG --> DB4
    NOTES --> DB5
    TASK --> DB6
    CAL --> DB7
    SUB --> DB8

    AUTH -.-> REDIS
    BOOK -.-> REDIS
    IA -.-> REDIS
    MSG -.-> REDIS

    IA --> PROVIDER

    AUTH -. JWT .-> BOOK
    AUTH -. JWT .-> IA
    AUTH -. JWT .-> MSG
    AUTH -. JWT .-> NOTES
    AUTH -. JWT .-> TASK
    AUTH -. JWT .-> CAL
    AUTH -. JWT .-> SUB
```

El diagrama representa las relaciones arquitectónicas principales. Las flechas punteadas indican el uso de mecanismos compartidos o la validación de identidad mediante JWT, no necesariamente una comunicación HTTP directa entre los servicios.

La utilización de bases de datos independientes permite que cada componente administre su propia información sin depender de un esquema de persistencia centralizado.

## 4. Ingeniería del dominio

La ingeniería del dominio consiste en identificar, analizar y modelar los conceptos que forman parte de un área de aplicación. Su finalidad es establecer un vocabulario común y reconocer los elementos que pueden reutilizarse durante el desarrollo.

En Nootra, el dominio corresponde a una plataforma de productividad académica que permite a los estudiantes administrar sus cuentas, organizar actividades, almacenar información, comunicarse y utilizar herramientas de asistencia mediante inteligencia artificial.

Para realizar el análisis se consideraron las funcionalidades del sistema, la documentación técnica y las responsabilidades de los ocho servicios.

### 4.1. Análisis del dominio

El análisis permitió identificar las siguientes necesidades principales:

- Administrar cuentas de usuario y sus datos personales.
- Registrar usuarios y permitir el inicio de sesión.
- Validar la identidad de los usuarios mediante tokens.
- Mantener y revocar sesiones de autenticación.
- Administrar libros, notas y archivos adjuntos.
- Gestionar conversaciones y mensajes.
- Permitir la comunicación en tiempo real.
- Registrar notas rápidas.
- Organizar tareas y prioridades.
- Administrar eventos del calendario.
- Gestionar planes y suscripciones.
- Integrar funcionalidades de inteligencia artificial.

Estas necesidades se distribuyeron entre los componentes del sistema para evitar concentrar todas las responsabilidades en un único módulo.

### 4.2. Glosario del dominio

El glosario establece los términos principales utilizados para describir el funcionamiento de Nootra.

| Concepto | Descripción | Componente relacionado |
|---|---|---|
| Usuario | Persona que posee una cuenta registrada y utiliza las funcionalidades de Nootra. | AuthService |
| Cuenta | Conjunto de datos que identifica al usuario y almacena su información de acceso y perfil. | AuthService |
| Credenciales | Datos utilizados para comprobar la identidad del usuario, principalmente correo electrónico y contraseña. | AuthService |
| Sesión | Periodo durante el cual un usuario autenticado puede acceder a los recursos protegidos. | AuthService |
| Token JWT | Credencial digital utilizada para identificar y autorizar solicitudes. | AuthService y demás servicios |
| Libro | Recurso que permite organizar y almacenar información académica. | BookService |
| Nota | Registro de texto asociado a un libro o creado como nota rápida. | BookService y FastNotesService |
| Archivo adjunto | Archivo asociado a los recursos administrados por el sistema. | BookService |
| Conversación | Espacio que agrupa mensajes intercambiados entre usuarios o con el servicio de inteligencia artificial. | MensajeService e IAService |
| Mensaje | Unidad de información enviada dentro de una conversación. | MensajeService e IAService |
| Tarea | Actividad que el usuario registra para organizar sus pendientes. | TaskService |
| Evento | Registro de una actividad programada para una fecha y hora determinadas. | CalendarService |
| Suscripción | Relación entre un usuario y un plan de funcionalidades. | SubscriptionService |
| Transacción | Registro de una operación de pago simulada relacionada con una suscripción. | SubscriptionService |

### 4.3. Conceptos comunes y específicos

Durante el análisis del dominio se identificaron conceptos que aparecen en diferentes componentes y otros que pertenecen exclusivamente a una funcionalidad.

**Conceptos comunes:**

- Identificador único: permite reconocer los registros de manera individual.
- Identificador de usuario: relaciona los recursos con el propietario correspondiente.
- Autenticación: permite comprobar la identidad del usuario.
- Autorización: determina si una solicitud puede acceder a un recurso.
- Persistencia: permite conservar la información.
- Validación: comprueba que los datos recibidos cumplan las reglas establecidas.

**Conceptos específicos:**

- Refresh token: utilizado para renovar las sesiones de autenticación.
- Archivo adjunto: utilizado para almacenar documentos y otros archivos.
- Prioridad: permite clasificar la importancia de una tarea.
- Evento: representa una actividad programada.
- Plan: representa una modalidad de suscripción.
- Respuesta de IA: representa el contenido generado por el proveedor de inteligencia artificial.

Esta clasificación permite reconocer qué responsabilidades pueden resolverse mediante mecanismos comunes y cuáles requieren implementaciones particulares.

## 5. Desarrollo basado en componentes

El desarrollo basado en componentes utiliza los requisitos del sistema para identificar las piezas necesarias, determinar si existen alternativas reutilizables o si deben desarrollarse y establecer la forma en que se integrarán.

En Nootra se consideraron cinco pasos principales:

1. Definir los requisitos funcionales y no funcionales.
2. Diseñar la arquitectura e identificar las dependencias.
3. Identificar los componentes candidatos.
4. Seleccionar componentes reutilizables o desarrollar los necesarios.
5. Integrar y probar los componentes mediante sus contratos.

### 5.1. Definición de requisitos

Los requisitos se organizaron de acuerdo con las responsabilidades de cada servicio.

| Componente | Requisitos funcionales principales | Requisitos no funcionales relevantes |
|---|---|---|
| AuthService | Registrar, autenticar, actualizar y eliminar cuentas; administrar sesiones y recuperación de contraseñas. | Protección de credenciales, validación de identidad y confidencialidad de datos personales. |
| BookService | Crear, consultar, modificar y eliminar libros, notas y archivos adjuntos. | Control de propiedad, validación de archivos y protección de información. |
| IAService | Crear conversaciones, administrar mensajes y enviar consultas al proveedor de IA. | Control de acceso, manejo de errores y administración de tiempos de espera. |
| MensajeService | Administrar contactos, conversaciones, mensajes y comunicación en tiempo real. | Autenticación, autorización y protección de las comunicaciones. |
| FastNotesService | Crear, consultar y eliminar notas rápidas. | Validación de datos y control de acceso. |
| TaskService | Registrar y administrar tareas, prioridades y fechas de vencimiento. | Consistencia de información y control de acceso. |
| CalendarService | Registrar, consultar, modificar y eliminar eventos. | Validación de fechas y control de acceso. |
| SubscriptionService | Consultar planes, administrar suscripciones y registrar transacciones simuladas. | Protección de información de pago y consistencia de operaciones. |

### 5.2. Diseño de la arquitectura e identificación de dependencias

La arquitectura se diseñó separando las funcionalidades por áreas de responsabilidad. Cada servicio mantiene sus propias operaciones y mecanismos de persistencia.

Las dependencias principales identificadas son:

| Dependencia | Descripción |
|---|---|
| Autenticación JWT | Los servicios protegidos utilizan tokens emitidos por AuthService para validar la identidad de los usuarios. |
| PostgreSQL | Cada servicio mantiene una base de datos independiente para sus propios registros. |
| Redis | Infraestructura compartida utilizada por los servicios que requieren almacenamiento temporal, caché o revocación de tokens. |
| Proveedor de IA | IAService depende de un proveedor externo para procesar las consultas de inteligencia artificial. |
| SignalR | MensajeService utiliza esta tecnología para mantener la comunicación en tiempo real. |
| Almacenamiento de archivos | Los servicios que administran archivos utilizan mecanismos de almacenamiento correspondientes a sus funcionalidades. |

La identificación de estas dependencias permite conocer qué elementos necesita cada componente para operar y cuáles deben configurarse durante su integración.

### 5.3. Identificación de componentes candidatos

Los componentes candidatos se determinaron a partir de las funcionalidades identificadas durante la ingeniería del dominio.

Se consideraron dos tipos de componentes:

**Componentes desarrollados para Nootra**

Son los servicios que implementan las reglas y funcionalidades propias de la plataforma:

- AuthService.
- BookService.
- IAService.
- MensajeService.
- FastNotesService.
- TaskService.
- CalendarService.
- SubscriptionService.

**Componentes y tecnologías reutilizadas**

Son bibliotecas, frameworks y herramientas existentes que permiten resolver problemas técnicos comunes sin desarrollar una implementación propia desde cero.

Entre ellos se encuentran PostgreSQL, Redis, Entity Framework Core, SQLAlchemy, FastAPI, ASP.NET Core, JWT, BCrypt, AES-GCM y SignalR.

### 5.4. Selección o construcción de componentes

La selección de componentes considera si una funcionalidad puede resolverse mediante una solución existente o si requiere una implementación específica.

En Nootra se reutilizaron tecnologías consolidadas para resolver tareas comunes, mientras que las reglas propias de la plataforma se desarrollaron dentro de los servicios correspondientes.

La siguiente tabla presenta algunas decisiones representativas:

| Funcionalidad | Componente reutilizado | Alternativa de desarrollo propio | Decisión |
|---|---|---|---|
| Motor de base de datos | PostgreSQL | Desarrollar un mecanismo propio de almacenamiento. | Reutilizar. |
| Acceso a datos de AuthService | Entity Framework Core | Implementar manualmente la comunicación y el mapeo de datos. | Reutilizar. |
| Autenticación mediante JWT | Bibliotecas JWT para .NET | Implementar manualmente la generación y validación de tokens. | Reutilizar. |
| Hash de contraseñas | BCrypt | Implementar un algoritmo propio de almacenamiento de contraseñas. | Reutilizar. |
| Almacenamiento de revocaciones | Redis | Construir un mecanismo propio de almacenamiento y consulta. | Reutilizar. |
| Cifrado de información personal | AES-GCM mediante mecanismos criptográficos disponibles. | Desarrollar un algoritmo criptográfico propio. | Reutilizar el mecanismo estándar. |
| Comunicación en tiempo real | SignalR | Construir un protocolo propio de comunicación. | Reutilizar. |
| API HTTP en Python | FastAPI | Construir un framework propio para administrar solicitudes. | Reutilizar. |

La reutilización de estos elementos permite concentrar el esfuerzo de desarrollo en las reglas de negocio y funcionalidades particulares de Nootra.

## 6. Contratos e interfaces de los componentes

Un componente debe exponer una interfaz que permita a otros elementos conocer qué operaciones ofrece y cómo deben utilizarse.

El contrato de un componente establece:

- Servicios u operaciones disponibles.
- Precondiciones que deben cumplirse antes de invocar una operación.
- Postcondiciones que describen el resultado esperado.
- Dependencias necesarias para su funcionamiento.

En Nootra, las interfaces HTTP permiten que los clientes interactúen con los servicios. Los contratos se relacionan con las especificaciones formales de la Unidad 1 y las especificaciones funcionales de la Unidad 2.

### 6.1. Relación entre especificación y contrato

| Elemento del contrato | Descripción | Relación con las unidades anteriores |
|---|---|---|
| Operaciones | Funcionalidades que el componente ofrece al exterior. | Especificación funcional de la Unidad 2. |
| Precondiciones | Condiciones que deben cumplirse antes de ejecutar una operación. | Esquemas Z de la Unidad 1. |
| Postcondiciones | Resultados que garantiza la operación después de ejecutarse. | Esquemas Z de la Unidad 1. |
| Dependencias | Otros componentes o recursos necesarios para operar. | Arquitectura de componentes de la Unidad 3. |

Esta relación permite mantener consistencia entre el comportamiento esperado de las operaciones y la manera en que los componentes se integran.

### 6.2. Contrato del componente AuthService

AuthService se seleccionó como componente de referencia porque administra una funcionalidad transversal: la identidad de los usuarios.

| Elemento | Descripción |
|---|---|
| Nombre | AuthService |
| Responsabilidad | Administración de cuentas y mecanismos de autenticación. |
| Interfaz principal | API HTTP mediante rutas `/api/User`. |
| Entrada | Solicitudes de registro, inicio de sesión, renovación de tokens y administración de cuentas. |
| Salida | Respuestas HTTP con información de la operación y, cuando corresponde, tokens de autenticación. |
| Persistencia | PostgreSQL. |
| Dependencias | Redis, bibliotecas JWT, BCrypt, AES-GCM y servicio de correo electrónico. |
| Consumidores | Los clientes y servicios protegidos de Nootra. |

**Operaciones principales de su interfaz:**

- Registrar una cuenta.
- Iniciar sesión.
- Renovar tokens.
- Consultar información de la cuenta.
- Cerrar sesión.
- Cambiar contraseña.
- Modificar información de la cuenta.
- Eliminar cuenta.
- Administrar imagen de perfil.
- Solicitar recuperación de contraseña.
- Restablecer contraseña.

**Precondiciones generales:**

- La solicitud debe contener los datos requeridos por la operación.
- Los datos recibidos deben cumplir las reglas de validación.
- Las operaciones protegidas requieren un token válido.
- Las operaciones sobre una cuenta deben respetar las reglas de identidad y propiedad.

**Postcondiciones generales:**

- La operación devuelve una respuesta HTTP correspondiente al resultado.
- Las modificaciones válidas se reflejan en la información persistida.
- Las operaciones de autenticación generan o renuevan los tokens correspondientes.
- Las operaciones de cierre de sesión y cambio de contraseña aplican los mecanismos de revocación correspondientes.

Los contratos específicos de cada operación se encuentran relacionados con las especificaciones formales y funcionales documentadas en las unidades anteriores.

### 6.3. Interfaces de los ocho servicios

| Servicio | Interfaz principal | Operaciones que ofrece |
|---|---|---|
| AuthService | API HTTP `/api/User` | Registro, inicio de sesión, renovación de tokens, administración de cuentas y recuperación de contraseñas. |
| BookService | API HTTP de libros, notas y archivos adjuntos. | Administración de libros, notas, favoritos, archivos y recursos públicos. |
| IAService | API HTTP de conversaciones y mensajes. | Administración de conversaciones, consulta a IA y administración de mensajes. |
| MensajeService | API HTTP y Hub SignalR `/hubs/messages`. | Administración de contactos, conversaciones, mensajes y comunicación en tiempo real. |
| FastNotesService | API HTTP de notas rápidas. | Creación, consulta y eliminación de notas. |
| TaskService | API HTTP de tareas. | Administración de tareas, prioridades, vencimientos y filtros. |
| CalendarService | API HTTP de eventos. | Administración y consulta de eventos del calendario. |
| SubscriptionService | API HTTP de planes, suscripciones y pagos. | Consulta de planes, administración de suscripciones, métodos de pago y transacciones. |

Cada interfaz define las operaciones disponibles para los consumidores del componente. La documentación de sus rutas, parámetros, respuestas y códigos HTTP se encuentra en la documentación API correspondiente a cada servicio.

## 7. Interacción e integración de componentes

La integración permite que los componentes trabajen de manera coordinada para proporcionar las funcionalidades de la plataforma.

En Nootra, la interacción se realiza principalmente mediante interfaces HTTP y mecanismos compartidos de autenticación e infraestructura.

### 7.1. Integración mediante autenticación

AuthService actúa como el componente encargado de emitir los tokens JWT.

El proceso general es el siguiente:

1. El usuario envía sus credenciales a AuthService.
2. AuthService valida las credenciales.
3. Si son correctas, genera los tokens de autenticación.
4. El cliente utiliza el token de acceso para realizar solicitudes protegidas.
5. Los servicios receptores validan el token antes de permitir el acceso a sus recursos.
6. Si el token no es válido o ha expirado, la solicitud no obtiene acceso al recurso protegido.

Este mecanismo permite mantener una identidad común entre los servicios sin concentrar todas las funcionalidades en AuthService.

### 7.2. Integración mediante infraestructura compartida

Redis funciona como infraestructura compartida para los servicios que requieren almacenamiento temporal.

Entre sus usos se encuentran:

- Revocación de tokens de acceso en AuthService.
- Almacenamiento temporal de información en BookService.
- Almacenamiento temporal de información relacionada con IAService y MensajeService, según sus necesidades de implementación.

El uso de Redis no sustituye las bases de datos principales. Su función es complementar la persistencia mediante operaciones de almacenamiento temporal.

### 7.3. Integración con servicios externos

IAService utiliza un proveedor externo de modelos de inteligencia artificial para procesar las consultas de los usuarios.

Esta dependencia permite incorporar capacidades de inteligencia artificial sin desarrollar un modelo propio. Sin embargo, también significa que la disponibilidad de esta funcionalidad depende del proveedor externo y de la conectividad correspondiente.

### 7.4. Separación de responsabilidades

La integración no implica que todos los servicios deban acceder directamente a las bases de datos de los demás componentes.

Cada servicio conserva la responsabilidad de administrar su información y exponer las operaciones necesarias mediante su interfaz.

Esta separación contribuye a:

- Reducir el acoplamiento entre funcionalidades.
- Facilitar el mantenimiento individual.
- Identificar con claridad las responsabilidades.
- Permitir que los servicios evolucionen de manera independiente.
- Evitar que un componente concentre las operaciones de toda la plataforma.

## 8. Economía de la Ingeniería de Software Basada en Componentes

La economía de la ISBC compara el costo de reutilizar un componente existente con el costo de desarrollar una solución nueva.

El objetivo es seleccionar la alternativa que represente un menor esfuerzo sin comprometer la calidad, seguridad o mantenibilidad del sistema.

La reutilización no significa que un componente pueda incorporarse sin esfuerzo. Antes de integrarlo es necesario buscarlo, comprender su funcionamiento, adaptar sus interfaces, realizar la integración y considerar su mantenimiento.

### 8.1. Costo de reutilización y desarrollo

Para evaluar las alternativas se consideran las siguientes expresiones:

**Costo de reutilización:**

```text
Reutilizar =
    Buscar
  + Entender
  + Adaptar
  + Integrar
  + Mantener
```

**Costo de desarrollo propio:**

```text
Desarrollar =
    Análisis
  + Diseño
  + Implementación
  + Pruebas
```

La decisión se establece comparando ambos costos:

- Si reutilizar cuesta menos que desarrollar, se recomienda reutilizar.
- Si desarrollar cuesta menos que reutilizar, conviene construir el componente.
- Si los costos son similares, deben considerarse factores adicionales como seguridad, calidad, documentación, licencias y mantenimiento.

### 8.2. Evaluación de reutilización en Nootra

Durante el desarrollo de AuthService se identificaron diferentes funcionalidades que podían resolverse mediante componentes existentes.

| Componente o funcionalidad | Alternativa reutilizada | Alternativa propia | Decisión |
|---|---|---|---|
| Motor de base de datos | PostgreSQL. | Desarrollar un mecanismo propio de almacenamiento. | Reutilizar. |
| Acceso a datos | Entity Framework Core. | Implementar manualmente la comunicación y el mapeo de datos. | Reutilizar. |
| Autenticación JWT | Bibliotecas JWT disponibles para .NET. | Implementar manualmente la generación y validación de tokens. | Reutilizar. |
| Hash de contraseñas | BCrypt. | Implementar un algoritmo propio de almacenamiento de contraseñas. | Reutilizar. |
| Almacenamiento de revocaciones | Redis. | Construir un mecanismo propio de almacenamiento y consulta. | Reutilizar. |
| Cifrado de información personal | AES-GCM mediante mecanismos criptográficos disponibles. | Desarrollar un algoritmo criptográfico propio. | Reutilizar el mecanismo estándar. |

Estas decisiones reducen el esfuerzo de implementación y permiten utilizar soluciones existentes para problemas técnicos ampliamente conocidos.

### 8.3. Beneficios y riesgos de la reutilización

**Beneficios:**

- Reducción del tiempo de desarrollo.
- Menor esfuerzo de implementación.
- Aprovechamiento de tecnologías probadas.
- Mayor concentración en las funcionalidades propias del sistema.
- Facilidad para mantener mecanismos técnicos conocidos.

**Riesgos:**

- Dependencia de bibliotecas o proveedores externos.
- Posibles problemas de compatibilidad entre versiones.
- Restricciones de licenciamiento.
- Dependencia del mantenimiento de componentes externos.
- Riesgos asociados con componentes vulnerables o desactualizados.
- Dificultad para adaptar componentes que no cumplen completamente los requisitos.

Por esta razón, la reutilización debe acompañarse de una evaluación de seguridad, compatibilidad, documentación y mantenimiento.

## 9. Catálogo de componentes

Un catálogo de componentes permite clasificar, documentar y recuperar los elementos disponibles para su reutilización.

Su propósito es facilitar la identificación de componentes existentes antes de desarrollar nuevas soluciones.

Para documentar la arquitectura de Nootra se presenta el siguiente catálogo lógico de componentes.

| ID | Componente | Categoría | Responsabilidad | Tecnología principal |
|---|---|---|---|---|
| C01 | AuthService | Componente de negocio | Identidad, cuentas y autenticación. | ASP.NET Core |
| C02 | BookService | Componente de negocio | Libros, notas y archivos adjuntos. | FastAPI |
| C03 | IAService | Componente de negocio | Conversaciones y asistencia mediante IA. | FastAPI |
| C04 | MensajeService | Componente de negocio | Contactos y comunicación en tiempo real. | ASP.NET Core y SignalR |
| C05 | FastNotesService | Componente de negocio | Notas rápidas. | FastAPI |
| C06 | TaskService | Componente de negocio | Administración de tareas. | FastAPI |
| C07 | CalendarService | Componente de negocio | Administración de eventos. | FastAPI |
| C08 | SubscriptionService | Componente de negocio | Planes, suscripciones y transacciones simuladas. | FastAPI |
| T01 | PostgreSQL | Infraestructura reutilizada | Persistencia relacional. | PostgreSQL |
| T02 | Redis | Infraestructura reutilizada | Almacenamiento temporal y caché. | Redis |
| T03 | JWT | Tecnología reutilizada | Identificación y validación de sesiones. | Bibliotecas JWT |
| T04 | BCrypt | Tecnología reutilizada | Hash de contraseñas. | BCrypt |
| T05 | AES-GCM | Tecnología reutilizada | Cifrado de información personal. | Criptografía estándar |
| T06 | SignalR | Tecnología reutilizada | Comunicación en tiempo real. | SignalR |

Este catálogo es una representación documental de los componentes identificados durante el análisis. No representa la existencia de un repositorio centralizado de paquetes o componentes desplegado dentro del proyecto.

## 10. Verificación de la arquitectura basada en componentes

La verificación de esta unidad se realizó mediante una revisión documental de la arquitectura y de los contratos definidos para sus componentes.

Se revisaron los siguientes aspectos:

| ID | Aspecto revisado | Resultado de la revisión |
|---|---|---|
| ARQ-01 | Identificación de componentes | Se identificaron los ocho servicios y sus responsabilidades dentro del sistema. |
| ARQ-02 | Definición de interfaces | Se documentaron las operaciones que cada servicio ofrece al exterior. |
| ARQ-03 | Contratos | Se consideraron precondiciones y postcondiciones para describir el comportamiento esperado de las operaciones. |
| ARQ-04 | Persistencia | Se definió el uso de bases de datos PostgreSQL independientes por servicio. |
| ARQ-05 | Dependencias e integración | Se identificaron las relaciones entre los servicios y el uso compartido de Redis. |

### 10.1. Relación con la especificación formal y funcional

Los contratos de los componentes permiten establecer qué servicios ofrecen, qué condiciones deben cumplirse antes de invocarlos y qué resultados garantizan después de su ejecución.

Las precondiciones y postcondiciones de los esquemas Z de la Unidad 1 sirven como referencia para definir los contratos de las operaciones.

Por su parte, las especificaciones funcionales y los casos de prueba de la Unidad 2 permiten establecer cómo debe verificarse el comportamiento de las interfaces.

De esta manera, las tres unidades se relacionan de la siguiente forma:

```mermaid
flowchart TD
    U1[Unidad 1: Especificación formal en Z]
    U2[Unidad 2: Especificación funcional y pruebas]
    U3[Unidad 3: Arquitectura basada en componentes]

    U1 --> CONTRATO[Precondiciones y postcondiciones]
    U2 --> CONTRATO
    CONTRATO --> INTERFAZ[Contratos de interfaces]
    INTERFAZ --> COMPONENTES[Componentes de Nootra]
    COMPONENTES --> INTEGRACION[Integración y verificación]
```

Esta relación permite mantener trazabilidad entre los requisitos, el comportamiento esperado y la organización arquitectónica del sistema.

## 11. Resultados obtenidos

El análisis de la Unidad 3 permitió documentar la organización modular de Nootra y establecer las responsabilidades de sus ocho servicios.

Entre los resultados principales se encuentran:

- Identificación de los ocho componentes principales del backend.
- Definición de sus responsabilidades funcionales.
- Identificación de las interfaces mediante las cuales ofrecen sus operaciones.
- Documentación de las principales dependencias técnicas.
- Elaboración de un glosario del dominio.
- Identificación de tecnologías reutilizadas.
- Definición de contratos generales para los componentes.
- Elaboración de un catálogo lógico de componentes.
- Relación entre las especificaciones formales, funcionales y los contratos de las interfaces.

La revisión documental permitió comprobar que la arquitectura mantiene una separación de responsabilidades y que las dependencias principales se encuentran identificadas.

## 12. Limitaciones y consideraciones

Aunque la arquitectura de Nootra se encuentra organizada mediante servicios independientes, existen aspectos que deben considerarse para su evolución:

- La integración entre servicios requiere mantener configuraciones compatibles de autenticación y autorización.
- Las tecnologías reutilizadas deben actualizarse para conservar su compatibilidad y seguridad.
- La disponibilidad de IAService depende de un proveedor externo.
- Redis representa una infraestructura compartida cuya disponibilidad debe considerarse en la operación de los servicios que lo utilizan.
- La arquitectura requiere un entorno de despliegue que permita administrar las instancias, bases de datos y configuraciones de cada componente.
- El catálogo presentado es documental y no corresponde a un repositorio automatizado de componentes.
- La verificación de esta unidad fue documental; no constituye una medición cuantitativa de acoplamiento, cohesión o rendimiento.

Estas consideraciones no impiden el funcionamiento de la arquitectura desarrollada, pero representan aspectos importantes para su mantenimiento y crecimiento.

## 13. Conclusión

La aplicación de los principios de la Ingeniería de Software Basada en Componentes permitió organizar Nootra mediante ocho servicios independientes, cada uno con responsabilidades específicas e interfaces definidas.

La ingeniería del dominio facilitó la identificación de los conceptos principales de la plataforma, mientras que el desarrollo basado en componentes permitió establecer la organización de los servicios, sus dependencias y las tecnologías reutilizadas.

La selección de AuthService como módulo de referencia permitió analizar con mayor detalle la importancia de los contratos, las interfaces y la reutilización de componentes técnicos para resolver problemas comunes, como la autenticación, el almacenamiento, el cifrado y la administración de sesiones.

La arquitectura modular resultante facilita el mantenimiento y permite que las funcionalidades evolucionen de manera organizada. Además, la separación de responsabilidades reduce la necesidad de concentrar todas las operaciones en un único componente.

Finalmente, esta unidad permitió relacionar los conocimientos de especificación formal y verificación funcional con la organización arquitectónica del sistema, estableciendo una base técnica para analizar su evolución mediante los principios de reingeniería de software de la Unidad 4.