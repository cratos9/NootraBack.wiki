# Unidad 2: Ingeniería de software de sala limpia

## 1. Introducción

La segunda unidad del proyecto integrador aborda la ingeniería de software de sala limpia (*Cleanroom Software Engineering*), una metodología orientada a prevenir defectos durante el desarrollo mediante especificaciones precisas, refinamiento progresivo y verificación sistemática.

A diferencia de los enfoques tradicionales, que suelen depender de la ejecución del programa para encontrar y corregir errores, la metodología de sala limpia busca establecer primero el comportamiento esperado y comprobar que el diseño lo conserva antes de avanzar hacia su implementación.

En Nootra se seleccionó AuthService para aplicar este enfoque, debido a que es uno de los componentes más importantes de la plataforma: administra la autenticación, autorización y protección de las cuentas de usuario.

Un error en este servicio podría permitir accesos no autorizados, comprometer información personal o impedir que los usuarios accedan correctamente a sus cuentas.

El trabajo tomó como referencia las especificaciones formales Z desarrolladas durante la Unidad 1. A partir de ellas se construyeron las especificaciones funcionales de caja negra, se realizó el refinamiento mediante caja clara y se diseñaron veinte casos de prueba para comprobar el comportamiento de las operaciones seleccionadas.

## 2. Objetivo de la unidad

Establecer las especificaciones funcionales de las operaciones seleccionadas mediante los enfoques de caja negra y caja clara, dando como resultado casos de prueba que permitan verificar el cumplimiento de las condiciones y comportamientos definidos en la especificación formal.

## 3. Fundamentos de la ingeniería de sala limpia

La ingeniería de software de sala limpia es una metodología propuesta por Harlan Mills y sus colaboradores, cuyo propósito es prevenir defectos mediante disciplina matemática y verificación del diseño.

Su filosofía se resume en la idea de hacerlo bien a la primera: en lugar de depender exclusivamente de encontrar errores después de implementar el software, se busca impedir que los defectos se incorporen durante las etapas de especificación y diseño.

### 3.1. Principios fundamentales

La metodología contempla tres principios principales:

| Principio | Descripción | Aplicación en Nootra |
|---|---|---|
| Especificación formal | Describir el comportamiento del sistema mediante especificaciones precisas. | Se utilizaron los esquemas Z de AuthService desarrollados en la Unidad 1. |
| Verificación | Comprobar que el diseño cumple con su especificación mediante revisiones y demostraciones de correctitud. | Se compararon las reglas de caja negra con los procedimientos de caja clara. |
| Certificación estadística | Evaluar la fiabilidad del software mediante pruebas basadas en un perfil de uso representativo. | Se definió un perfil de uso inicial para AuthService y se establecieron las métricas de evaluación. |

### 3.2. Desarrollo por incrementos

La metodología propone construir el sistema mediante incrementos de funcionalidad.

Cada incremento debe pasar por un ciclo de trabajo:

```text
Especificar
    |
    v
Diseñar y refinar
    |
    v
Verificar
    |
    v
Certificar
    |
    v
Siguiente incremento
```

Este proceso permite revisar progresivamente el comportamiento del sistema y detectar inconsistencias antes de avanzar a etapas posteriores.

En Nootra, el trabajo se enfocó en un módulo completo de autenticación, tomando sus diez operaciones como unidades funcionales de análisis.

### 3.3. Sala limpia frente al desarrollo tradicional

| Desarrollo tradicional | Ingeniería de sala limpia |
|---|---|
| Se buscan defectos principalmente mediante pruebas posteriores a la implementación. | Se busca prevenir defectos desde la especificación y el diseño. |
| Se ejecuta el programa para encontrar errores y corregirlos. | Se verifica la correctitud del diseño antes de avanzar. |
| Se utilizan pruebas para comprobar módulos y funcionalidades. | Se utilizan especificaciones formales y pruebas estadísticas según el perfil de uso. |
| Se suele expresar la calidad como ausencia de errores conocidos. | Se busca estimar cuantitativamente la fiabilidad. |
| El equipo prueba y corrige durante el desarrollo. | El equipo verifica y aprueba cada nivel de refinamiento. |

La diferencia principal consiste en que la sala limpia no considera suficiente que el programa funcione en algunos escenarios. Busca establecer una relación demostrable entre el comportamiento especificado y el diseño desarrollado.

## 4. Selección de AuthService

Para aplicar la metodología se seleccionó AuthService por su importancia dentro de la arquitectura de Nootra.

Este microservicio administra las cuentas de usuario y proporciona los mecanismos necesarios para autenticar solicitudes dirigidas a los servicios protegidos.

Su implementación utiliza C# y ASP.NET Core 8, PostgreSQL, Entity Framework Core, JWT, BCrypt, Redis y mecanismos de cifrado AES-GCM.

