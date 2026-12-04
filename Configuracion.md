# Configuración de NootraBack

## 1. Introducción

NootraBack está compuesto por ocho microservicios independientes. Cada uno administra su propia configuración de ejecución, conexiones a bases de datos y mecanismos de seguridad.

La configuración permite establecer los parámetros necesarios para que los servicios puedan comunicarse con PostgreSQL, Redis, AuthService y proveedores externos.

El proyecto utiliza dos mecanismos principales para administrar su configuración:

- Archivos `.env` para los servicios desarrollados con Python.
- `appsettings.json` y User Secrets para los servicios desarrollados con ASP.NET Core.

Las credenciales, claves criptográficas y tokens de acceso deben mantenerse fuera del código fuente y no deben publicarse en el repositorio.

## 2. Configuración de los servicios Python

Los servicios desarrollados con Python utilizan variables de entorno para cargar sus parámetros de configuración.

Los servicios correspondientes son:

- BookService.
- IAService.
- FastNotesService.
- TaskService.
- CalendarService.
- SubscriptionService.

Cada servicio debe disponer de su propia configuración, respetando las variables que utiliza su implementación.

### 2.1 Variables generales

La siguiente tabla describe las variables comunes de configuración utilizadas por los servicios Python.

| Variable | Descripción |
|---|---|
| `APP_NAME` | Nombre identificador de la aplicación. |
| `DEBUG` | Activa o desactiva el modo de depuración. |
| `PORT` | Puerto en el que se ejecuta el servicio. |
| `DATABASE_URL` | Cadena de conexión a PostgreSQL. |
| `SECRET_KEY` | Clave secreta utilizada por la configuración de seguridad del servicio. |
| `JWT_ALGORITHM` | Algoritmo utilizado para validar los JWT. |
| `JWT_ISSUER` | Emisor esperado del token. |
| `JWT_AUDIENCE` | Audiencia esperada del token. |
| `REDIS_CACHE_EXPIRE` | Tiempo de expiración configurado para los elementos de caché que utilizan este parámetro. |
| `ENCRYPTION_KEY` | Clave utilizada por los mecanismos de cifrado que la requieren. |

### 2.2 Archivo `.env`

Cada servicio debe contar con un archivo `.env` en la ubicación desde la que su configuración pueda cargarlo.

Ejemplo de estructura:

```env
APP_NAME=
DEBUG=
PORT=

DATABASE_URL=

SECRET_KEY=
JWT_ALGORITHM=
JWT_ISSUER=AuthService
JWT_AUDIENCE=AuthService

REDIS_CACHE_EXPIRE=
ENCRYPTION_KEY=
```

Los valores deben completarse de acuerdo con el entorno de ejecución y las necesidades del servicio.

No se deben copiar las claves secretas de un servicio a otro sin comprobar que corresponden a la configuración esperada.

### 2.3 Configuración de PostgreSQL

La variable `DATABASE_URL` contiene la información necesaria para establecer la conexión con la base de datos del servicio.

Su estructura depende del controlador y del mecanismo de conexión utilizado.

Ejemplo de una cadena de conexión PostgreSQL:

```text
postgresql://usuario:contraseña@localhost:5432/nombre_base
```

Cada servicio debe apuntar exclusivamente a su propia base de datos.

No se deben compartir las bases de datos entre microservicios, ya que cada uno es responsable de administrar su propia información.

### 2.4 Configuración JWT

Los servicios que validan tokens de autenticación deben utilizar los parámetros correspondientes para comprobar su validez.

Las variables principales son:

- `JWT_ALGORITHM`: algoritmo de firma esperado.
- `JWT_ISSUER`: emisor esperado.
- `JWT_AUDIENCE`: audiencia esperada.
- `SECRET_KEY`: clave secreta utilizada por el mecanismo de validación correspondiente.

AuthService es responsable de emitir los tokens de autenticación. Los servicios que reciben estos tokens deben validar su firma y los parámetros de seguridad configurados.

La configuración debe ser compatible con la utilizada por AuthService.

### 2.5 Configuración de Redis

Redis se utiliza como infraestructura compartida por los servicios que implementan mecanismos de caché u operaciones temporales.

La configuración de conexión debe corresponder a la instancia disponible en el entorno.

No todos los servicios requieren Redis. Su configuración debe mantenerse únicamente en aquellos que lo utilizan.

## 3. Configuración específica de IAService

IAService requiere parámetros adicionales para comunicarse con el proveedor de inteligencia artificial.

Las variables adicionales son:

