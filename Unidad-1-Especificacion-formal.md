# Unidad 1: Especificación formal

## 1. Introducción

La primera unidad del proyecto integrador se centra en la aplicación de métodos formales para describir el comportamiento esperado de las funcionalidades de Nootra.

Debido a que la plataforma cuenta con más de 150 funcionalidades distribuidas entre ocho microservicios, se seleccionó un conjunto representativo de operaciones para realizar su especificación formal mediante el lenguaje Z.

El propósito de este proceso es establecer una descripción precisa de los datos que administra cada servicio, las condiciones necesarias para ejecutar sus operaciones y los resultados que deben producirse después de su ejecución.

La especificación formal permite representar las reglas del sistema mediante estructuras matemáticas, facilitando la identificación de restricciones, relaciones entre entidades y modificaciones del estado.

## 2. Objetivo de la unidad

Definir formalmente un conjunto representativo de operaciones de Nootra mediante el método de especificación Z, estableciendo sus estados, condiciones previas y condiciones posteriores para describir el comportamiento esperado de las funcionalidades seleccionadas.

## 3. Alcance de la especificación

Para esta unidad se seleccionaron cuatro de los ocho microservicios que conforman Nootra:

- **AuthService:** administración de usuarios, autenticación y seguridad de las cuentas.
- **MensajeService:** administración de contactos, conversaciones y mensajes.
- **BookService:** administración de libros académicos, notas y archivos adjuntos.
- **IAService:** administración de conversaciones y mensajes con inteligencia artificial.

Se desarrollaron 30 especificaciones formales distribuidas de la siguiente manera:

| Microservicio | Operaciones | Cantidad |
|---|---|---:|
| AuthService | Registro, autenticación y administración de cuentas | 10 |
| MensajeService | Contactos, conversaciones y mensajería | 10 |
| BookService | Libros, notas y archivos adjuntos | 5 |
| IAService | Conversaciones y mensajes de inteligencia artificial | 5 |
| **Total** | | **30** |

La selección representa funcionalidades importantes de la plataforma y permite aplicar el método Z en distintos contextos del sistema.

Los cuatro servicios restantes —FastNotesService, TaskService, CalendarService y SubscriptionService— forman parte de la arquitectura funcional de Nootra, pero no se incluyeron en el conjunto de 30 operaciones formalizadas.

## 4. Fundamentos del lenguaje Z

El lenguaje Z es un método de especificación formal basado en la teoría de conjuntos y la lógica de predicados. Permite representar un sistema mediante estructuras matemáticas que describen sus datos, estados, restricciones y operaciones.

En Nootra se utiliza para definir el comportamiento esperado de las funcionalidades seleccionadas, independientemente de los detalles específicos de implementación.

### 4.1. Conjuntos básicos

Los conjuntos básicos representan los tipos de elementos que intervienen en el sistema.

Por ejemplo, en AuthService se utilizan conjuntos como:

| Conjunto | Representación |
|---|---|
| USER_ID | Identificadores únicos de usuarios |
| USERNAME | Nombres de usuario |
| EMAIL | Direcciones de correo electrónico |
| TEXT | Cadenas de texto |
| PASSWORD_HASH | Hashes de contraseñas |
| TOKEN | Tokens de actualización de sesión |
| ACCESS_JTI | Identificadores de tokens JWT |
| DATETIME | Fechas y horas |

En los demás servicios se definen conjuntos equivalentes para representar usuarios, contactos, conversaciones, libros, notas, archivos y mensajes.

### 4.2. Variables de estado

Las variables de estado representan la información que mantiene cada servicio durante su funcionamiento.

Por ejemplo, AuthService administra:

- Usuarios registrados.
- Información de las cuentas.
- Credenciales almacenadas.
- Tokens de actualización.
- Identificadores de tokens revocados.

BookService administra conjuntos de libros, notas y archivos adjuntos, junto con sus relaciones y propietarios.

### 4.3. Invariantes

Los invariantes son condiciones que deben mantenerse durante todo el funcionamiento del sistema.

Permiten establecer restricciones que no deben incumplirse después de ejecutar una operación.

Algunos ejemplos aplicados a Nootra son:

- Dos usuarios diferentes no pueden compartir el mismo nombre de usuario.
- Dos usuarios diferentes no pueden compartir el mismo correo electrónico.
- Una nota debe pertenecer a un libro existente.
- Un archivo adjunto debe estar relacionado con un libro existente.
- Un mensaje debe pertenecer a una conversación registrada.

Estas restricciones permiten mantener la consistencia del estado representado.

### 4.4. Precondiciones y postcondiciones

Cada operación formal establece dos elementos fundamentales:

**Precondiciones (PRE):**

Representan las condiciones que deben cumplirse antes de ejecutar una operación.

Por ejemplo, para iniciar sesión, el usuario debe existir, la contraseña debe coincidir con el hash almacenado y la cuenta debe estar activa.

**Postcondiciones (POST):**

Representan los resultados que deben cumplirse después de ejecutar una operación correctamente.

Por ejemplo, al iniciar sesión, se actualiza la fecha del último acceso y se generan los nuevos elementos de autenticación.

## 5. Notación utilizada

Durante la elaboración de las especificaciones se utilizaron los siguientes símbolos:

| Notación | Significado | Aplicación |
|---|---|---|
| Δ | Modificación del estado | Operaciones que agregan, eliminan o actualizan información |
| Ξ | Estado sin modificaciones | Operaciones de consulta |
| ? | Parámetro de entrada | Información recibida por una operación |
| ! | Parámetro de salida | Información devuelta por una operación |
| ' | Estado posterior | Representa los valores después de ejecutar una operación |
| ∈ | Pertenece a un conjunto | Comprueba la existencia de un elemento |
| ∉ | No pertenece a un conjunto | Comprueba que un elemento no exista |
| ∀ | Para todo | Establece condiciones sobre todos los elementos |
| ∃ | Existe | Comprueba la existencia de al menos un elemento |
| ∪ | Unión | Agrega elementos a un conjunto |
| ∩ | Intersección | Obtiene elementos comunes entre conjuntos |
| ℙ | Conjunto potencia | Representa un conjunto de subconjuntos |
| ⇸ | Función parcial | Relaciona elementos cuando existe una correspondencia |
| ⇒ | Implicación | Establece una condición lógica |

### 5.1. Modificación y consulta del estado

Las operaciones que modifican información utilizan:

```text
Δ ESTADO
```

Por ejemplo, registrar un usuario modifica el conjunto de cuentas almacenadas.

Las operaciones que únicamente consultan información utilizan:

```text
Ξ ESTADO
```

Por ejemplo, consultar una cuenta devuelve sus datos sin modificar el estado del servicio.

La notación prima permite distinguir entre los valores anteriores y posteriores a una operación:

```text
users
users'
```

Donde `users` representa el conjunto de usuarios antes de la operación y `users'` representa el conjunto resultante.

## 6. Especificación formal de AuthService

AuthService administra la autenticación, las cuentas de usuario y los mecanismos de seguridad de Nootra.

Para su modelado se definieron los conjuntos básicos correspondientes a usuarios, credenciales, información personal, tokens y fechas.

El esquema de estado `AUTH_STATE` contempla:

- Usuarios registrados.
- Información personal y académica.
- Hashes de contraseñas.
- Estado de activación y verificación.
- Tokens de actualización.
- Información de recuperación de contraseñas.
- Identificadores de tokens JWT revocados.

También se establecieron restricciones de unicidad para nombres de usuario y correos electrónicos.

### 6.1. Operaciones formalizadas

| N.º | Operación | Comportamiento especificado |
|---:|---|---|
| 1 | Register | Registra una cuenta y genera los elementos iniciales de autenticación. |
| 2 | Login | Verifica las credenciales y genera nuevos tokens. |
| 3 | RefreshToken | Renueva los tokens mediante un refresh token vigente. |
| 4 | GetAccount | Consulta la información de una cuenta. |
| 5 | Logout | Revoca el token de acceso y elimina el refresh token asociado. |
| 6 | ChangePassword | Actualiza la contraseña y revoca la sesión actual. |
| 7 | DeleteAccount | Elimina una cuenta después de verificar sus credenciales. |
| 8 | UpdateAccount | Actualiza los datos personales de una cuenta. |
| 9 | RequestPasswordReset | Solicita la recuperación de contraseña mediante correo electrónico. |
| 10 | ResetPassword | Restablece la contraseña mediante un token válido. |

### 6.2. Reglas principales identificadas

Durante la especificación se establecieron restricciones como:

- No permitir registros con nombres de usuario o correos electrónicos duplicados.
- Verificar las credenciales antes de autenticar una cuenta.
- Impedir la renovación de sesiones mediante tokens expirados.
- Permitir consultar únicamente cuentas existentes.
- Revocar los identificadores JWT correspondientes al cerrar sesión.
- Verificar la contraseña actual antes de permitir un cambio.
- Comprobar que la cuenta exista y esté activa antes de modificarla.
- Almacenar hashes de contraseñas en lugar de contraseñas originales.
- Utilizar tokens temporales para recuperar contraseñas.
- Eliminar los datos temporales de recuperación después de restablecer una contraseña.

Estas condiciones representan reglas fundamentales para proteger las cuentas y mantener la consistencia de la autenticación.

## 7. Especificación formal de MensajeService

MensajeService administra la comunicación entre usuarios mediante contactos, conversaciones y mensajes.

Para representar su comportamiento se definieron conjuntos básicos para usuarios, contactos, conversaciones y mensajes.

También se establecieron tipos enumerados para representar:

- Estados de las solicitudes de contacto.
- Tipos de conversación.
- Roles de los participantes.
- Tipos de mensaje.

Se definieron las estructuras `Contact`, `Conversation`, `Participant`, `Message` y `Receipt`, que representan las principales entidades del servicio.

El esquema de estado contempla las relaciones de contacto, conversaciones, participantes, mensajes, confirmaciones de entrega y lectura, así como los bloqueos entre usuarios.

### 7.1. Operaciones formalizadas

| N.º | Operación | Comportamiento especificado |
|---:|---|---|
| 1 | Enviar solicitud de contacto | Registra una solicitud entre dos usuarios. |
| 2 | Aceptar solicitud de contacto | Cambia el estado de una solicitud pendiente a aceptada. |
| 3 | Crear conversación directa | Crea una conversación privada entre usuarios con contacto aceptado. |
| 4 | Crear conversación grupal | Crea un grupo e incorpora participantes. |
| 5 | Enviar mensaje de texto | Registra un mensaje dentro de una conversación. |
| 6 | Consultar historial de mensajes | Recupera mensajes de una conversación con un límite de resultados. |
| 7 | Editar mensaje propio | Actualiza el contenido de un mensaje enviado por el usuario. |
| 8 | Eliminar mensaje propio | Realiza una eliminación lógica del mensaje. |
| 9 | Marcar mensaje como entregado | Actualiza la confirmación de entrega de un mensaje. |
| 10 | Marcar mensaje como leído | Actualiza las confirmaciones de entrega y lectura. |

### 7.2. Reglas principales identificadas

La especificación establece condiciones como:

- Un usuario no puede enviar una solicitud de contacto a sí mismo.
- No deben existir solicitudes pendientes o relaciones aceptadas duplicadas.
- Los usuarios bloqueados no pueden establecer nuevas relaciones de contacto.
- Las conversaciones directas requieren una relación de contacto aceptada.
- Las conversaciones grupales requieren participantes válidos.
- Los identificadores de conversaciones y mensajes deben ser únicos.
- Solo los participantes activos pueden enviar y consultar mensajes.
- El contenido de los mensajes debe respetar los límites establecidos.
- Solo el remitente puede editar o eliminar sus propios mensajes.
- Un mensaje leído también debe encontrarse marcado como entregado.

Estas restricciones permiten describir el comportamiento esperado de la comunicación y evitar operaciones no autorizadas.

## 8. Especificación formal de BookService

BookService administra los recursos académicos de los usuarios mediante libros, notas y archivos adjuntos.

Para modelar este servicio se definieron conjuntos básicos para usuarios, libros, notas, archivos adjuntos y cadenas de texto.

También se establecieron tipos auxiliares para clasificar los archivos y representar sus propiedades.

Las estructuras principales son:

- **Book:** representa un libro académico, con información como título, descripción, contenido, categoría, semestre, etiquetas y propietario.
- **Note:** representa una nota relacionada con un libro y un usuario.
- **Attachment:** representa un archivo adjunto, incluyendo su nombre, ubicación, tipo, tamaño y propietario.

El esquema de estado contempla los conjuntos de libros, notas y archivos adjuntos, además de las relaciones entre los recursos y sus respectivos propietarios.

### 8.1. Operaciones formalizadas