Las diez operaciones seleccionadas fueron:

| N.º | Operación | Responsabilidad |
|---:|---|---|
| 1 | Register | Registrar una cuenta de usuario. |
| 2 | Login | Autenticar al usuario mediante sus credenciales. |
| 3 | RefreshToken | Renovar los tokens de autenticación. |
| 4 | GetAccount | Consultar la información de una cuenta. |
| 5 | Logout | Cerrar la sesión y revocar el token de acceso. |
| 6 | ChangePassword | Cambiar la contraseña de una cuenta. |
| 7 | DeleteAccount | Eliminar una cuenta de usuario. |
| 8 | UpdateAccount | Actualizar la información del perfil. |
| 9 | RequestPasswordReset | Solicitar la recuperación de contraseña. |
| 10 | ResetPassword | Restablecer la contraseña mediante un token de recuperación. |

La selección permite analizar operaciones de creación, consulta, actualización y eliminación, además de procesos relacionados con autenticación y seguridad.

## 5. Especificación funcional de caja negra

### 5.1. Definición

La caja negra describe el comportamiento externo de un componente sin considerar los detalles internos de su implementación.

Su propósito es establecer qué recibe el sistema, bajo qué condiciones debe procesar la solicitud y qué respuesta debe producir.

La especificación considera cuatro elementos:

1. **Estado:** situación actual del componente que puede influir en el resultado.
2. **Entradas o estímulos:** información proporcionada por el entorno.
3. **Salidas o respuestas:** resultados observables que produce el sistema.
4. **Reglas de transición:** condiciones que relacionan las entradas y el estado con las respuestas y el estado resultante.

Su representación general es:

```text
F(estado, entrada) → (salida, estado')
```

La función permite describir el comportamiento esperado sin depender de controladores, servicios, repositorios o tecnologías de almacenamiento.

### 5.2. Estados de AuthService

Para representar el comportamiento externo de AuthService se identificaron los siguientes estados:

| Estado | Descripción |
|---|---|
| Usuario no registrado | No existe una cuenta asociada con el identificador o correo proporcionado. |
| Usuario registrado | Existe una cuenta almacenada en el sistema. |
| Usuario activo | La cuenta existe y tiene habilitado el acceso. |
| Usuario autenticado | El usuario presentó credenciales válidas y cuenta con un token de acceso válido. |
| Token válido | El token cumple las condiciones de autenticidad, vigencia y no revocación. |
| Token inválido | El token es incorrecto, expiró o se encuentra revocado. |
| Recuperación solicitada | Se inició el procedimiento de recuperación de contraseña. |
| Cuenta eliminada | La cuenta dejó de existir en el sistema. |

Estos estados permiten describir las condiciones relevantes para las operaciones sin depender de la estructura interna de las clases o de la base de datos.

### 5.3. Entradas y salidas de las operaciones

Las entradas de AuthService corresponden principalmente a credenciales, identificadores, tokens y datos del perfil.

Las salidas incluyen respuestas exitosas, mensajes de validación y códigos de error HTTP.

| Operación | Entradas principales | Salidas esperadas |
|---|---|---|
| Register | Username, email, password y datos de perfil. | Cuenta creada, tokens de autenticación o error por datos duplicados o inválidos. |
| Login | Email y password. | Datos de usuario, access token, refresh token o error de autenticación. |
| RefreshToken | Refresh token vigente. | Nuevos tokens o error por token inválido o expirado. |
| GetAccount | Token de acceso e identificador de cuenta. | Información de la cuenta o error de autorización. |
| Logout | Token de acceso válido. | Confirmación de cierre de sesión o rechazo por token inválido. |
| ChangePassword | Contraseña actual, nueva contraseña y token de acceso. | Confirmación de cambio o error de validación. |
| DeleteAccount | Contraseña y token de acceso. | Confirmación de eliminación o error de autorización. |
| UpdateAccount | Token de acceso y nuevos datos del perfil. | Confirmación de actualización o error por datos duplicados. |
| RequestPasswordReset | Correo electrónico. | Mensaje genérico de confirmación de solicitud. |
| ResetPassword | Correo, token de recuperación y nueva contraseña. | Confirmación de restablecimiento o error por token inválido o expirado. |

### 5.4. Reglas funcionales

Las reglas funcionales establecen cómo debe responder AuthService ante diferentes combinaciones de estados y entradas.

Entre las principales condiciones se encuentran:

- Un registro no debe aceptar nombres de usuario o correos electrónicos duplicados.
- El inicio de sesión requiere una cuenta existente, activa y una contraseña correcta.
- La renovación de tokens requiere un refresh token asociado a una cuenta activa y que no haya expirado.
- La consulta de cuenta requiere autenticación válida.
- Un token revocado no debe permitir el acceso a recursos protegidos.
- El cambio de contraseña requiere comprobar la contraseña actual.
- La eliminación de cuenta requiere verificar las credenciales correspondientes.
- La actualización de perfil debe respetar las restricciones de unicidad.
- La solicitud de recuperación debe evitar revelar públicamente si un correo electrónico está registrado.
- El restablecimiento requiere un token válido y una contraseña que cumpla las reglas establecidas.

Estas reglas se derivan del comportamiento definido para las operaciones en la Unidad 1.

## 6. Especificación funcional de caja clara

### 6.1. Definición

La caja clara representa el refinamiento de la especificación funcional mediante la descripción de los elementos internos que permiten cumplir el comportamiento definido en la caja negra.

A diferencia de la caja negra, que describe qué debe hacer el componente, la caja clara explica cómo se organiza internamente para producir las respuestas esperadas.

En AuthService, el refinamiento considera los controladores, servicios, validaciones, acceso a datos, mecanismos de seguridad y servicios externos.

### 6.2. Componentes internos

| Componente | Responsabilidad |
|---|---|
| Controllers | Recibir las solicitudes HTTP, procesar los parámetros de entrada y devolver las respuestas correspondientes. |
| Services | Ejecutar la lógica de negocio de cada operación de autenticación y administración de cuentas. |
| Validators | Comprobar que los datos recibidos cumplan las reglas y condiciones establecidas. |
| Entity Framework Core | Administrar las operaciones de acceso y modificación de los datos persistidos. |
| PostgreSQL | Almacenar las cuentas de usuario, credenciales protegidas, información de perfil y datos asociados. |
| BCrypt | Generar y verificar los hashes de las contraseñas. |
| JWT | Generar y validar los tokens de acceso utilizados para autenticar las solicitudes. |
| Redis | Almacenar los identificadores de tokens revocados para impedir su reutilización. |
| AES-GCM | Proteger determinados datos personales mediante cifrado. |
| SMTP | Permitir el envío de mensajes electrónicos para el proceso de recuperación de contraseña. |

### 6.3. Flujo general de procesamiento

El flujo interno de una operación de AuthService puede representarse de la siguiente manera:

```text
Cliente
   |
   v
Controller
   |
   v
Validación de entrada
   |
   v
Service
   |
   +---------------------+
   |                     |
   v                     v
PostgreSQL          Seguridad
   |                (JWT, BCrypt,
   |                 Redis, AES-GCM)
   |                     |
   +----------+----------+
              |
              v
       Resultado de la
          operación
              |
              v
          Controller
              |
              v
           Cliente
```

El flujo representa la organización lógica general del servicio. No todas las operaciones requieren utilizar cada componente.

### 6.4. Refinamiento de las operaciones

El refinamiento describe los pasos internos necesarios para cumplir el comportamiento establecido en la caja negra.

#### 6.4.1. Register

**Entradas:** nombre de usuario, correo electrónico, contraseña y datos de perfil.

**Proceso interno:**

1. El controlador recibe la solicitud de registro.
2. Se validan los datos proporcionados.
3. Se comprueba que el nombre de usuario y el correo electrónico no estén registrados.
4. Se genera el hash de la contraseña mediante BCrypt.
5. Se construye el registro de usuario con los valores iniciales establecidos.
6. Se almacena la cuenta en PostgreSQL.
7. Se generan el access token y el refresh token.
8. Se devuelve la información de la cuenta y los tokens al cliente.

**Resultado:** una cuenta registrada y preparada para utilizar los servicios protegidos.

#### 6.4.2. Login

**Entradas:** correo electrónico y contraseña.

**Proceso interno:**

1. El controlador recibe las credenciales.
2. Se busca la cuenta correspondiente al correo electrónico.
3. Se verifica la contraseña mediante BCrypt.
4. Se comprueba que la cuenta esté activa.
5. Si las validaciones son satisfactorias, se actualiza la fecha del último inicio de sesión.
6. Se genera un access token y un refresh token.
7. Se devuelve la información de autenticación al cliente.

**Resultado:** el usuario obtiene los tokens necesarios para acceder a los recursos protegidos.

#### 6.4.3. RefreshToken

**Entrada:** refresh token.

**Proceso interno:**

1. Se recibe el refresh token proporcionado por el cliente.
2. Se identifica la cuenta asociada.
3. Se comprueba que el token coincida con el almacenado.
4. Se verifica que la cuenta esté activa y que el token no haya expirado.
5. Se genera un nuevo access token.
6. Se genera y almacena un nuevo refresh token.
7. Se devuelve la nueva información de autenticación.

**Resultado:** el usuario obtiene una nueva pareja de tokens sin necesidad de proporcionar nuevamente sus credenciales.

