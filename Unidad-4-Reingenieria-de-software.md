# Unidad 4. Reingeniería de Software

## 1. Introducción

La reingeniería de software es un proceso que permite analizar un sistema existente, recuperar el conocimiento relacionado con su funcionamiento y reconstruirlo o modernizarlo para mejorar su estructura, mantenibilidad y adaptación a nuevas necesidades.

En Nootra, esta unidad se enfocó en analizar la evolución de la versión anterior de la plataforma hacia su arquitectura backend actual. El sistema original fue desarrollado mediante tecnologías web tradicionales, mientras que la nueva implementación utiliza servicios independientes y tecnologías especializadas para cada responsabilidad.

El módulo seleccionado para el proceso de reingeniería fue **Usuarios y autenticación**, debido a que representa el punto de acceso a las funcionalidades protegidas de la plataforma. Su modernización dio lugar a AuthService, un servicio independiente desarrollado con C# y ASP.NET Core 8.

Es importante aclarar que el trabajo no consistió en una migración directa del código anterior. La versión previa se utilizó como referencia para recuperar funcionalidades y reglas de negocio. Posteriormente, el módulo de autenticación fue reconstruido desde cero mediante una arquitectura y tecnologías diferentes.

El proceso permitió conservar el propósito funcional del módulo, incorporar mecanismos de seguridad más completos y establecer una estructura independiente que facilita su mantenimiento y evolución.

## 2. Objetivo

Analizar la evolución de Nootra desde su versión monolítica desarrollada con PHP y MySQL hacia su arquitectura backend actual basada en servicios independientes, identificando los cambios estructurales y tecnológicos realizados, así como sus beneficios y costos asociados.

## 3. Antecedentes del sistema

Nootra comenzó como una aplicación desarrollada mediante tecnologías web tradicionales. La versión anterior integraba funcionalidades de la plataforma dentro de una estructura monolítica.

En esa implementación, PHP se utilizaba para el procesamiento del lado del servidor, JavaScript para la interacción del lado del cliente y HTML y CSS para la estructura y presentación de la interfaz. MySQL formaba parte de la infraestructura de persistencia del sistema anterior.

A partir de esa versión se identificó la necesidad de contar con una estructura backend más organizada, capaz de administrar la identidad de los usuarios y proporcionar mecanismos de autenticación y protección de cuentas.

### 3.1. Descripción del sistema anterior

| Elemento | Descripción |
|---|---|
| Sistema | Versión inicial de Nootra. |
| Arquitectura | Aplicación monolítica. |
| Lenguaje del servidor | PHP. |
| Interacción del cliente | JavaScript. |
| Estructura de la interfaz | HTML. |
| Presentación | CSS. |
| Persistencia | MySQL. |
| Área seleccionada | Usuarios y autenticación. |
| Responsabilidad | Administración de cuentas y acceso de usuarios. |
| Limitación identificada | Necesidad de una arquitectura backend independiente y mecanismos de seguridad más completos. |

### 3.2. Módulo seleccionado

El módulo de usuarios y autenticación fue seleccionado porque constituye la base de acceso a las funcionalidades protegidas de Nootra.

Su responsabilidad principal consiste en administrar las cuentas de los usuarios y permitir que las solicitudes realizadas a la plataforma puedan asociarse con una identidad autenticada.

Las funcionalidades principales que debían conservarse o contemplarse en la solución modernizada fueron:

- Registro de usuarios.
- Inicio de sesión.
- Renovación de tokens de acceso.
- Cierre de sesión.
- Consulta de información de cuenta.
- Actualización de información de cuenta.
- Cambio de contraseña.
- Solicitud de recuperación de contraseña.
- Restablecimiento de contraseña.
- Eliminación de cuenta.

Estas operaciones constituyeron la base funcional del actual AuthService.

## 4. Ingeniería inversa

La ingeniería inversa consiste en analizar un sistema existente para recuperar información sobre su estructura, funcionamiento, responsabilidades y reglas de negocio.

En el caso de Nootra, esta actividad permitió identificar las responsabilidades funcionales del módulo de usuarios y autenticación antes de construir su nueva implementación.