| N.º | Operación | Comportamiento especificado |
|---:|---|---|
| 1 | Crear libro | Registra un nuevo libro asociado a un usuario. |
| 2 | Actualizar libro | Modifica la información de un libro existente. |
| 3 | Consultar libros activos | Recupera los libros que no están archivados. |
| 4 | Crear nota | Registra una nota relacionada con un libro. |
| 5 | Crear archivo adjunto | Registra un archivo asociado a un libro y un usuario. |

### 8.2. Reglas principales identificadas

Entre las restricciones definidas se encuentran:

- Los identificadores de los recursos deben ser únicos.
- Cada libro debe tener un propietario.
- Las notas deben estar relacionadas con libros existentes.
- Los archivos adjuntos deben pertenecer a un usuario y estar relacionados con un libro.
- Las relaciones entre recursos deben conservar su consistencia.
- Los atributos de visibilidad, archivado y favorito deben representar estados válidos.
- Los archivos deben corresponder a los tipos y extensiones permitidos.

Estas condiciones permiten describir la organización y administración de los recursos académicos.

## 9. Especificación formal de IAService

IAService administra las conversaciones y los mensajes intercambiados entre los usuarios y el proveedor de inteligencia artificial.

Para su especificación se definieron conjuntos básicos para usuarios, conversaciones, mensajes, identificadores y contenido textual.

Las estructuras principales representan las conversaciones y los mensajes asociados, junto con información relacionada con su propietario, contenido y estado.

El esquema de estado contempla las conversaciones registradas y los mensajes asociados a cada conversación, manteniendo las relaciones correspondientes.

### 9.1. Operaciones formalizadas

| N.º | Operación | Comportamiento especificado |
|---:|---|---|
| 1 | Crear conversación | Registra una nueva conversación para un usuario. |
| 2 | Consultar conversaciones activas | Recupera las conversaciones que no están archivadas. |
| 3 | Actualizar conversación | Modifica la información de una conversación existente. |
| 4 | Enviar consulta a la inteligencia artificial y registrar respuesta | Procesa una consulta y registra la interacción correspondiente. |
| 5 | Actualizar mensaje | Modifica el contenido de un mensaje existente. |

### 9.2. Reglas principales identificadas

La especificación considera condiciones como:

- Las conversaciones deben contar con identificadores únicos.
- Cada conversación debe estar asociada a un usuario.
- Los mensajes deben pertenecer a una conversación existente.
- Las consultas deben realizarse sobre conversaciones válidas.
- Las modificaciones deben conservar la relación entre mensajes y conversaciones.
- Las operaciones de consulta no deben alterar el estado del sistema.
- Las interacciones con el proveedor de inteligencia artificial deben considerar el registro de los mensajes y sus resultados.

Estas condiciones permiten representar el funcionamiento esperado de las conversaciones y la administración de sus mensajes.

## 10. Ejemplo de especificación formal

A continuación se muestra un ejemplo representativo de la aplicación del método Z en AuthService.

La operación `Register` permite registrar un usuario nuevo, siempre que su correo electrónico y nombre de usuario no se encuentren registrados previamente.

```text
Register
    Δ AUTH_STATE

    username? : USERNAME
    email? : EMAIL
    password? : TEXT
    fullName? : TEXT

    id! : USER_ID
    accessToken! : ACCESS_TOKEN
    refreshToken! : TOKEN
    now? : DATETIME

PRE:
    ∀ id : dom users • users(id).username ≠ username?
    ∀ id : dom users • users(id).email ≠ email?
    id! ∉ dom users

POST:
    dom users' = dom users ∪ {id!}

    users'(id!).username = username?
    users'(id!).email = email?
    users'(id!).passwordHash = HashPassword(password?)
    users'(id!).fullName = fullName?

    users'(id!).isActive = TRUE
    users'(id!).createdAt = now?

    users'(id!).refreshToken = refreshToken!
    users'(id!).refreshTokenExpiryAt = now? + 7 días

    accessToken! = GenerateAccessToken(id!)

    revokedTokens' = revokedTokens
```

### Interpretación

**Estado:**

`Δ AUTH_STATE` indica que la operación modifica el estado de AuthService.

**Entradas:**

- `username?`: nombre de usuario.
- `email?`: correo electrónico.
- `password?`: contraseña.
- `fullName?`: nombre completo.
- `now?`: fecha y hora de registro.

