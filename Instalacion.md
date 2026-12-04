# Instalación de NootraBack

## 1. Introducción

Esta guía describe el procedimiento para obtener el código fuente de NootraBack y preparar el entorno necesario para ejecutar sus microservicios.

NootraBack está organizado como un monorepositorio que contiene ocho servicios independientes. Por esta razón, la instalación de sus dependencias y la configuración de sus recursos deben realizarse considerando las tecnologías utilizadas por cada servicio.

El backend utiliza Python con FastAPI y C# con ASP.NET Core 8, además de PostgreSQL y Redis.

## 2. Requisitos previos

Antes de comenzar, es necesario contar con las siguientes herramientas:

| Herramienta | Versión de referencia |
|---|---|
| Git | 2.25.1 |
| Python | 3.13.5 |
| pip | 25.1.1 |
| .NET SDK | 8.0.425 |
| PostgreSQL | 12.22 |
| Redis | 8.0.6 |
| Ubuntu | 20.04 LTS |

Para conocer los detalles de cada componente, consulta [Requisitos del entorno](Requisitos-del-entorno).

## 3. Obtener el código fuente

El código fuente se encuentra alojado en GitHub.

**Repositorio:** https://github.com/cratos9/NootraBack

Para descargarlo, abre una terminal y ejecuta:

```bash
git clone https://github.com/cratos9/NootraBack.git
```

Después, ingresa al directorio del proyecto:

```bash
cd NootraBack
```

Para comprobar que el repositorio se descargó correctamente:

```bash
git status
```

El comando debe mostrar el estado actual del repositorio.

## 4. Estructura del proyecto

El repositorio organiza los microservicios dentro del directorio `app/`.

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

Cada directorio contiene el código y los archivos de configuración correspondientes a su servicio.

## 5. Preparar PostgreSQL

PostgreSQL almacena la información de los microservicios.

Cada servicio dispone de su propia base de datos, por lo que no se debe utilizar una única base compartida para todos.

### 5.1 Verificar el servicio

En Ubuntu se puede comprobar el estado de PostgreSQL mediante:

```bash
sudo service postgresql status
```

Si el servicio está detenido, puede iniciarse con:

```bash
sudo service postgresql start
```

Para comprobar la conexión mediante el cliente de PostgreSQL:

```bash
sudo -u postgres psql
```

Si la conexión se establece correctamente, se puede salir de la consola con:

```sql
\q
```

### 5.2 Crear las bases de datos

Cada microservicio debe utilizar su propia base de datos.

Entre los nombres documentados para Nootra se encuentran:

| Servicio | Base de datos |
|---|---|
| BookService | `nootra_books` |
| MensajeService | `nootra_messages` |
| FastNotesService | `nootra_fastnotes` |
| TaskService | `nootra_tasks` |
| CalendarService | `nootra_calendar` |
| SubscriptionService | `nootra_subscriptions` |

AuthService e IAService también requieren bases de datos independientes. Sus nombres deben corresponder a los valores configurados en sus respectivas cadenas de conexión.

Para crear una base de datos desde la consola de PostgreSQL:

```sql
CREATE DATABASE nombre_de_la_base;
```

Se debe repetir el procedimiento para cada base de datos que todavía no exista.

### 5.3 Configurar permisos y conexiones

Cada servicio debe contar con credenciales que permitan conectarse a su base de datos.

La cadena de conexión debe contener:

- Host.
- Puerto.
- Nombre de la base de datos.
- Usuario.
- Contraseña.

Estos valores se configuran individualmente para cada microservicio.

## 6. Preparar Redis

Redis se utiliza como infraestructura compartida por los servicios que requieren mecanismos de caché u operaciones temporales.

### 6.1 Verificar el servicio

Para consultar el estado de Redis:

```bash
sudo service redis-server status
```

Si se encuentra detenido:

```bash
sudo service redis-server start
```

### 6.2 Comprobar la conexión

Ejecuta:

```bash
redis-cli ping
```

Si Redis está disponible, debe responder:

```text
PONG
```

Los servicios que utilizan Redis deben configurarse con la dirección de conexión correspondiente.

No es necesario configurar una instancia independiente por microservicio.

