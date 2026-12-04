# Ejecución de los servicios

## 1. Introducción

NootraBack está organizado como un monorepositorio que contiene ocho microservicios independientes. Cada servicio puede ejecutarse de manera individual y mantiene sus propias responsabilidades funcionales y configuración.

El backend utiliza dos tecnologías principales para ejecutar sus servicios:

- **Python y FastAPI:** BookService, IAService, FastNotesService, TaskService, CalendarService y SubscriptionService.
- **C# y ASP.NET Core 8:** AuthService y MensajeService.

Para ejecutar correctamente el sistema es necesario preparar previamente las dependencias externas, configurar las conexiones a PostgreSQL y Redis y proporcionar las variables de entorno requeridas por cada servicio.

## 2. Requisitos previos

Antes de iniciar los microservicios, el entorno debe contar con las siguientes herramientas:

| Herramienta | Uso |
|---|---|
| Python | Ejecución de los servicios FastAPI |
| pip | Instalación de dependencias Python |
| .NET SDK 8 | Compilación y ejecución de servicios .NET |
| PostgreSQL | Persistencia de información |
| Redis | Caché y mecanismos temporales |
| Git | Obtención y administración del repositorio |
| curl | Comprobaciones de conectividad |

También se requiere disponer de las configuraciones necesarias para los servicios que utilizan proveedores externos, especialmente IAService y AuthService.

## 3. Obtener el repositorio

El código fuente de NootraBack se encuentra en GitHub.

Repositorio:

[https://github.com/cratos9/NootraBack](https://github.com/cratos9/NootraBack)

Para obtener una copia local:

```bash
git clone https://github.com/cratos9/NootraBack.git
```

Ingresar al directorio del proyecto:

```bash
cd NootraBack
```

La estructura principal del repositorio es:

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

Cada directorio contiene la implementación correspondiente a un microservicio.

## 4. Preparar los servicios externos

Antes de ejecutar las aplicaciones, deben estar disponibles PostgreSQL y Redis.

### 4.1. PostgreSQL

PostgreSQL proporciona la persistencia de los servicios.

Cada microservicio administra su propia base de datos, por lo que deben existir las bases correspondientes y las credenciales configuradas deben permitir establecer las conexiones.

Para comprobar que PostgreSQL está disponible en un entorno Linux:

```bash
sudo systemctl status postgresql
```

Si el servicio se encuentra detenido, puede iniciarse mediante:

```bash
sudo systemctl start postgresql
```

Para comprobar la conexión con el servidor:

```bash
pg_isready
```

Las cadenas de conexión deben configurarse de acuerdo con los parámetros del entorno local.

### 4.2. Redis

Redis proporciona la infraestructura compartida utilizada por los servicios que implementan caché o mecanismos temporales.

Para comprobar su estado:

```bash
sudo systemctl status redis-server
```

Si es necesario iniciarlo:

```bash
sudo systemctl start redis-server
```

Para verificar que responde correctamente:

```bash
redis-cli ping
```

La respuesta esperada es:

```text
PONG
```

La dirección de conexión debe coincidir con la configuración de cada servicio.

## 5. Ejecutar servicios Python

Los servicios desarrollados con FastAPI necesitan un entorno Python con sus dependencias instaladas.

### 5.1. Preparar el entorno virtual

Ingresar al directorio del servicio:

```bash
cd app/BookService
```

Crear un entorno virtual:

```bash
python -m venv .venv
```

Activarlo:

```bash
source .venv/bin/activate
```

Actualizar pip:

```bash
python -m pip install --upgrade pip
```

Instalar las dependencias utilizando el archivo de requisitos correspondiente al servicio:

```bash
pip install -r requirements.txt
```

**Nota:** el nombre del archivo de dependencias debe comprobarse en cada directorio. En BookService, el archivo existente se identifica como `requirimets.txt`, por lo que el comando de instalación debe utilizar ese nombre si se conserva dicha denominación:

```bash
pip install -r requirimets.txt
```

Cada microservicio debe contar con sus propias dependencias instaladas en el entorno correspondiente.

### 5.2. Configurar variables de entorno

Antes de iniciar un servicio Python, deben establecerse sus variables de configuración.

Entre las configuraciones que pueden requerirse se encuentran:

- Nombre de la aplicación.
- Modo de depuración.
- Puerto de ejecución.
- Cadena de conexión a PostgreSQL.
- Configuración de autenticación JWT.
- Dirección de Redis, cuando corresponda.
- Claves de cifrado, cuando corresponda.
- Configuración específica del servicio.

IAService requiere adicionalmente la configuración necesaria para comunicarse con el proveedor de inteligencia artificial.

Los valores sensibles no deben incluirse directamente en el código fuente ni publicarse en el repositorio.

### 5.3. Iniciar una aplicación FastAPI

FastAPI utiliza Uvicorn como servidor ASGI para ejecutar las aplicaciones.

El comando general es:

```bash
uvicorn modulo:app --reload
```

Donde:

- `modulo` representa el archivo Python que contiene la aplicación.
- `app` representa el objeto FastAPI declarado dentro de ese archivo.
- `--reload` habilita la recarga automática durante el desarrollo.

Por ejemplo, si el archivo de entrada es `main.py` y contiene un objeto llamado `app`:

```bash
uvicorn main:app --reload
```

El módulo y el objeto deben ajustarse a la estructura real de cada servicio.

Para ejecutar un servicio en otro puerto, puede utilizarse:

```bash
uvicorn main:app --reload --port 8001
```

El puerto del ejemplo es ilustrativo; debe sustituirse por el configurado para la aplicación.

### 5.4. Servicios Python

Los servicios que utilizan FastAPI son:

| Servicio | Responsabilidad |
|---|---|
| BookService | Administración de libros, notas y archivos adjuntos |
| IAService | Conversaciones y asistencia mediante inteligencia artificial |
| FastNotesService | Administración de notas rápidas |
| TaskService | Administración de tareas y pendientes |
| CalendarService | Administración de eventos y fechas |
| SubscriptionService | Planes, suscripciones, límites y pagos simulados |

Cada uno debe ejecutarse desde su propio directorio, utilizando su entorno virtual, configuración y punto de entrada correspondiente.

## 6. Ejecutar servicios .NET

AuthService y MensajeService utilizan ASP.NET Core 8.

Para ejecutarlos se necesita el SDK de .NET 8 y las configuraciones correspondientes.

### 6.1. Restaurar dependencias

Ingresar al directorio del servicio:

```bash
cd app/AuthService
```

Restaurar los paquetes:

```bash
dotnet restore
```

Este proceso descarga las dependencias declaradas por el proyecto.

### 6.2. Configurar User Secrets

Los servicios .NET utilizan mecanismos de configuración para administrar información sensible.

En desarrollo, User Secrets permite almacenar valores privados sin incorporarlos al repositorio.

Para consultar los secretos configurados:

```bash
dotnet user-secrets list
```

Si el proyecto todavía no tiene inicializado este mecanismo:

```bash
dotnet user-secrets init
```

Las claves requeridas dependen del servicio.

**AuthService:**

- `Jwt:Key`
- `Encryption:Key`
- `Email:SenderEmail`
- `Email:Password`
- `ConnectionStrings:DefaultConnection`
- `ConnectionStrings:Redis`

**MensajeService:**

- `Jwt:SecretKey`
- `Jwt:Issuer`
- `Jwt:Audience`
- `Encryption:Key`
- `ConnectionStrings:DefaultConnection`
- `ConnectionStrings:Redis`

Los valores deben corresponder a las configuraciones reales del entorno. No deben compartirse contraseñas, claves JWT ni claves de cifrado.

### 6.3. Ejecutar AuthService

Desde el directorio de AuthService:

```bash
dotnet run
```

ASP.NET Core compilará el proyecto si es necesario y ejecutará la aplicación.

AuthService es el servicio responsable de la autenticación y emisión de tokens JWT utilizados por los demás servicios protegidos.

### 6.4. Ejecutar MensajeService

Desde el directorio de MensajeService:

```bash
dotnet restore
dotnet run
```

MensajeService utiliza SignalR para implementar la comunicación en tiempo real.

Su Hub de mensajería se encuentra en:

```text
/hubs/messages
```

La dirección completa depende del host y puerto configurados para la aplicación.

## 7. Orden recomendado de ejecución

Para facilitar la puesta en marcha del backend, se recomienda seguir este orden:

1. **PostgreSQL:** iniciar el servidor y comprobar la disponibilidad de las bases de datos.
2. **Redis:** iniciar el servidor y comprobar su conectividad.
3. **AuthService:** iniciar el servicio de autenticación para disponer de la emisión de tokens JWT.
4. **BookService:** iniciar el servicio de libros, notas y archivos.
5. **IAService:** iniciar el servicio de inteligencia artificial después de configurar su proveedor.
6. **MensajeService:** iniciar el servicio de comunicación en tiempo real.
7. **FastNotesService:** iniciar el servicio de notas rápidas.
8. **TaskService:** iniciar el servicio de tareas.
9. **CalendarService:** iniciar el servicio de calendario.
10. **SubscriptionService:** iniciar el servicio de suscripciones.

Este orden es una recomendación operativa para preparar las dependencias y facilitar las verificaciones. No representa una dependencia obligatoria de ejecución entre todos los microservicios.

## 8. Verificar que los servicios estén disponibles

Una vez iniciadas las aplicaciones, se debe comprobar que cada una responda correctamente.

### 8.1. Verificación de servicios HTTP

Los servicios que exponen endpoints HTTP pueden comprobarse mediante:

- Swagger UI, cuando está habilitado.
- La documentación OpenAPI generada por la aplicación.
- Solicitudes HTTP desde Postman.
- Comandos `curl`.

Ejemplo general:

```bash
curl http://localhost:PUERTO/health
```

El puerto y la ruta deben sustituirse por los configurados y expuestos por el servicio correspondiente.

### 8.2. Verificación de AuthService

Se recomienda comprobar:

- Disponibilidad de la API.
- Registro de usuarios.
- Inicio de sesión.
- Emisión de tokens JWT.
- Acceso a endpoints protegidos.

### 8.3. Verificación de BookService

Se recomienda comprobar:

- Disponibilidad de la API.
- Conexión con PostgreSQL.
- Consulta y creación de libros.
- Administración de notas.
- Administración de archivos adjuntos.
- Funcionamiento de la caché cuando Redis está disponible.

### 8.4. Verificación de IAService

Se recomienda comprobar:

- Disponibilidad de la API.
- Conexión con PostgreSQL.
- Creación y consulta de conversaciones.
- Envío de consultas al proveedor de IA.
- Registro de mensajes y métricas de consumo.

### 8.5. Verificación de MensajeService

Se recomienda comprobar:

- Disponibilidad de la API.
- Autenticación mediante JWT.
- Negociación de SignalR.
- Establecimiento de conexión WebSocket.
- Invocación de métodos del Hub.
- Recepción de eventos de mensajería.

### 8.6. Verificación de servicios complementarios

Para FastNotesService, TaskService, CalendarService y SubscriptionService se deben comprobar las operaciones documentadas en sus respectivas APIs.

Las pruebas deben considerar tanto las respuestas HTTP como la persistencia de los datos y las restricciones de acceso por usuario.

## 9. Ejecución durante el desarrollo

Los microservicios son aplicaciones independientes. Por ello, pueden ejecutarse en terminales diferentes durante el desarrollo.

Una organización posible es:

```text
Terminal 1: PostgreSQL
Terminal 2: Redis
Terminal 3: AuthService
Terminal 4: BookService
Terminal 5: IAService
Terminal 6: MensajeService
Terminal 7: FastNotesService
Terminal 8: TaskService
Terminal 9: CalendarService
Terminal 10: SubscriptionService
```

Esta distribución facilita identificar errores de ejecución, revisar los registros de cada aplicación y reiniciar individualmente los servicios cuando sea necesario.

## 10. Consideraciones importantes

- Cada microservicio debe ejecutarse con su propia configuración.
- Las bases de datos PostgreSQL son independientes entre servicios.
- Redis es una infraestructura compartida y solamente debe configurarse en los servicios que lo utilizan.
- AuthService debe estar disponible para obtener tokens JWT válidos durante las pruebas de los endpoints protegidos.
- IAService requiere una configuración válida del proveedor externo de inteligencia artificial.
- MensajeService necesita mantener disponible su infraestructura de comunicación en tiempo real.
- Los puertos y puntos de entrada deben corresponder a la configuración real de cada aplicación.
- Las credenciales y claves privadas no deben publicarse en GitHub.
- La ejecución local de los servicios no implica que el sistema esté desplegado en un entorno de producción.

## 11. Estado de ejecución del proyecto

NootraBack cuenta con ocho microservicios backend implementados, desarrollados con Python/FastAPI y C#/ASP.NET Core 8.

La ejecución independiente de los servicios permite desarrollar, verificar y mantener cada componente sin concentrar toda la lógica del sistema en una única aplicación.

El frontend de Nootra, previsto para desarrollarse con React, permanece pendiente. Por lo tanto, la ejecución descrita en esta página corresponde exclusivamente al backend.