| Variable | Descripción |
|---|---|
| `API_IA_URL` | Dirección del proveedor de inteligencia artificial. |
| `API_IA_MODEL` | Identificador del modelo utilizado. |
| `API_IA_KEY` | Credencial de acceso al proveedor. |
| `SYSTEM_PROMPT` | Instrucciones principales enviadas al modelo. |
| `DANGEROUS_PROMPT` | Instrucciones adicionales utilizadas por el servicio para su manejo de consultas. |

Ejemplo de configuración:

```env
API_IA_URL=
API_IA_MODEL=
API_IA_KEY=

SYSTEM_PROMPT=
DANGEROUS_PROMPT=
```

IAService utiliza OpenRouter Free como proveedor de inteligencia artificial.

El modelo y los parámetros de conexión pueden cambiar. Por ello, deben configurarse mediante variables de entorno y no quedar fijados directamente en el código fuente.

La clave `API_IA_KEY` es confidencial y no debe compartirse públicamente.

## 4. Configuración de los servicios .NET

AuthService y MensajeService utilizan ASP.NET Core 8.

Su configuración se organiza mediante archivos `appsettings.json` y el sistema User Secrets de .NET.

Esta separación permite mantener los parámetros generales de la aplicación en archivos de configuración y almacenar las credenciales sensibles fuera del repositorio.

## 5. Configuración de AuthService

AuthService utiliza `appsettings.json` para definir parámetros generales de ejecución.

### 5.1 Archivo appsettings.json

La estructura general de configuración incluye:

```json
{
  "Email": {
    "Host": "smtp.gmail.com",
    "Port": 587,
    "SenderName": "Nootra",
    "SenderEmail": ""
  },
  "PasswordReset": {
    "FrontendUrl": "http://localhost:5173/reset-password",
    "TokenExpirationInMinutes": 15
  },
  "ConnectionStrings": {
    "DefaultConnection": "",
    "Redis": ""
  },
  "Jwt": {
    "Issuer": "AuthService",
    "Audience": "AuthService",
    "DurationInMinutes": 60
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

Los parámetros principales son:

| Sección | Propiedad | Descripción |
|---|---|---|
| `Email` | `Host` | Servidor SMTP utilizado para enviar correos. |
| `Email` | `Port` | Puerto del servidor SMTP. |
| `Email` | `SenderName` | Nombre mostrado como remitente. |
| `Email` | `SenderEmail` | Dirección de correo remitente. |
| `PasswordReset` | `FrontendUrl` | Dirección utilizada para construir el enlace de recuperación. |
| `PasswordReset` | `TokenExpirationInMinutes` | Tiempo de validez del token de recuperación. |
| `ConnectionStrings` | `DefaultConnection` | Conexión a PostgreSQL. |
| `ConnectionStrings` | `Redis` | Conexión a Redis. |
| `Jwt` | `Issuer` | Emisor de los tokens. |
| `Jwt` | `Audience` | Audiencia de los tokens. |
| `Jwt` | `DurationInMinutes` | Duración configurada para el token de acceso. |
| `Logging` | `LogLevel` | Configuración de los niveles de registro. |
| `AllowedHosts` | `*` | Configuración de los hosts permitidos. |

### 5.2 User Secrets

Las credenciales sensibles se almacenan mediante User Secrets.

Para inicializar el almacenamiento de secretos del proyecto:

```bash
dotnet user-secrets init
```

Las siguientes claves deben configurarse:

| Clave | Descripción |
|---|---|
| `Jwt:Key` | Clave utilizada para firmar los JWT. |
| `Encryption:Key` | Clave utilizada para cifrar información. |
| `Email:SenderEmail` | Correo remitente. |
| `Email:Password` | Credencial del correo. |
| `ConnectionStrings:DefaultConnection` | Cadena de conexión PostgreSQL. |
| `ConnectionStrings:Redis` | Dirección de conexión Redis. |

Ejemplo de configuración:

```bash
dotnet user-secrets set "Jwt:Key" "CLAVE_JWT"
dotnet user-secrets set "Encryption:Key" "CLAVE_CIFRADO"

dotnet user-secrets set "Email:SenderEmail" "CORREO"
dotnet user-secrets set "Email:Password" "CONTRASEÑA"

