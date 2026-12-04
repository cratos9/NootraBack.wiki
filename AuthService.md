# AuthService

## 1. Información general

AuthService es el microservicio responsable de la autenticación, administración de cuentas y seguridad de los usuarios de Nootra.

Su función principal es centralizar las operaciones relacionadas con la identidad de los usuarios y proporcionar los mecanismos de autenticación utilizados por los demás servicios del backend.

El servicio permite registrar cuentas, iniciar sesión, renovar tokens, consultar y modificar información personal, administrar contraseñas y gestionar imágenes de perfil.

También incorpora mecanismos de protección para contraseñas, información personal y sesiones de usuario.

## 2. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| C# | Lenguaje de programación |
| .NET 8 / ASP.NET Core | Framework de desarrollo del servicio |
| Entity Framework Core | ORM para acceso a datos |
| PostgreSQL | Sistema de gestión de base de datos |
| Npgsql | Proveedor de PostgreSQL para Entity Framework Core |
| JWT | Autenticación basada en tokens |
| BCrypt | Hash de contraseñas |
| AES-GCM | Cifrado de determinados campos personales |
| Redis | Revocación de tokens y mecanismos temporales |
| FluentValidation | Validación de datos |
| MailKit | Envío de correos electrónicos |
| SkiaSharp | Procesamiento de imágenes |
| Swashbuckle / OpenAPI | Documentación de la API |

## 3. Responsabilidades principales

AuthService concentra las operaciones relacionadas con las cuentas de usuario.

### 3.1 Registro de usuarios

Permite crear nuevas cuentas mediante la recepción de los datos necesarios para identificar al usuario y establecer sus credenciales.

Durante el registro se validan los datos proporcionados y se almacena la contraseña mediante BCrypt.

### 3.2 Inicio de sesión

Permite autenticar a los usuarios mediante sus credenciales.

Cuando la autenticación es exitosa, el servicio genera los tokens necesarios para acceder a los recursos protegidos de Nootra.

### 3.3 Administración de sesiones

El servicio administra el ciclo de vida de los tokens mediante operaciones de renovación y cierre de sesión.

También incorpora mecanismos de revocación mediante Redis para invalidar determinados tokens antes de su expiración natural.

### 3.4 Administración de cuentas

Permite consultar y modificar información de la cuenta autenticada.

Entre los datos administrados se encuentran el nombre completo, biografía, teléfono, ubicación, institución educativa, carrera y matrícula.

### 3.5 Administración de imágenes de perfil

Permite cargar, consultar y eliminar la imagen de perfil de un usuario.

El servicio procesa las imágenes recibidas mediante SkiaSharp y dispone de una imagen predeterminada cuando el usuario no cuenta con una imagen personalizada.

### 3.6 Recuperación de contraseñas

Incorpora un flujo de recuperación mediante correo electrónico.

El servicio genera tokens temporales, los almacena de manera protegida y envía las instrucciones necesarias para establecer una nueva contraseña.

## 4. Endpoints principales

La API utiliza como ruta base:

```text
/api/User
```