#### 6.4.4. GetAccount

**Entradas:** identificador de cuenta y token de acceso.

**Proceso interno:**

1. El middleware de autenticación recibe y valida el token JWT.
2. Se comprueba que el token no esté revocado.
3. El controlador obtiene el identificador de la cuenta solicitada.
4. Se consulta la información correspondiente en PostgreSQL.
5. Se comprueba que la cuenta exista.
6. Se devuelve la información disponible.

**Resultado:** el usuario autenticado puede consultar los datos de su cuenta sin modificar su estado.

#### 6.4.5. Logout

**Entrada:** token de acceso.

**Proceso interno:**

1. El middleware valida el token recibido.
2. Se obtiene el identificador único del token (JTI).
3. Se comprueba que el token no haya sido revocado previamente.
4. Se agrega el JTI a la lista de tokens revocados almacenada en Redis.
5. Si existe una cuenta asociada, se limpia el refresh token y su fecha de expiración.
6. Se devuelve la confirmación de cierre de sesión.

**Resultado:** el token utilizado deja de ser aceptado por el sistema y se invalida el refresh token asociado cuando corresponde.

#### 6.4.6. ChangePassword

**Entradas:** contraseña actual, contraseña nueva y token de acceso.

**Proceso interno:**

1. Se recibe la solicitud de cambio de contraseña.
2. Se valida el token de acceso.
3. Se identifica la cuenta correspondiente.
4. Se verifica que la cuenta esté activa.
5. Se comprueba la contraseña actual mediante BCrypt.
6. Se valida que la nueva contraseña cumpla los requisitos establecidos.
7. Se comprueba que la nueva contraseña sea diferente de la anterior.
8. Se genera el nuevo hash mediante BCrypt.
9. Se actualiza la contraseña almacenada.
10. Se eliminan los datos del refresh token.
11. Se agrega el JTI del token actual a la lista de revocación en Redis.
12. Se devuelve la confirmación del cambio.

**Resultado:** la contraseña queda actualizada y la sesión utilizada para realizar la operación queda invalidada.

#### 6.4.7. DeleteAccount

**Entradas:** contraseña y token de acceso.

**Proceso interno:**

1. Se recibe la solicitud de eliminación.
2. Se valida el token de acceso.
3. Se identifica la cuenta correspondiente.
4. Se comprueba que la cuenta exista.
5. Se verifica la contraseña proporcionada mediante BCrypt.
6. Se obtiene el JTI del token actual.
7. Se registra el identificador en la lista de tokens revocados.
8. Se eliminan los datos de la cuenta conforme a la operación definida.
9. Se devuelve la confirmación de eliminación.

**Resultado:** la cuenta deja de estar disponible para autenticación y la sesión utilizada queda invalidada.

#### 6.4.8. UpdateAccount

**Entradas:** token de acceso y nuevos datos de perfil.

**Proceso interno:**

1. Se recibe la solicitud de actualización.
2. Se valida el token de acceso.
3. Se identifica la cuenta correspondiente.
4. Se comprueba que la cuenta exista y esté activa.
5. Se validan los datos proporcionados.
6. Se comprueba que el nuevo nombre de usuario no esté asociado a otra cuenta, cuando se modifica.
7. Se actualizan los campos correspondientes.
8. Se persisten los cambios en PostgreSQL.
9. Se devuelve la información actualizada.

**Resultado:** los datos del perfil quedan actualizados sin modificar la información de otros usuarios.

#### 6.4.9. RequestPasswordReset

**Entrada:** correo electrónico.

**Proceso interno:**

1. Se recibe la solicitud de recuperación.
2. Se busca la cuenta asociada al correo electrónico.
3. Si la cuenta existe y está activa, se genera un token de recuperación.
4. Se genera el hash del token para su almacenamiento.
5. Se establece la fecha de expiración.
6. Se envía el mensaje de recuperación mediante SMTP.
7. Si el envío se realiza correctamente, se almacena la información de recuperación.
8. Si el envío falla, se limpian los datos de recuperación correspondientes.
9. Se devuelve un mensaje genérico al cliente.

**Resultado:** el usuario recibe instrucciones para recuperar su contraseña cuando existe una cuenta activa y el envío se completa, sin revelar públicamente si el correo está registrado.

#### 6.4.10. ResetPassword

**Entradas:** correo electrónico, token de recuperación y contraseña nueva.

**Proceso interno:**

1. Se recibe la solicitud de restablecimiento.
2. Se identifica la cuenta asociada al correo electrónico.
3. Se comprueba que la cuenta exista y esté activa.
4. Se verifica que exista un token de recuperación almacenado.
5. Se comprueba que el token no haya expirado.
6. Se calcula el hash del token recibido y se compara con el almacenado.
7. Se valida que la contraseña nueva cumpla los requisitos de seguridad.
8. Se genera el nuevo hash de contraseña mediante BCrypt.
9. Se actualiza la contraseña almacenada.
10. Se limpian el token de recuperación, su expiración y los datos del refresh token.
11. Se devuelve la confirmación del restablecimiento.