El propósito no fue copiar el código anterior, sino comprender qué debía hacer el módulo y qué funcionalidades debían mantenerse en la nueva versión.

### 4.1. Recuperación de funcionalidades

Durante el análisis del sistema anterior se identificaron las siguientes responsabilidades:

| Funcionalidad recuperada | Propósito |
|---|---|
| Registro de usuarios | Permitir la creación de nuevas cuentas. |
| Inicio de sesión | Comprobar las credenciales de acceso. |
| Administración de cuentas | Consultar y modificar información del usuario. |
| Renovación de sesión | Mantener el acceso mediante mecanismos de renovación de tokens. |
| Cierre de sesión | Permitir que el usuario finalice su sesión. |
| Cambio de contraseña | Actualizar las credenciales de acceso. |
| Recuperación de contraseña | Permitir recuperar el acceso a una cuenta. |
| Eliminación de cuenta | Permitir eliminar una cuenta registrada. |

La recuperación de estas funcionalidades permitió establecer el alcance del nuevo componente y mantener la continuidad del propósito original del módulo.

### 4.2. Análisis de limitaciones

A partir del análisis del antecedente se identificó la necesidad de separar las responsabilidades del módulo de autenticación y construir una implementación backend independiente.

Las principales necesidades de modernización fueron:

- Separar la administración de usuarios de las demás funcionalidades de la plataforma.
- Establecer una interfaz de comunicación mediante una API.
- Incorporar mecanismos de autenticación basados en tokens.
- Mejorar la protección de las contraseñas.
- Implementar mecanismos de revocación de sesiones.
- Proteger determinados datos personales mediante cifrado.
- Organizar la persistencia mediante una tecnología adecuada para el nuevo servicio.
- Facilitar la integración con los demás componentes de Nootra.

No se atribuyen mecanismos específicos de seguridad a la versión anterior cuando no existe evidencia suficiente de su implementación.

### 4.3. Resultado de la ingeniería inversa

El resultado de esta etapa fue la recuperación del conocimiento funcional necesario para reconstruir el módulo de autenticación.

Se identificaron las operaciones principales, las responsabilidades del componente y las necesidades que debía satisfacer la nueva implementación.

Este conocimiento permitió avanzar hacia la reestructuración sin descartar el propósito funcional del sistema anterior.

## 5. Reestructuración del sistema

La reestructuración consiste en organizar los elementos identificados durante la ingeniería inversa para establecer una estructura más clara y adecuada para el mantenimiento del software.

En Nootra, la reestructuración se orientó a separar el módulo de usuarios y autenticación de la estructura monolítica anterior, convirtiéndolo en un servicio backend independiente.

### 5.1. Separación de responsabilidades

En la nueva organización, AuthService concentra las operaciones relacionadas con:

- Administración de cuentas.
- Registro y autenticación de usuarios.
- Administración de sesiones.
- Renovación y revocación de tokens.
- Cambio y recuperación de contraseñas.
- Protección de información personal.
- Administración de imágenes de perfil.

Esta separación permite que los demás servicios de Nootra utilicen los mecanismos de autenticación sin tener que implementar nuevamente la administración de cuentas.

### 5.2. Nueva organización arquitectónica

La evolución estructural puede representarse de la siguiente manera:

**Arquitectura anterior:**

```mermaid
flowchart TB
    CLIENTE[Cliente web]
    MONOLITO[Aplicación monolítica Nootra]
    PHP[Procesamiento PHP]
    DB[(MySQL)]

    CLIENTE --> MONOLITO
    MONOLITO --> PHP
    PHP --> DB
```