Los endpoints se organizan de la siguiente manera:

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/User/register` | Registrar un usuario |
| POST | `/api/User/login` | Iniciar sesión |
| POST | `/api/User/refresh` | Renovar los tokens |
| GET | `/api/User/account` | Consultar la cuenta autenticada |
| POST | `/api/User/logout` | Cerrar sesión |
| PUT | `/api/User/password` | Cambiar la contraseña |
| DELETE | `/api/User/account` | Eliminar la cuenta |
| PATCH | `/api/User/account` | Modificar información de la cuenta |
| POST | `/api/User/account/profile-picture` | Cargar imagen de perfil |
| GET | `/api/User/account/profile-picture` | Consultar imagen de perfil |
| DELETE | `/api/User/account/profile-picture` | Eliminar imagen de perfil |
| POST | `/api/User/forgot-password` | Solicitar recuperación de contraseña |
| POST | `/api/User/reset-password` | Restablecer la contraseña |

Para consultar los parámetros, estructuras de respuesta, validaciones, códigos HTTP y ejemplos de cada operación, debe utilizarse la documentación específica de AuthService API.

## 5. Autenticación y generación de tokens

AuthService utiliza JWT firmado mediante HMAC-SHA256.

Los tokens incluyen los siguientes claims:

| Claim | Contenido |
|---|---|
| `sub` | Identificador del usuario |
| `unique_name` | Nombre de usuario |
| `email` | Correo electrónico |
| `jti` | Identificador único del token |

La configuración contempla un emisor y una audiencia asociados a AuthService.

El tiempo de vida predeterminado del token de acceso es de 60 minutos. Los tokens de renovación tienen una duración de siete días y utilizan un mecanismo de rotación.

Los demás microservicios que requieren autenticación validan los tokens emitidos por este servicio.

## 6. Protección de información

AuthService implementa diferentes mecanismos para proteger los datos de los usuarios.

### 6.1 Contraseñas

Las contraseñas se almacenan mediante hashes BCrypt.

El servicio no conserva las contraseñas originales como texto plano.

### 6.2 Cifrado de información personal

Se utiliza AES-GCM para cifrar los siguientes campos:

- FullName.
- Biography.
- PhoneNumber.
- Country.
- City.
- Institution.
- Career.
- StudentId.

El correo electrónico y el nombre de usuario no forman parte de los campos cifrados mediante este mecanismo.

### 6.3 Revocación de tokens

Redis permite mantener una lista de tokens revocados mediante claves asociadas al claim `jti`.

El formato utilizado es:

```text
blacklist:{jti}
```

El tiempo de vida de cada registro corresponde al tiempo restante de validez del token.

El cierre de sesión y determinadas operaciones de seguridad, como el cambio de contraseña, utilizan este mecanismo para invalidar sesiones.

## 7. Recuperación de contraseñas

El proceso de recuperación utiliza MailKit para enviar correos electrónicos mediante SMTP.

El funcionamiento general es el siguiente:

1. El usuario solicita recuperar su contraseña.
2. El servicio genera un token aleatorio de 32 bytes.
3. El token se codifica en un formato compatible con URL.
4. Se calcula un hash SHA-256 del token para almacenarlo.
5. Se envía al usuario el enlace de recuperación.
6. El usuario proporciona el token y la nueva contraseña.
7. El servicio verifica el token y su vigencia.
8. Si la validación es correcta, actualiza la contraseña y limpia los datos de recuperación.

La expiración predeterminada del token de recuperación es de 15 minutos.

La respuesta a la solicitud inicial no revela si el correo electrónico proporcionado corresponde a una cuenta registrada.

## 8. Procesamiento de imágenes de perfil

El servicio utiliza SkiaSharp para procesar las imágenes de perfil.

Durante la carga se realizan validaciones para comprobar que el archivo recibido pueda decodificarse como imagen.

El procesamiento contempla:

- Validación del contenido de la imagen.
- Procesamiento mediante SkiaSharp.
- Conversión al formato PNG.
- Límite efectivo de 5 MiB para la imagen procesada.
- Almacenamiento en el directorio `uploads/profile-pictures/`.

Cuando no existe una imagen personalizada, el servicio utiliza:

```text
/images/default.png
```

El límite de la solicitud HTTP para la carga es de 6 MB.

## 9. Persistencia y configuración

AuthService utiliza PostgreSQL como sistema de persistencia y Entity Framework Core para administrar el acceso a los datos.

La cadena de conexión se configura mediante la sección:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "",
    "Redis": ""
  }
}
```

La configuración JWT utiliza:

```json
{
  "Jwt": {
    "Issuer": "AuthService",
    "Audience": "AuthService",
    "DurationInMinutes": 60
  }
}
```

Durante el desarrollo, los valores sensibles se administran mediante .NET User Secrets.

Entre los valores que deben configurarse se encuentran:

- `Jwt:Key`
- `Encryption:Key`
- `Email:SenderEmail`
- `Email:Password`
- `ConnectionStrings:DefaultConnection`
- `ConnectionStrings:Redis`

Los valores reales de estas claves y credenciales no deben publicarse en el repositorio.

## 10. Integración con los demás servicios

AuthService funciona como el punto central de emisión de identidad para el backend.

Los demás servicios que requieren autenticación reciben los tokens emitidos por AuthService y validan su firma, emisor, audiencia y vigencia conforme a su configuración.

El identificador del usuario se obtiene del token validado para aplicar las restricciones de acceso correspondientes.

Este mecanismo permite mantener la autenticación centralizada sin que cada microservicio tenga que implementar su propio sistema de registro e inicio de sesión.

## 11. Documentación y exploración de la API

AuthService utiliza Swagger/OpenAPI para describir y explorar sus operaciones HTTP.

La interfaz de documentación se encuentra disponible en la ruta configurada por la aplicación.

Para conocer el contrato completo de cada endpoint, deben consultarse los archivos de documentación de la API y la especificación OpenAPI generada por el servicio.

## 12. Resumen técnico

| Característica | Descripción |
|---|---|
| Nombre | AuthService |
| Lenguaje | C# |
| Framework | ASP.NET Core 8 |
| ORM | Entity Framework Core |
| Base de datos | PostgreSQL |
| Caché e infraestructura temporal | Redis |
| Autenticación | JWT |
| Firma de tokens | HMAC-SHA256 |
| Hash de contraseñas | BCrypt |
| Cifrado de datos personales | AES-GCM |
| Correo electrónico | MailKit |
| Procesamiento de imágenes | SkiaSharp |
| Documentación | Swagger / OpenAPI |
| Ruta base | `/api/User` |
| Cantidad de endpoints | 13 |

AuthService constituye el componente responsable de la identidad y autenticación de Nootra. Su implementación permite que los demás microservicios utilicen un mecanismo común para identificar a los usuarios y proteger el acceso a sus recursos.