**Resultado:** la contraseña queda actualizada y el mecanismo de recuperación utilizado deja de estar disponible.

## 7. Verificación del refinamiento

El refinamiento permite pasar de una descripción externa del comportamiento a una descripción interna de los procedimientos que producen ese comportamiento.

Sin embargo, no basta con que la caja clara parezca correcta: debe verificarse que conserve las condiciones y respuestas definidas en la caja negra.

Para ello se establecieron cuatro criterios de correctitud.

### 7.1. Criterios T1–T4

| Criterio | Nombre | Descripción |
|---|---|---|
| T1 | Conservación del comportamiento | La caja clara debe producir las mismas respuestas definidas en la caja negra ante las mismas entradas y condiciones. |
| T2 | Validez de las condiciones | Cada condición de decisión debe distinguir correctamente los escenarios válidos e inválidos. |
| T3 | Completitud | Todas las combinaciones relevantes de entradas y estados deben tener una respuesta definida. |
| T4 | Terminación | Cada operación debe alcanzar una respuesta definida sin permanecer en un proceso indefinido. |

### 7.2. Aplicación de T1: conservación del comportamiento

Se compara el resultado de cada operación descrita en caja clara con las reglas funcionales definidas para caja negra.

Por ejemplo, si la caja negra establece que un inicio de sesión con contraseña incorrecta debe ser rechazado, la caja clara debe conservar ese resultado después de ejecutar sus validaciones internas.

No sería correcto que la caja clara generara tokens cuando las credenciales no coinciden.

### 7.3. Aplicación de T2: validez de las condiciones

Se revisan las condiciones de decisión para comprobar que permitan distinguir los escenarios válidos e inválidos.

En AuthService se consideran, entre otras:

- Credenciales correctas e incorrectas.
- Cuentas existentes e inexistentes.
- Cuentas activas e inactivas.
- Tokens vigentes, expirados y revocados.
- Contraseñas nuevas que cumplen o incumplen los requisitos.
- Datos de perfil únicos y duplicados.

Una condición no debe ser siempre verdadera ni siempre falsa para los escenarios que debe controlar.

### 7.4. Aplicación de T3: completitud

Se revisa que las combinaciones relevantes de entradas y estados tengan una respuesta definida.

Por ejemplo, una operación de autenticación debe contemplar tanto el escenario de credenciales válidas como los escenarios de usuario inexistente, contraseña incorrecta y cuenta no habilitada.

No deben existir combinaciones relevantes para las cuales el diseño no especifique qué debe suceder.

### 7.5. Aplicación de T4: terminación

Se revisa que cada operación concluya mediante una respuesta definida.

En AuthService, las operaciones analizadas deben finalizar con una respuesta HTTP correspondiente al resultado de la solicitud o con un error controlado.

No deben permanecer en ciclos indefinidos ni continuar ejecutándose sin alcanzar un resultado.

### 7.6. Resultado de la revisión

| Criterio | Aplicación en AuthService |
|---|---|
| T1 | Se comparan las respuestas de la caja clara con las reglas RF-01 a RF-10. |
| T2 | Se revisan las validaciones de credenciales, tokens, contraseñas, cuentas y datos duplicados. |
| T3 | Se consideran escenarios exitosos, errores de autenticación, datos inexistentes y tokens inválidos. |
| T4 | Se revisa que las operaciones concluyan mediante una respuesta HTTP o un error controlado. |

La revisión establece una base para comprobar la correspondencia entre las especificaciones funcionales y el refinamiento interno.

## 8. Diseño de casos de prueba

### 8.1. Objetivo

A partir de las reglas funcionales se diseñaron veinte casos de prueba, dos por cada operación de AuthService.

Para cada operación se contempla:

- Un escenario válido, donde se cumplen las condiciones necesarias.
- Un escenario inválido, donde alguna condición necesaria no se cumple.

El objetivo es comprobar tanto el comportamiento esperado como el rechazo de solicitudes que no cumplen las condiciones establecidas.

Los casos se ejecutaron mediante solicitudes HTTP utilizando Swagger y las herramientas de prueba disponibles para el servicio.

### 8.2. Casos de prueba de Register

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-01 | Registro válido | Username, email y contraseña que no estén registrados. | HTTP 200 y creación de la cuenta con sus respectivos tokens. |
| CP-02 | Registro con correo duplicado | Utilizar un correo electrónico previamente registrado. | HTTP 409 y rechazo del registro. |