## 7. Instalar dependencias de los servicios Python

Los siguientes servicios utilizan Python y FastAPI:

- BookService.
- IAService.
- FastNotesService.
- TaskService.
- CalendarService.
- SubscriptionService.

Cada servicio debe preparar su propio entorno de Python para mantener aisladas sus dependencias.

### 7.1 Ingresar al servicio

Como ejemplo, para preparar BookService:

```bash
cd app/BookService
```

### 7.2 Crear un entorno virtual

Ejecuta:

```bash
python3 -m venv .venv
```

Esto crea un entorno virtual dentro del directorio del servicio.

### 7.3 Activar el entorno virtual

En Ubuntu:

```bash
source .venv/bin/activate
```

Cuando el entorno esté activo, la terminal mostrará el entorno virtual como parte del indicador de comandos.

### 7.4 Actualizar pip

```bash
python -m pip install --upgrade pip
```

### 7.5 Instalar dependencias

Instala las dependencias utilizando el archivo de requisitos correspondiente al servicio.

Como ejemplo, si el archivo se llama `requirements.txt`:

```bash
pip install -r requirements.txt
```

**Importante:** el nombre y la ubicación del archivo de dependencias deben comprobarse dentro de cada servicio. No todos los microservicios tienen necesariamente el mismo archivo o conjunto de paquetes.

### 7.6 Repetir el procedimiento

El procedimiento debe realizarse individualmente para cada servicio Python.

La estructura esperada después de preparar un servicio es:

```text
BookService/
├── .venv/
├── ...
└── archivo_de_dependencias
```

Para trabajar con otro servicio, primero se puede desactivar el entorno actual:

```bash
deactivate
```

Después se ingresa al directorio del siguiente servicio y se repite el procedimiento.

## 8. Restaurar dependencias de los servicios .NET

AuthService y MensajeService utilizan ASP.NET Core 8.

Ambos servicios deben restaurar sus paquetes NuGet antes de compilarse y ejecutarse.

### 8.1 Ingresar al servicio

Por ejemplo, para AuthService:

```bash
cd app/AuthService
```

### 8.2 Restaurar paquetes

Desde el directorio que contiene el archivo de solución o proyecto correspondiente, ejecuta:

```bash
dotnet restore
```

Este comando descarga y restaura las dependencias NuGet necesarias.

### 8.3 Compilar el servicio

Para comprobar que el código puede compilarse:

```bash
dotnet build
```

Si la compilación finaliza correctamente, el servicio estará preparado para continuar con su configuración y ejecución.

### 8.4 Repetir el procedimiento

El mismo proceso debe realizarse para MensajeService:

```bash
cd ../MensajeService
dotnet restore
dotnet build
```

Los comandos deben ejecutarse desde el directorio que contiene el proyecto o solución correspondiente.

## 9. Configurar variables de entorno y secretos

Cada servicio necesita sus propios valores de configuración para conectarse a las bases de datos, validar tokens y comunicarse con los recursos externos.

### 9.1 Servicios Python

Los servicios FastAPI utilizan archivos `.env` para cargar su configuración.

Entre las variables utilizadas se encuentran:

```env
APP_NAME=
DEBUG=
PORT=
DATABASE_URL=
SECRET_KEY=
JWT_ALGORITHM=
JWT_ISSUER=
JWT_AUDIENCE=
REDIS_CACHE_EXPIRE=
ENCRYPTION_KEY=
```

IAService requiere además parámetros relacionados con el proveedor de inteligencia artificial:

```env
API_IA_URL=
API_IA_MODEL=
API_IA_KEY=
SYSTEM_PROMPT=
DANGEROUS_PROMPT=
```

Los valores deben configurarse de acuerdo con las necesidades de cada servicio.

No se deben reutilizar indiscriminadamente las cadenas de conexión ni las claves de cifrado entre microservicios.

### 9.2 AuthService

AuthService utiliza configuración general y User Secrets para proteger información sensible.

Entre los valores necesarios se encuentran:

- Clave de firma JWT.
- Clave de cifrado.
- Credenciales SMTP.
- Cadena de conexión PostgreSQL.
- Cadena de conexión Redis.

Para configurar User Secrets, ingresa al directorio del proyecto y ejecuta:

```bash
dotnet user-secrets init
```

Después se pueden registrar los valores mediante comandos como:

```bash
dotnet user-secrets set "Jwt:Key" "CLAVE_JWT"
dotnet user-secrets set "Encryption:Key" "CLAVE_CIFRADO"
dotnet user-secrets set "Email:SenderEmail" "CORREO"
dotnet user-secrets set "Email:Password" "CONTRASEÑA"
```

También deben configurarse las cadenas de conexión correspondientes:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "CADENA_POSTGRESQL"
dotnet user-secrets set "ConnectionStrings:Redis" "localhost:6379"
```

Los valores anteriores son ejemplos de configuración. Deben sustituirse por los valores reales del entorno.

### 9.3 MensajeService

MensajeService también utiliza User Secrets.

Entre sus valores de configuración se encuentran:

- Clave secreta JWT.
- Emisor y audiencia JWT.
- Clave de cifrado.
- Cadena de conexión PostgreSQL.
- Cadena de conexión Redis.

Para inicializar User Secrets:

```bash
dotnet user-secrets init
```

Los valores deben registrarse mediante las claves de configuración que utiliza el servicio.

Ejemplo:

```bash
dotnet user-secrets set "Jwt:SecretKey" "CLAVE_JWT"
dotnet user-secrets set "Jwt:Issuer" "AuthService"
dotnet user-secrets set "Jwt:Audience" "AuthService"
dotnet user-secrets set "Encryption:Key" "CLAVE_CIFRADO"
```

También deben configurarse las conexiones:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "CADENA_POSTGRESQL"
dotnet user-secrets set "ConnectionStrings:Redis" "localhost:6379"
```

## 10. Preparar servicios externos

Algunos microservicios requieren acceso a proveedores externos para completar sus operaciones.

### 10.1 IAService

IAService utiliza OpenRouter Free para comunicarse con modelos de inteligencia artificial.

Para habilitar esta integración se deben configurar:

- URL del proveedor.
- Modelo seleccionado.
- Clave de acceso.
- Instrucciones del sistema utilizadas por el servicio.

La clave de acceso debe mantenerse privada y no incluirse en el repositorio.

### 10.2 AuthService

AuthService utiliza SMTP para enviar correos relacionados con la recuperación de contraseña.

Es necesario configurar los datos de acceso al servidor de correo y las credenciales correspondientes.

## 11. Preparación de bases de datos y migraciones

Después de configurar PostgreSQL y las cadenas de conexión, se deben preparar las estructuras de las bases de datos de acuerdo con el mecanismo de migraciones utilizado por cada servicio.

BookService utiliza Alembic para administrar sus migraciones de SQLAlchemy.

Los servicios .NET utilizan Entity Framework Core para la persistencia.

Los procedimientos específicos deben ejecutarse desde el directorio y con la configuración de cada servicio.

No se debe aplicar una migración sobre una base de datos incorrecta ni ejecutar migraciones de un servicio sobre la base de otro.

## 12. Verificación de la instalación

Una vez instaladas las dependencias y configurados los recursos, se recomienda comprobar cada componente antes de iniciar el backend completo.

### 12.1 Verificar Python

```bash
python --version
pip --version
```

### 12.2 Verificar .NET

```bash
dotnet --version
dotnet --list-runtimes
```

### 12.3 Verificar PostgreSQL

```bash
sudo service postgresql status
```

### 12.4 Verificar Redis

```bash
redis-cli ping
```

### 12.5 Verificar el repositorio

Desde la raíz del proyecto:

```bash
git status
```

Estos comandos permiten comprobar que las herramientas principales estén disponibles y que los servicios de infraestructura puedan consultarse.

## 13. Consideraciones finales

NootraBack está compuesto por ocho microservicios independientes, por lo que su instalación requiere preparar las dependencias de cada uno y configurar sus recursos correspondientes.

La instalación del código fuente no implica que todos los servicios estén listos para ejecutarse automáticamente. Antes de iniciarlos se deben configurar las conexiones, secretos, bases de datos y servicios externos necesarios.

Una vez completada la instalación, se puede continuar con la configuración individual y la ejecución de los microservicios.