**Salidas:**

- `id!`: identificador generado para el usuario.
- `accessToken!`: token de acceso generado.
- `refreshToken!`: token de actualización generado.

**Precondiciones:**

- El nombre de usuario no debe pertenecer a otra cuenta.
- El correo electrónico no debe estar registrado.
- El identificador generado no debe existir previamente.

**Postcondiciones:**

- Se agrega el usuario al conjunto de cuentas.
- Se almacenan sus datos principales.
- La contraseña se almacena mediante su hash.
- Se establece el estado inicial de la cuenta.
- Se generan los tokens de autenticación.
- Se establece la vigencia inicial del refresh token.
- No se modifican los identificadores de tokens revocados.

Este ejemplo muestra cómo una funcionalidad del sistema puede describirse mediante condiciones matemáticas que delimitan su comportamiento esperado.

## 11. Resultados de la unidad

Como resultado de la primera unidad se elaboraron 30 especificaciones formales distribuidas entre cuatro microservicios.

El trabajo permitió:

- Identificar los conjuntos básicos de cada servicio.
- Definir las estructuras que representan sus entidades principales.
- Establecer esquemas de estado para representar la información administrada.
- Identificar invariantes y restricciones de consistencia.
- Definir las precondiciones necesarias para ejecutar las operaciones.
- Establecer las postcondiciones que describen los resultados esperados.
- Diferenciar las operaciones que modifican el estado de aquellas que únicamente realizan consultas.
- Documentar el comportamiento esperado de funcionalidades críticas de Nootra.

Las especificaciones constituyen una referencia para las siguientes etapas de ingeniería de software, especialmente para la elaboración de especificaciones funcionales y casos de prueba de la Unidad 2.

## 12. Verificación y limitaciones

Las especificaciones elaboradas se revisaron documentalmente considerando los siguientes criterios:

| Criterio | Aspecto revisado |
|---|---|
| Precondiciones | Que se establezcan las condiciones necesarias para ejecutar cada operación. |
| Postcondiciones | Que se describan los resultados esperados después de la operación. |
| Estado del sistema | Que se identifiquen los datos que se conservan, modifican, agregan o eliminan. |
| Consistencia | Que los cambios descritos respeten las condiciones establecidas para cada operación. |
| Comportamiento esperado | Que la especificación represente claramente la función que debe realizar el servicio. |

La revisión documental permite evaluar la claridad y consistencia de las condiciones establecidas. Sin embargo, no representa una demostración matemática automatizada de los 30 esquemas.

Asimismo, las especificaciones se enfocan en un conjunto representativo de operaciones debido a la amplitud funcional de Nootra. Por ello, no todas las funcionalidades de los ocho servicios cuentan con una representación formal individual.

## 13. Relación con las siguientes unidades

La primera unidad establece las bases formales para las actividades posteriores del proyecto.

| Unidad | Relación con la Unidad 1 |
|---|---|
| Unidad 2: Ingeniería de software de sala limpia | Utiliza las condiciones y comportamientos definidos para construir especificaciones funcionales y casos de prueba. |
| Unidad 3: Ingeniería basada en componentes | Aprovecha la identificación de entidades, responsabilidades y operaciones para documentar los componentes del sistema. |
| Unidad 4: Reingeniería | Considera el comportamiento esperado de las funcionalidades al analizar la evolución de la arquitectura. |
| Unidad 5: Roadmap y responsabilidad profesional | Utiliza el conocimiento de las funcionalidades y restricciones del sistema como referencia para su evolución. |

## 14. Conclusión

La aplicación del lenguaje Z permitió representar formalmente un conjunto de funcionalidades fundamentales de Nootra mediante estructuras matemáticas, conjuntos, variables de estado, invariantes, precondiciones y postcondiciones.

La elaboración de las 30 operaciones proporcionó una descripción estructurada del comportamiento esperado de AuthService, MensajeService, BookService e IAService.

Este trabajo permitió establecer reglas y restricciones que sirven como referencia para el análisis y la verificación del sistema, reduciendo ambigüedades sobre las condiciones necesarias para ejecutar cada operación y los resultados que deben producirse.

De esta manera, la primera unidad establece una base formal para continuar con las siguientes actividades de ingeniería de software del proyecto integrador.