### 8.3. Casos de prueba de Login

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-03 | Inicio de sesión válido | Correo y contraseña correctos de una cuenta activa. | HTTP 200 y generación de access token y refresh token. |
| CP-04 | Contraseña incorrecta | Correo existente y contraseña incorrecta. | HTTP 401 y rechazo de autenticación. |

### 8.4. Casos de prueba de RefreshToken

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-05 | Renovación válida | Refresh token vigente y asociado a una cuenta activa. | HTTP 200 y generación de nuevos tokens. |
| CP-06 | Renovación inválida | Refresh token incorrecto o expirado. | HTTP 401 y rechazo de la renovación. |

### 8.5. Casos de prueba de GetAccount

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-07 | Consulta autorizada | Solicitud con token de acceso válido. | HTTP 200 y devolución de los datos de la cuenta. |
| CP-08 | Consulta sin autorización | Solicitud sin un token de acceso válido. | HTTP 401 y rechazo de la solicitud. |

### 8.6. Casos de prueba de Logout

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-09 | Cierre de sesión válido | Token de acceso válido y no revocado. | HTTP 200 y confirmación del cierre de sesión. |
| CP-10 | Cierre de sesión con token revocado | Reutilizar un token que ya fue revocado. | HTTP 401 y rechazo de la solicitud. |

### 8.7. Casos de prueba de ChangePassword

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-11 | Cambio de contraseña válido | Contraseña actual correcta y nueva contraseña diferente. | HTTP 200 y actualización de la contraseña. |
| CP-12 | Contraseña actual incorrecta | Proporcionar una contraseña actual que no coincida con la almacenada. | HTTP 401 y rechazo del cambio. |

### 8.8. Casos de prueba de DeleteAccount

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-13 | Eliminación válida | Cuenta activa y contraseña correcta. | HTTP 200 y eliminación de la cuenta. |
| CP-14 | Contraseña incorrecta | Cuenta existente y contraseña incorrecta. | HTTP 401 y rechazo de la eliminación. |

### 8.9. Casos de prueba de UpdateAccount

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-15 | Actualización válida | Enviar nuevos datos de perfil que cumplan las validaciones. | HTTP 200 y actualización de los campos correspondientes. |
| CP-16 | Username duplicado | Enviar un nombre de usuario que ya esté asociado a otra cuenta. | HTTP 409 y rechazo de la actualización. |

### 8.10. Casos de prueba de RequestPasswordReset

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-17 | Solicitud con correo existente | Enviar el correo de una cuenta activa. | HTTP 200, mensaje genérico y envío de las instrucciones de recuperación. |
| CP-18 | Solicitud con correo inexistente | Enviar una dirección de correo no registrada. | HTTP 200 y el mismo mensaje genérico, sin revelar la existencia de la cuenta. |

### 8.11. Casos de prueba de ResetPassword

| Código | Escenario | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-19 | Restablecimiento válido | Token de recuperación vigente, correo coincidente y contraseña fuerte. | HTTP 200 y actualización de la contraseña. |
| CP-20 | Token de recuperación inválido | Utilizar un token incorrecto o expirado. | HTTP 400 y rechazo del restablecimiento. |

## 9. Ejecución y resultados de las pruebas

### 9.1. Herramientas utilizadas

Los casos de prueba se ejecutaron mediante solicitudes HTTP contra la API de AuthService.

Se utilizaron:

- Swagger para consultar y ejecutar las operaciones expuestas por el servicio.
- Solicitudes HTTP para proporcionar entradas y comprobar las respuestas.
- PostgreSQL como almacenamiento persistente de las cuentas.
- Redis para comprobar los mecanismos relacionados con la revocación de tokens.

La revisión se enfocó en comparar el resultado obtenido con el resultado esperado para cada escenario.

### 9.2. Resultados obtenidos