**Arquitectura backend actual:**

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

    AUTHDB[(PostgreSQL Auth)]
    BOOKDB[(PostgreSQL Books)]
    IADB[(PostgreSQL IA)]
    MSGDB[(PostgreSQL Mensajes)]
    NOTESDB[(PostgreSQL FastNotes)]
    TASKDB[(PostgreSQL Tasks)]
    CALDB[(PostgreSQL Calendar)]
    SUBDB[(PostgreSQL Subscription)]

    REDIS[(Redis compartido)]

    CLIENTE --> AUTH
    CLIENTE --> BOOK
    CLIENTE --> IA
    CLIENTE --> MSG
    CLIENTE --> NOTES
    CLIENTE --> TASK
    CLIENTE --> CAL
    CLIENTE --> SUB

    AUTH --> AUTHDB
    BOOK --> BOOKDB
    IA --> IADB
    MSG --> MSGDB
    NOTES --> NOTESDB
    TASK --> TASKDB
    CAL --> CALDB
    SUB --> SUBDB

    AUTH -.-> REDIS
    BOOK -.-> REDIS
    IA -.-> REDIS
    MSG -.-> REDIS

    AUTH -. Emisión de JWT .-> BOOK
    AUTH -. Emisión de JWT .-> IA
    AUTH -. Emisión de JWT .-> MSG
    AUTH -. Emisión de JWT .-> NOTES
    AUTH -. Emisión de JWT .-> TASK
    AUTH -. Emisión de JWT .-> CAL
    AUTH -. Emisión de JWT .-> SUB