dotnet user-secrets set "ConnectionStrings:DefaultConnection" "CADENA_POSTGRESQL"
dotnet user-secrets set "ConnectionStrings:Redis" "localhost:6379"
```

Los valores mostrados son ejemplos y deben sustituirse por las credenciales correspondientes.

## 6. Configuración de MensajeService

MensajeService utiliza `appsettings.json` para establecer sus parámetros generales.

### 6.1 Archivo appsettings.json

La estructura de configuración es:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "",
    "Redis": ""
  },
  "Jwt": {
    "Issuer": "AuthService",
    "Audience": "AuthService"
  },
  "FileStorage": {
    "RootPath": "App_Data/Uploads"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

Los parámetros principales son:

| Sección | Propiedad | Descripción |
|---|---|---|
| `ConnectionStrings` | `DefaultConnection` | Conexión a PostgreSQL. |
| `ConnectionStrings` | `Redis` | Conexión a Redis. |
| `Jwt` | `Issuer` | Emisor esperado de los tokens. |
| `Jwt` | `Audience` | Audiencia esperada de los tokens. |
| `FileStorage` | `RootPath` | Directorio utilizado para almacenar archivos adjuntos. |
| `Logging` | `LogLevel` | Configuración de los niveles de registro. |
| `AllowedHosts` | `*` | Configuración de los hosts permitidos. |

### 6.2 User Secrets

MensajeService utiliza User Secrets para almacenar sus credenciales y claves sensibles.

Inicializa el almacenamiento desde el directorio del proyecto:

```bash
dotnet user-secrets init
```

Las claves utilizadas son:

| Clave | Descripción |
|---|---|
| `Jwt:SecretKey` | Clave secreta utilizada para validar JWT. |
| `Jwt:Issuer` | Emisor esperado del token. |
| `Jwt:Audience` | Audiencia esperada del token. |
| `Encryption:Key` | Clave utilizada para cifrado. |
| `ConnectionStrings:DefaultConnection` | Cadena de conexión PostgreSQL. |
| `ConnectionStrings:Redis` | Dirección de conexión Redis. |

Ejemplo de configuración:

```bash
dotnet user-secrets set "Jwt:SecretKey" "CLAVE_JWT"
dotnet user-secrets set "Jwt:Issuer" "AuthService"
dotnet user-secrets set "Jwt:Audience" "AuthService"
dotnet user-secrets set "Encryption:Key" "CLAVE_CIFRADO"

dotnet user-secrets set "ConnectionStrings:DefaultConnection" "CADENA_POSTGRESQL"
dotnet user-secrets set "ConnectionStrings:Redis" "localhost:6379"
```

Los valores deben corresponder a las credenciales y parámetros del entorno.

## 7. Consideraciones de seguridad

La configuración de NootraBack contiene información que puede comprometer la seguridad del sistema si se expone.

Por ello, se deben seguir las siguientes recomendaciones:

### 7.1 Protección de credenciales

- No publicar contraseñas de PostgreSQL.
- No incluir claves JWT en el repositorio.
- No compartir claves de cifrado AES o Fernet.
- No publicar credenciales SMTP.
- No exponer tokens o claves de OpenRouter.
- No incluir archivos `.env` con credenciales reales en Git.

### 7.2 Separación de configuraciones

Cada microservicio debe mantener su propia configuración.

Esto permite modificar parámetros de un servicio sin alterar directamente los valores de los demás.

Las claves de cifrado y las cadenas de conexión deben corresponder al servicio que las utiliza.

### 7.3 Configuración por entorno

Los valores de configuración pueden variar dependiendo del entorno de ejecución.

Por ejemplo:

- Desarrollo local.
- Pruebas.
- Despliegue.

Las direcciones locales utilizadas durante el desarrollo no deben asumirse como direcciones válidas para un despliegue remoto.

### 7.4 Archivos sensibles

Los archivos que contienen credenciales reales no deben agregarse al repositorio.

Se recomienda verificar el estado de Git antes de realizar un commit:

```bash
git status
```

Si un archivo con secretos ya fue publicado, eliminarlo del directorio de trabajo no garantiza que las credenciales hayan dejado de estar expuestas. En ese caso, también deben sustituirse las credenciales comprometidas.

## 8. Verificación de la configuración

Antes de ejecutar un microservicio, se recomienda comprobar los siguientes puntos:

1. Las variables de entorno requeridas están definidas.
2. La cadena de conexión apunta a la base de datos correcta.
3. PostgreSQL está disponible.
4. Redis está disponible cuando el servicio lo requiere.
5. Las claves JWT coinciden con los parámetros esperados por AuthService.
6. Las claves de cifrado están configuradas correctamente.
7. IAService dispone de credenciales válidas para su proveedor.
8. AuthService tiene configurado el acceso SMTP.
9. MensajeService dispone de un directorio válido para almacenar archivos adjuntos.

Una configuración incompleta puede provocar errores al iniciar el servicio o durante la ejecución de determinadas operaciones.

## 9. Consideraciones finales

La configuración de NootraBack se administra de manera independiente por microservicio.

Los servicios Python utilizan variables de entorno, mientras que AuthService y MensajeService utilizan la configuración de ASP.NET Core y User Secrets.

Esta organización permite separar los parámetros generales de las credenciales sensibles, mantener la independencia de los servicios y facilitar la preparación de distintos entornos de ejecución.