| ID | Operación | Escenario evaluado | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| CP-01 | Registrar usuario | Registro con datos válidos. | HTTP 200 | HTTP 200 |
| CP-02 | Registrar usuario | Registro con correo duplicado. | HTTP 409 | HTTP 409 |
| CP-03 | Iniciar sesión | Inicio de sesión con credenciales correctas. | HTTP 200 | HTTP 200 |
| CP-04 | Iniciar sesión | Inicio de sesión con credenciales incorrectas. | HTTP 401 | HTTP 401 |
| CP-05 | Renovar token | Renovación con refresh token válido. | HTTP 200 | HTTP 200 |
| CP-06 | Renovar token | Renovación con refresh token inválido o expirado. | HTTP 401 | HTTP 401 |
| CP-07 | Consultar cuenta | Consulta con autenticación válida. | HTTP 200 | HTTP 200 |
| CP-08 | Consultar cuenta | Consulta sin autenticación válida. | HTTP 401 | HTTP 401 |
| CP-09 | Cerrar sesión | Cierre de sesión con token válido. | HTTP 200 | HTTP 200 |
| CP-10 | Cerrar sesión | Uso posterior de un token revocado o inválido. | HTTP 401 | HTTP 401 |
| CP-11 | Cambiar contraseña | Cambio con contraseña actual correcta. | HTTP 200 | HTTP 200 |
| CP-12 | Cambiar contraseña | Cambio con contraseña actual incorrecta. | HTTP 401 | HTTP 401 |
| CP-13 | Eliminar cuenta | Eliminación con credenciales válidas. | HTTP 200 | HTTP 200 |
| CP-14 | Eliminar cuenta | Eliminación con contraseña incorrecta. | HTTP 401 | HTTP 401 |
| CP-15 | Actualizar cuenta | Actualización con datos válidos. | HTTP 200 | HTTP 200 |
| CP-16 | Actualizar cuenta | Actualización con nombre de usuario duplicado. | HTTP 409 | HTTP 409 |
| CP-17 | Solicitar recuperación | Solicitud con correo registrado. | HTTP 200 y envío del correo. | HTTP 200 y correo recibido. |
| CP-18 | Solicitar recuperación | Solicitud con correo no registrado. | HTTP 200 con respuesta genérica. | HTTP 200 con respuesta genérica. |
| CP-19 | Restablecer contraseña | Restablecimiento con enlace válido. | HTTP 200 | HTTP 200 |
| CP-20 | Restablecer contraseña | Restablecimiento con enlace inválido o expirado. | HTTP 400 | HTTP 400 |

### 9.3. Interpretación de los resultados

Los resultados muestran que las respuestas obtenidas coincidieron con las respuestas esperadas para los veinte escenarios ejecutados.

Se comprobaron tanto operaciones exitosas como situaciones en las que el servicio debe rechazar una solicitud.

También se realizó una comprobación adicional después de eliminar una cuenta: se intentó iniciar sesión nuevamente utilizando sus credenciales.

La API respondió con HTTP 401, lo que permitió comprobar que la cuenta eliminada ya no podía utilizarse para autenticarse.

La coincidencia de los resultados permitió validar funcionalmente los escenarios seleccionados.

## 10. Certificación estadística y perfil de uso

### 10.1. Definición

La certificación estadística es una etapa de la metodología de sala limpia que busca estimar la fiabilidad del software mediante pruebas representativas del uso esperado.

A diferencia de las pruebas funcionales, que verifican escenarios específicos, las pruebas estadísticas utilizan un perfil de uso para determinar con qué frecuencia se espera que ocurran las diferentes operaciones.

El perfil de uso representa una distribución de probabilidades de los estímulos que recibirá el sistema durante su operación.

### 10.2. Perfil de uso propuesto para AuthService

Para AuthService se estableció un perfil inicial de uso hipotético, considerando que las operaciones de inicio de sesión, renovación de tokens y consulta de cuenta representan actividades frecuentes.

| Operación | Probabilidad estimada |
|---|---:|
| Register | 0.05 |
| Login | 0.30 |
| RefreshToken | 0.20 |
| GetAccount | 0.15 |
| Logout | 0.08 |
| ChangePassword | 0.05 |
| DeleteAccount | 0.01 |
| UpdateAccount | 0.08 |
| RequestPasswordReset | 0.04 |
| ResetPassword | 0.04 |
| **Total** | **1.00** |

Estas probabilidades representan una distribución hipotética basada en el uso esperado de un servicio de autenticación.

No corresponden a mediciones obtenidas de usuarios reales de Nootra.

### 10.3. Construcción de un generador de casos

De acuerdo con el enfoque de sala limpia, el proceso para generar pruebas estadísticas contempla tres pasos:

1. **Identificar operaciones:** enumerar los estímulos que el sistema puede recibir.
2. **Estimar probabilidades:** asignar una frecuencia esperada a cada operación utilizando registros, encuestas o juicio de expertos.
3. **Crear el generador de casos:** construir un muestreador aleatorio que seleccione operaciones y entradas de acuerdo con el perfil de uso.

El generador permitiría producir conjuntos de solicitudes que representen de manera aproximada el comportamiento esperado de los usuarios.

### 10.4. Métricas de fiabilidad

La metodología contempla dos métricas principales:

**Fiabilidad**

Representa la probabilidad estimada de que el sistema produzca una respuesta correcta ante una ejecución.

\[
R = 1 - \frac{F}{N}
\]

Donde:

- `R`: fiabilidad estimada.
- `F`: número de fallos detectados.
- `N`: número total de casos ejecutados.

**Tiempo medio entre fallos (MTBF)**

Representa el tiempo promedio de operación entre dos fallos.

\[
MTBF = \frac{T}{F}
\]

