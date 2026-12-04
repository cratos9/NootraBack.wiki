# Seguridad y protección de la información

## 1. Introducción

La seguridad es un aspecto transversal en Nootra debido a que la plataforma administra cuentas de usuario, información académica, conversaciones, archivos y datos personales.

El backend incorpora distintos mecanismos de protección para controlar el acceso a los recursos, proteger información sensible y administrar las sesiones de los usuarios.

La implementación de estos mecanismos depende de las responsabilidades de cada microservicio. Por lo tanto, no todas las medidas se aplican de manera uniforme en los ocho servicios.

Los principales mecanismos utilizados son:

- JSON Web Tokens (JWT) para autenticación.
- BCrypt para el almacenamiento seguro de contraseñas.
- AES-GCM para cifrar determinados datos de perfil.
- Fernet para cifrar determinados campos de libros y notas.
- Redis para mecanismos de revocación de tokens.
- Validación de propiedad de recursos para aislar la información de cada usuario.
- Autenticación y autorización en las conexiones de mensajería en tiempo real.

## 2. Autenticación mediante JWT

Nootra utiliza JSON Web Tokens (JWT) como mecanismo para representar la identidad de un usuario autenticado y permitir el acceso a los endpoints protegidos.

AuthService es responsable de emitir los tokens. Los demás servicios que requieren autenticación verifican los tokens recibidos antes de permitir el acceso a sus recursos.

Las solicitudes protegidas utilizan el siguiente encabezado HTTP:

```http
Authorization: Bearer {token}
```

### 2.1 Emisión de tokens

AuthService genera tokens JWT firmados mediante HMAC-SHA256.

Los tokens incluyen información relacionada con la identidad del usuario y la sesión:

| Claim | Descripción |
|---|---|
| `sub` | Identificador único del usuario |
| `unique_name` | Nombre de usuario |
| `email` | Correo electrónico |
| `jti` | Identificador único del token |

La configuración del token contempla:

- Emisor (`Issuer`).
- Audiencia (`Audience`).
- Clave de firma.
- Tiempo de expiración.

La duración predeterminada del token de acceso es de 60 minutos. El servicio también implementa tokens de renovación con una duración de siete días y rotación durante el proceso de renovación.

### 2.2 Validación de tokens

Los servicios que reciben solicitudes protegidas validan el JWT de acuerdo con su configuración.

Entre las comprobaciones utilizadas se encuentran:

- Verificación de la firma.
- Validación del algoritmo permitido.
- Comprobación del emisor.
- Comprobación de la audiencia.
- Validación de la expiración cuando corresponde.
- Obtención y validación del identificador del usuario.

Los servicios Python que utilizan `get_current_user` obtienen la identidad a partir del claim `sub`, que debe representar un UUID válido.

Los servicios que consumen JWT no necesitan emitir sus propios tokens. La emisión y renovación corresponden a AuthService.

## 3. Protección de contraseñas

AuthService utiliza BCrypt para generar hashes de las contraseñas de los usuarios.

Las contraseñas no se almacenan directamente como texto plano. En su lugar, se conserva el resultado del proceso de hashing para permitir su verificación durante el inicio de sesión.

El servicio aplica reglas de validación para las contraseñas durante el registro y los cambios de contraseña.

También implementa mecanismos de recuperación mediante correo electrónico:

1. El usuario solicita recuperar su contraseña.
2. AuthService genera un token aleatorio.
3. El token se transforma y almacena mediante un hash SHA-256.
4. El servicio envía el enlace de recuperación mediante SMTP.
5. El usuario utiliza el token para establecer una nueva contraseña.
6. El servicio verifica el token y su vigencia antes de aceptar la operación.

El tiempo de expiración predeterminado del token de recuperación es de 15 minutos.

La respuesta de solicitud de recuperación evita revelar si una cuenta existe o no.

## 4. Cifrado de información

Nootra utiliza mecanismos de cifrado para proteger determinados datos almacenados en sus bases de datos.

El cifrado se implementa de acuerdo con la información administrada por cada servicio.

### 4.1 AES-GCM en AuthService

AuthService utiliza AES-GCM para proteger determinados campos de información personal del usuario.

Los campos cifrados incluyen:

- Nombre completo.
- Biografía.
- Número telefónico.
- País.
- Ciudad.
- Institución educativa.
- Carrera.
- Matrícula o identificador estudiantil.

Los campos utilizados para identificar y autenticar al usuario, como el correo electrónico y el nombre de usuario, no forman parte de esta lista de campos cifrados.

La clave de cifrado se administra mediante la configuración segura del servicio.

### 4.2 Fernet en BookService

BookService utiliza Fernet para cifrar información relacionada con los recursos académicos.

Los campos protegidos incluyen:

- Título del libro.
- Descripción.
- Contenido.
- Categoría.
- Semestre.
- Etiquetas.
- Título de las notas.
- Contenido de las notas.

La clave de cifrado se obtiene de la configuración del servicio y no debe incorporarse directamente al código fuente.

## 5. Administración de sesiones y revocación

AuthService utiliza Redis para administrar mecanismos de revocación de tokens.

Cuando un usuario cierra sesión o realiza determinadas operaciones de seguridad, el servicio puede invalidar el token de acceso antes de que alcance su expiración natural.

Para ello utiliza una clave asociada al identificador único del token:

```text
blacklist:{jti}
```

El registro de revocación conserva un tiempo de vida equivalente al tiempo restante de validez del token.

Este mecanismo permite distinguir dos situaciones:

- **Expiración:** el token deja de ser válido al alcanzar su fecha de vencimiento.
- **Revocación:** el token se invalida antes de su expiración por una operación de seguridad.

Redis también participa en mecanismos de caché utilizados por los servicios que dependen de esta infraestructura.

## 6. Aislamiento de información por usuario

Los servicios deben garantizar que cada usuario pueda acceder únicamente a los recursos que le pertenecen.

Para ello, los servicios protegidos obtienen la identidad del usuario a partir del JWT validado y utilizan ese identificador para filtrar las operaciones sobre sus registros.

Por ejemplo, una consulta de libros no debe devolver los recursos de otros usuarios, aunque estos existan en la misma base de datos del servicio.

Las operaciones sobre recursos individuales también deben comprobar la propiedad del registro antes de permitir su consulta, modificación o eliminación.

Este principio se aplica a las áreas de:

- Libros y notas.
- Notas rápidas.
- Tareas.
- Eventos del calendario.
- Conversaciones con inteligencia artificial.
- Contactos y mensajería.
- Suscripciones y métodos de pago.

Las bases de datos independientes permiten delimitar la propiedad de la información. Un servicio es responsable de los datos que administra y los demás componentes no deben asumir que pueden consultar directamente sus tablas.

## 7. Seguridad en mensajería

MensajeService implementa autenticación para las conexiones al Hub de SignalR.

La identidad del usuario debe estar validada antes de permitir la comunicación en tiempo real.

Además, las operaciones deben comprobar que el usuario autenticado tenga permisos sobre el recurso involucrado.

Esto incluye:

- Contactos.
- Conversaciones.
- Mensajes.
- Archivos adjuntos.

Los estados de entrega y lectura se administran individualmente para los destinatarios correspondientes.

La autenticación de la conexión no sustituye las comprobaciones de autorización sobre cada recurso.

## 8. Validación y protección de entradas

Los servicios utilizan mecanismos de validación para evitar que las solicitudes recibidas contengan información incompatible con las reglas de negocio.

Dependiendo de la implementación, estos mecanismos incluyen:

- Validación de tipos y formatos.
- Restricciones de longitud.
- Validación de identificadores UUID.
- Comprobación de valores permitidos.
- Verificación de propiedad de los recursos.
- Validación de parámetros y cuerpos de las solicitudes.

IAService incorpora medidas adicionales para procesar las consultas enviadas al proveedor de inteligencia artificial:

- Eliminación de etiquetas HTML.
- Límite de longitud para las consultas.
- Límite de longitud para los mensajes del historial.
- Restricción de roles admitidos en el historial.
- Separación de las instrucciones del sistema y el contenido enviado por el usuario.
- Detección de determinados patrones de solicitudes peligrosas.

Estas medidas forman parte del procesamiento de entradas de IAService y no deben interpretarse como un mecanismo de protección universal para todos los servicios.

## 9. Administración de secretos y credenciales

Las claves y credenciales utilizadas por los servicios deben mantenerse fuera del código fuente y de la documentación pública.

Entre los valores que requieren protección se encuentran:

- Claves de firma JWT.
- Claves de cifrado AES-GCM.
- Claves de cifrado Fernet.
- Contraseñas de bases de datos.
- Credenciales SMTP.
- Claves de acceso a proveedores externos.
- Cadenas de conexión.
- Credenciales de Redis.

Los servicios .NET utilizan User Secrets durante el desarrollo para administrar información sensible de configuración.

Los servicios Python utilizan archivos `.env` para obtener los valores de configuración necesarios para su ejecución.

Los archivos de configuración que contienen valores sensibles no deben publicarse con credenciales reales.

En la documentación técnica únicamente deben mostrarse los nombres de las variables y ejemplos con valores ficticios o vacíos.

## 10. Consideraciones de seguridad

Para mantener las medidas de protección del proyecto deben respetarse las siguientes consideraciones:

1. Los endpoints privados deben validar la identidad del usuario mediante JWT.
2. El identificador del usuario debe obtenerse del token validado y no confiarse a un valor proporcionado libremente en el cuerpo de una solicitud.
3. Las operaciones sobre registros individuales deben verificar su propiedad.
4. Las contraseñas deben almacenarse mediante mecanismos de hashing, nunca como texto plano.
5. Las claves de cifrado deben mantenerse fuera del código fuente.
6. Los tokens revocados no deben aceptarse como credenciales válidas.
7. Las conexiones de SignalR deben estar autenticadas y sus operaciones deben verificar permisos.
8. Los secretos y credenciales reales no deben incluirse en archivos públicos, documentación ni repositorios.
9. Cada servicio debe conservar la responsabilidad sobre la información de su propia base de datos.

## 11. Alcance de los mecanismos implementados

Las medidas de seguridad descritas corresponden a mecanismos implementados en servicios específicos. No debe asumirse que todos los servicios utilizan todas las tecnologías o mecanismos mencionados.

| Mecanismo | Servicio responsable |
|---|---|
| Emisión y renovación JWT | AuthService |
| Validación de JWT | Servicios que requieren autenticación |
| Hash de contraseñas con BCrypt | AuthService |
| Cifrado AES-GCM | AuthService |
| Cifrado Fernet | BookService |
| Revocación de tokens mediante Redis | AuthService |
| Autenticación y autorización de SignalR | MensajeService |
| Validación y procesamiento de consultas de IA | IAService |
| Aislamiento de recursos por usuario | Servicios que administran recursos privados |

La seguridad de Nootra depende de la aplicación conjunta de estos mecanismos y de la correcta configuración de cada microservicio.