```

El segundo diagrama representa la organización actual del backend. Cada servicio mantiene responsabilidades y persistencia independientes. La autenticación se centraliza en AuthService mediante tokens JWT utilizados por los servicios protegidos.

Redis representa infraestructura compartida para los servicios que lo utilizan, no una base de datos principal común a todos los componentes.

### 5.3. Beneficios de la reestructuración

La nueva organización proporciona los siguientes beneficios:

- Separación de responsabilidades funcionales.
- Mayor claridad en la organización del backend.
- Independencia en la administración de datos por servicio.
- Posibilidad de mantener y actualizar componentes de manera individual.
- Integración mediante interfaces definidas.
- Centralización de la emisión de tokens de autenticación.
- Mayor facilidad para identificar dependencias técnicas.

## 6. Ingeniería directa

La ingeniería directa consiste en aplicar nuevamente el proceso de desarrollo de software sobre una arquitectura nueva, utilizando el conocimiento recuperado durante la ingeniería inversa.

En Nootra, esta etapa consistió en reconstruir el módulo de usuarios y autenticación mediante AuthService.

La nueva implementación conservó las funcionalidades principales identificadas en el sistema anterior, pero utilizó tecnologías y mecanismos de seguridad diferentes.

### 6.1. Tecnologías utilizadas

| Tecnología | Función dentro de AuthService |
|---|---|
| C# | Lenguaje de programación del servicio. |
| ASP.NET Core 8 | Framework para desarrollar la API. |
| Entity Framework Core | ORM para la comunicación con la base de datos. |
| PostgreSQL | Persistencia de la información de usuarios. |
| JWT | Generación y validación de tokens de acceso. |
| BCrypt | Hash de contraseñas. |
| Redis | Almacenamiento temporal de revocaciones de tokens. |
| AES-GCM | Cifrado de determinados datos personales. |
| FluentValidation | Validación de datos de entrada. |
| MailKit | Envío de correos electrónicos para recuperación de contraseñas. |
| SkiaSharp | Procesamiento de imágenes de perfil. |
| Swashbuckle | Generación de documentación OpenAPI y Swagger. |

### 6.2. Reconstrucción de funcionalidades

Las funcionalidades recuperadas durante la ingeniería inversa se implementaron mediante las siguientes operaciones:

| Funcionalidad | Nueva implementación |
|---|---|
| Registro de usuarios | Endpoint de registro de cuentas. |
| Inicio de sesión | Validación de credenciales y emisión de tokens. |
| Renovación de sesión | Renovación de tokens de autenticación. |
| Cierre de sesión | Revocación del token de acceso mediante Redis. |
| Consulta de cuenta | Obtención de información del usuario autenticado. |
| Actualización de cuenta | Modificación de los datos permitidos del perfil. |
| Cambio de contraseña | Actualización de credenciales y revocación de la sesión correspondiente. |
| Recuperación de contraseña | Generación de un token temporal y envío por correo electrónico. |
| Restablecimiento de contraseña | Validación del token y establecimiento de una nueva contraseña. |
| Eliminación de cuenta | Eliminación de la cuenta del usuario. |

Además, la nueva implementación incorpora operaciones para administrar la imagen de perfil.

### 6.3. Incorporación de mecanismos de seguridad

Uno de los principales cambios de la ingeniería directa fue incorporar mecanismos de seguridad específicos para proteger las cuentas y la información de los usuarios.

**Autenticación mediante JWT**

AuthService genera tokens de acceso JWT que permiten identificar al usuario en las solicitudes protegidas.

Los tokens contienen información de identificación y tienen una vigencia limitada. El servicio también administra refresh tokens para renovar las sesiones.

**Protección de contraseñas mediante BCrypt**

Las contraseñas no se almacenan como texto plano. Se utiliza BCrypt para generar hashes que permiten verificar las credenciales sin conservar la contraseña original.

**Revocación de tokens mediante Redis**

Cuando el usuario cierra sesión o cambia su contraseña, AuthService utiliza Redis para registrar la revocación del identificador del token de acceso.

**Cifrado de información personal mediante AES-GCM**

Se utiliza AES-GCM para proteger determinados campos personales, entre ellos:

- Nombre completo.
- Biografía.
- Número telefónico.
- País.
- Ciudad.
- Institución.
- Carrera.
- Matrícula o identificador estudiantil.

**Recuperación de contraseñas**

El servicio incorpora un mecanismo de recuperación mediante correo electrónico. El proceso utiliza tokens temporales y almacenamiento de hashes para evitar conservar el token de recuperación en texto plano.

### 6.4. Resultado de la ingeniería directa

El resultado de esta etapa fue la construcción de AuthService como un componente independiente de la arquitectura backend de Nootra.

La nueva implementación conserva el propósito funcional del módulo anterior y agrega mecanismos de autenticación, protección de credenciales y administración de sesiones.

El servicio también proporciona una interfaz HTTP documentada mediante Swagger, lo que facilita la revisión de sus operaciones y la integración con los demás componentes.

## 7. Comparación entre la implementación anterior y la actual

La siguiente tabla resume los principales cambios identificados durante el proceso de reingeniería.

| Aspecto | Versión anterior | Nueva implementación |
|---|---|---|
| Organización | Aplicación monolítica. | Servicio backend independiente. |
| Lenguaje del servidor | PHP. | C#. |
| Framework backend | PHP dentro de la aplicación anterior. | ASP.NET Core 8. |
| Cliente web | JavaScript, HTML y CSS. | Backend expuesto mediante API HTTP. |
| Persistencia | MySQL. | PostgreSQL. |
| Acceso a datos | Implementación anterior. | Entity Framework Core. |
| Autenticación | Funcionalidad de acceso del módulo original. | JWT. |
| Protección de contraseñas | No se atribuye un mecanismo específico sin evidencia del código anterior. | BCrypt. |
| Revocación de sesiones | No documentada en el antecedente. | Redis. |
| Protección de datos personales | No documentada en el antecedente. | AES-GCM para campos seleccionados. |
| Recuperación de contraseña | Funcionalidad considerada dentro del alcance. | Flujo mediante correo electrónico. |
| Integración con otras áreas | Dependiente de la estructura original. | Servicio de autenticación reutilizable. |
| Documentación de API | No identificada como parte de la estructura anterior. | OpenAPI y Swagger. |

La comparación muestra que la modernización no se limitó a cambiar el lenguaje de programación. También modificó la organización arquitectónica, los mecanismos de persistencia, la exposición de operaciones y la protección de información.

## 8. Economía de la reingeniería

La economía de la reingeniería compara las alternativas disponibles frente a un sistema heredado y permite justificar qué estrategia resulta más conveniente.

No siempre es necesario conservar un sistema sin modificaciones ni reemplazarlo completamente. La decisión depende de factores como el costo de mantenimiento, la vida útil esperada, la complejidad de la reconstrucción y el valor del conocimiento funcional existente.

### 8.1. Alternativas de modernización

Se consideran cuatro alternativas principales:

| Alternativa | Descripción | Cuándo conviene |
|---|---|---|
| Dejar como está | Mantener el sistema heredado sin modificaciones. | Cuando el costo de mantenimiento es bajo y su vida útil restante es corta. |
| Reingenierizar | Modernizar el sistema mediante ingeniería inversa, reestructuración e ingeniería directa. | Cuando se necesita mejorar la arquitectura y conservar el conocimiento funcional existente. |
| Reescribir desde cero | Sustituir completamente el software sin aprovechar el conocimiento recuperado. | Cuando la solución anterior ya no resulta aprovechable y se puede asumir el esfuerzo de reconstrucción. |
| Reemplazar por COTS | Utilizar un producto comercial ya desarrollado. | Cuando los requisitos son estándar y no representan una funcionalidad diferenciadora. |

### 8.2. Evaluación de alternativas para Nootra

Para evaluar la modernización del módulo de autenticación se consideraron las cuatro alternativas anteriores.

| Alternativa | Evaluación para Nootra |
|---|---|
| Dejar como está | No resulta conveniente porque se mantendrían las limitaciones de la arquitectura anterior. |
| Reingenierizar | Permite mantener las responsabilidades del módulo y adoptar una arquitectura independiente. |
| Reescribir desde cero | Implica mayor esfuerzo para reconstruir requisitos, validar comportamientos y desarrollar las funcionalidades sin aprovechar el conocimiento recuperado. |
| Reemplazar por COTS | Podría reducir el desarrollo inicial, pero introduce dependencia de un proveedor y posibles costos de licenciamiento o adaptación. |

La alternativa seleccionada fue la reingeniería del módulo de autenticación.

Esta decisión permitió recuperar las funcionalidades del sistema anterior y reconstruirlas mediante tecnologías actuales, sin depender de una migración directa del código heredado.

### 8.3. Análisis cualitativo de costos y beneficios

No se cuenta con mediciones monetarias ni registros de horas suficientes para establecer una comparación económica cuantitativa entre las alternativas. Por ello, el análisis se presenta de manera cualitativa.

| Factor | Reingeniería aplicada | Beneficio o costo identificado |
|---|---|---|
| Recuperación de requisitos | Se analizaron las funcionalidades del módulo anterior. | Evita reconstruir el alcance únicamente mediante suposiciones. |
| Desarrollo | Se construyó AuthService con tecnologías diferentes. | Requiere esfuerzo de implementación y adaptación. |
| Seguridad | Se incorporaron JWT, BCrypt, Redis y AES-GCM. | Mejora los mecanismos de protección del módulo. |
| Persistencia | Se adoptó PostgreSQL con Entity Framework Core. | Requiere configurar una nueva estructura de almacenamiento. |
| Integración | Se estableció una API independiente. | Facilita la integración, pero requiere administrar contratos y dependencias. |
| Mantenimiento | Se separó el módulo de autenticación. | Facilita la evolución individual del componente. |
| Verificación | Se utilizaron veinte casos funcionales. | Permite revisar el comportamiento de las operaciones implementadas. |

La decisión de reingeniería se justifica por la necesidad de modernizar la estructura del sistema y conservar el conocimiento funcional recuperado.

## 9. Verificación del proceso de reingeniería

La nueva implementación fue comprobada mediante los veinte casos funcionales CP-01 a CP-20 definidos para AuthService durante la Unidad 2.

Los resultados fueron satisfactorios para todos los escenarios ejecutados. La comprobación permitió revisar operaciones como el registro, inicio de sesión, renovación de tokens, cierre de sesión, modificación de cuenta y recuperación de contraseña.

### 9.1. Revisión del proceso

| ID | Aspecto revisado | Resultado |
|---|---|---|
| RE-01 | Recuperación de funcionalidades | Se identificaron las responsabilidades y operaciones principales del módulo de autenticación anterior. |
| RE-02 | Separación de responsabilidades | La nueva implementación organiza la lógica de autenticación y las operaciones relacionadas con la cuenta. |
| RE-03 | Reconstrucción tecnológica | El módulo se desarrolló con ASP.NET Core 8, Entity Framework Core y PostgreSQL. |
| RE-04 | Incorporación de mecanismos de seguridad | Se implementaron JWT, BCrypt, Redis y cifrado AES-GCM para los datos personales seleccionados. |
| RE-05 | Comprobación funcional | Se utilizaron los veinte casos de prueba de AuthService para comprobar el comportamiento de la nueva implementación. |

### 9.2. Alcance de la verificación

La comprobación permitió revisar el comportamiento funcional de la nueva implementación respecto a los escenarios definidos.

Sin embargo, es importante distinguir entre verificar la nueva implementación y demostrar una equivalencia completa con el sistema anterior.

No se realizó una comparación automatizada de equivalencia entre el código heredado y el nuevo. Tampoco se dispone de mediciones cuantitativas de rendimiento o costos que permitan demostrar una mejora porcentual.

Por lo tanto, la reingeniería se considera satisfactoria desde el punto de vista de los escenarios funcionales ejecutados, pero no representa una certificación de equivalencia total entre ambas implementaciones.

## 10. Resultados obtenidos

El proceso de reingeniería permitió obtener los siguientes resultados:

- Recuperación de las funcionalidades principales del módulo de usuarios y autenticación.
- Identificación de las responsabilidades del sistema anterior.
- Separación del módulo de autenticación respecto a la estructura monolítica.
- Construcción de AuthService mediante ASP.NET Core 8.
- Incorporación de PostgreSQL y Entity Framework Core.
- Implementación de autenticación mediante JWT.
- Protección de contraseñas mediante BCrypt.
- Incorporación de mecanismos de revocación mediante Redis.
- Cifrado de determinados datos personales mediante AES-GCM.
- Implementación de recuperación de contraseñas mediante correo electrónico.
- Exposición de las operaciones mediante una API documentada con Swagger.
- Verificación funcional mediante veinte casos de prueba.

El resultado principal fue transformar el módulo de autenticación en un componente independiente que forma parte de la arquitectura backend actual de Nootra.

## 11. Limitaciones y consideraciones

Aunque el proceso de reingeniería permitió construir una nueva implementación del módulo de autenticación, existen algunas limitaciones que deben considerarse:

- No se realizó una migración directa del código anterior.
- No se efectuó una comparación automatizada de equivalencia entre ambas implementaciones.
- No se dispone de métricas históricas que permitan cuantificar la mejora de rendimiento.
- No se realizó una comparación monetaria entre las alternativas de modernización.
- La nueva arquitectura requiere administrar servicios, bases de datos y configuraciones independientes.
- La seguridad debe mantenerse mediante revisiones y actualizaciones periódicas.
- La verificación realizada corresponde a los escenarios funcionales ejecutados y no sustituye una auditoría integral de seguridad.

Estas limitaciones permiten establecer con claridad el alcance real del trabajo y los aspectos que deberán considerarse en futuras etapas de evolución.

## 12. Conclusión

La aplicación de la reingeniería permitió recuperar el conocimiento funcional del módulo de usuarios y autenticación de la versión anterior de Nootra y utilizarlo como base para construir una nueva implementación.

Mediante la ingeniería inversa se identificaron las operaciones y responsabilidades principales del módulo. Posteriormente, la reestructuración permitió separar estas responsabilidades de la arquitectura monolítica anterior. Finalmente, mediante la ingeniería directa se desarrolló AuthService con ASP.NET Core 8, PostgreSQL y mecanismos de seguridad especializados.

La decisión de reingeniería permitió conservar el propósito funcional del sistema anterior sin depender de una migración directa de su código. Además, la nueva implementación incorpora mecanismos de autenticación, protección de credenciales, revocación de sesiones y cifrado de información personal.

Los veinte casos funcionales ejecutados permitieron comprobar los escenarios definidos para AuthService. Aunque no se realizó una comparación automatizada de equivalencia con el sistema heredado, los resultados obtenidos respaldan el funcionamiento de la nueva implementación dentro del alcance verificado.

En conclusión, la reingeniería representó un paso importante en la evolución de Nootra, al transformar una funcionalidad integrada en una aplicación monolítica en un servicio independiente, preparado para formar parte de una arquitectura backend modular y continuar evolucionando junto con la plataforma.