Donde:

- `T`: tiempo total de operación durante las pruebas.
- `F`: número de fallos detectados.

### 10.5. Alcance de la certificación en Nootra

Aunque se definió un perfil de uso y se documentaron las métricas correspondientes, no se realizó una campaña estadística de ejecuciones aleatorias sobre AuthService.

El documento establece cómo se calcularía la fiabilidad, pero no presenta mediciones reales de MTBF ni una certificación estadística con un nivel de confianza.

Por lo tanto, los veinte casos ejecutados deben interpretarse como una verificación funcional de escenarios seleccionados y no como una certificación estadística completa de sala limpia.

## 11. Resultados de la unidad

Como resultado de la segunda unidad se desarrollaron las siguientes actividades:

- Selección de AuthService como componente de evaluación.
- Identificación de diez operaciones principales.
- Construcción de especificaciones funcionales de caja negra.
- Identificación de estados, entradas, salidas y reglas de transición.
- Refinamiento de las operaciones mediante caja clara.
- Identificación de los componentes internos responsables del procesamiento.
- Definición de los criterios T1, T2, T3 y T4 para verificar el refinamiento.
- Diseño de veinte casos de prueba, dos por cada operación.
- Ejecución de los veinte casos mediante solicitudes HTTP.
- Comparación entre los resultados esperados y obtenidos.
- Definición de un perfil de uso inicial y de las métricas de fiabilidad.

Los veinte casos ejecutados obtuvieron las respuestas HTTP esperadas.

Este resultado permitió comprobar el comportamiento funcional de las operaciones seleccionadas y establecer una referencia para la revisión de la implementación.

## 12. Limitaciones

La aplicación de la metodología en Nootra se enfocó en AuthService y en diez de sus operaciones principales.

Por lo tanto, los resultados no representan una verificación formal de todas las funcionalidades de los ocho microservicios.

También deben considerarse las siguientes limitaciones:

- La caja clara se documentó mediante refinamientos y descripción de responsabilidades internas.
- Los criterios T1–T4 se utilizaron como referencia para revisar la correspondencia entre las especificaciones y el diseño.
- Los veinte casos de prueba se ejecutaron mediante solicitudes HTTP; no constituyen una suite automatizada de pruebas.
- No se realizó una campaña de pruebas estadísticas aleatorias basada en el perfil de uso.
- No se calcularon valores reales de fiabilidad ni MTBF.
- Los resultados obtenidos corresponden a los escenarios funcionales ejecutados y no demuestran ausencia total de defectos.

Estas limitaciones permiten distinguir entre las actividades efectivamente realizadas y las etapas que podrían incorporarse en una evolución posterior del proceso de calidad.

## 13. Relación con las demás unidades

La Unidad 2 utiliza las especificaciones formales de la Unidad 1 y proporciona una referencia para las siguientes actividades del proyecto.

| Unidad | Relación |
|---|---|
| Unidad 1: Especificación formal | Proporciona las precondiciones, postcondiciones y estados utilizados para construir las especificaciones funcionales. |
| Unidad 2: Ingeniería de sala limpia | Define el comportamiento externo e interno de AuthService y genera casos de prueba para comprobarlo. |
| Unidad 3: Ingeniería basada en componentes | Utiliza las responsabilidades, interfaces y contratos identificados para documentar la arquitectura modular. |
| Unidad 4: Reingeniería | Los casos de prueba funcionales sirven como referencia para comprobar las operaciones de la nueva implementación de autenticación. |
| Unidad 5: Evolución y responsabilidad profesional | La verificación y la calidad del software se consideran actividades que deben mantenerse durante su operación y evolución. |

## 14. Conclusión

La aplicación de los principios de ingeniería de software de sala limpia permitió establecer una descripción estructurada del comportamiento de AuthService mediante los enfoques de caja negra y caja clara.

A partir de las especificaciones formales de la Unidad 1 se identificaron los estados, entradas, salidas y reglas funcionales de diez operaciones. Posteriormente, se describieron los procedimientos internos necesarios para cumplir con esos comportamientos.

La definición de los criterios T1–T4 permitió establecer una referencia para revisar la conservación del comportamiento, la validez de las condiciones, la completitud y la terminación de las operaciones.

Finalmente, se diseñaron y ejecutaron veinte casos de prueba mediante solicitudes HTTP. Los resultados obtenidos coincidieron con los resultados esperados en todos los escenarios documentados.

Aunque no se realizó una certificación estadística completa, se estableció un perfil de uso hipotético y se documentaron las métricas necesarias para una evaluación futura de fiabilidad.

De esta manera, la segunda unidad permitió relacionar la especificación formal con la verificación funcional del backend y establecer una base para continuar con el análisis de componentes y arquitectura de Nootra.