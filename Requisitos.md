# Requisitos del entorno

## 1. Introducción

NootraBack está desarrollado como un conjunto de microservicios independientes que utilizan diferentes tecnologías de backend y persistencia.

Para instalar y ejecutar el proyecto es necesario contar con un entorno que permita ejecutar aplicaciones desarrolladas con Python y .NET, además de proporcionar acceso a PostgreSQL y Redis.

Este documento describe las herramientas y tecnologías necesarias para preparar el entorno de desarrollo y ejecución del backend.

## 2. Arquitectura tecnológica

NootraBack utiliza dos tecnologías principales para desarrollar sus servicios:

| Tecnología | Servicios |
|---|---|
| Python y FastAPI | BookService, IAService, FastNotesService, TaskService, CalendarService y SubscriptionService |
| C# y ASP.NET Core 8 | AuthService y MensajeService |

Los servicios utilizan bases de datos PostgreSQL independientes. Redis se comparte como infraestructura entre los servicios que lo requieren.

## 3. Requisitos de software

### 3.1 Sistema operativo

El entorno de desarrollo utilizado para el proyecto es Ubuntu 20.04 LTS, ejecutado mediante Windows Subsystem for Linux (WSL).

También es necesario contar con una terminal compatible con los comandos de instalación y ejecución de las tecnologías utilizadas.

### 3.2 Python

Python es necesario para ejecutar los servicios desarrollados con FastAPI.

| Herramienta | Versión utilizada |
|---|---|
| Python | 3.13.5 |
| pip | 25.1.1 |

Las dependencias de cada servicio Python deben instalarse en su entorno correspondiente utilizando los archivos de dependencias incluidos en cada servicio.

No se debe asumir que todos los servicios tienen exactamente las mismas dependencias.

### 3.3 .NET

Los servicios AuthService y MensajeService utilizan ASP.NET Core 8.

| Herramienta | Versión utilizada |
|---|---|
| .NET SDK | 8.0.425 |
| ASP.NET Core Runtime | 8.0.31 |
| .NET Runtime | 8.0.31 |

El SDK permite compilar y ejecutar las aplicaciones durante el desarrollo.

### 3.4 PostgreSQL

PostgreSQL es el sistema de gestión de bases de datos utilizado para la persistencia de información.

Cada microservicio dispone de su propia base de datos, evitando compartir directamente las estructuras de persistencia entre servicios.

El entorno de desarrollo utiliza PostgreSQL 12.22.

La instancia debe estar disponible antes de ejecutar los servicios que dependen de ella.

### 3.5 Redis

Redis se utiliza como infraestructura compartida para los servicios que implementan mecanismos de caché u otras operaciones temporales.

| Herramienta | Versión utilizada |
|---|---|
| Redis Server | 8.0.6 |
| Redis CLI | 8.0.6 |

Redis debe estar disponible y configurado para los servicios que lo utilizan.

No todos los microservicios dependen de Redis.

### 3.6 Git

Git se utiliza para el control de versiones y la administración del código fuente.

| Herramienta | Versión utilizada |
|---|---|
| Git | 2.25.1 |

El repositorio principal del proyecto se encuentra en:

https://github.com/cratos9/NootraBack

## 4. Herramientas complementarias

Además de los componentes principales, durante el desarrollo y la validación del backend se utilizan las siguientes herramientas:

| Herramienta | Propósito |
|---|---|
| Visual Studio Code | Edición y administración del código fuente. |
| Postman | Pruebas manuales de las API REST. |
| Swagger UI | Consulta y ejecución de endpoints documentados mediante OpenAPI. |
| Terminal de Ubuntu | Instalación, configuración y ejecución de servicios. |
| Git | Control de versiones. |

## 5. Requisitos de conectividad

Para ejecutar correctamente los servicios es necesario configurar la comunicación con las dependencias correspondientes.

### 5.1 PostgreSQL

Cada servicio debe disponer de una cadena de conexión que apunte a su propia base de datos.

La cadena de conexión debe contener los datos necesarios para establecer la conexión:

- Host.
- Puerto.
- Nombre de la base de datos.
- Usuario.
- Contraseña.

El valor debe configurarse mediante los mecanismos de configuración propios de cada servicio.

### 5.2 Redis

Los servicios que utilizan Redis necesitan una dirección de conexión válida.

La configuración debe permitir que el servicio acceda a la instancia compartida.

### 5.3 Servicios externos

IAService requiere conectividad con OpenRouter para realizar solicitudes al proveedor de inteligencia artificial.

La integración utiliza OpenRouter Free. La disponibilidad de esta funcionalidad depende de la conectividad y de la configuración válida de las credenciales correspondientes.

AuthService requiere conectividad con un servidor SMTP para las operaciones de correo electrónico relacionadas con la recuperación de contraseña.

## 6. Configuración de seguridad

Las credenciales y claves utilizadas por los servicios no deben incluirse directamente en el código fuente ni publicarse en el repositorio.

La configuración debe realizarse mediante variables de entorno, archivos locales de configuración o mecanismos de secretos compatibles con cada tecnología.

Entre los valores que requieren protección se encuentran:

- Cadenas de conexión de PostgreSQL.
- Claves de firma JWT.
- Claves de cifrado.
- Credenciales SMTP.
- Credenciales de acceso a proveedores externos.

Los valores reales deben proporcionarse durante la configuración del entorno.

## 7. Consideraciones de instalación

Antes de ejecutar NootraBack se recomienda verificar que:

1. Python y pip estén disponibles.
2. El SDK de .NET 8 esté instalado.
3. PostgreSQL esté instalado y en ejecución.
4. Redis esté disponible para los servicios que lo utilizan.
5. El repositorio se encuentre descargado.
6. Las dependencias de cada servicio estén instaladas.
7. Las variables de configuración estén definidas.
8. Las bases de datos requeridas estén creadas y accesibles.

La instalación y configuración detallada de cada componente se describe en las páginas correspondientes de esta Wiki.

## 8. Entorno utilizado durante el desarrollo

El entorno de referencia utilizado para el desarrollo de NootraBack cuenta con las siguientes versiones:

| Componente | Versión |
|---|---|
| Sistema operativo | Ubuntu 20.04.6 LTS |
| Arquitectura | x86_64 |
| Git | 2.25.1 |
| Python | 3.13.5 |
| pip | 25.1.1 |
| .NET SDK | 8.0.425 |
| ASP.NET Core Runtime | 8.0.31 |
| .NET Runtime | 8.0.31 |
| PostgreSQL | 12.22 |
| Redis Server | 8.0.6 |
| curl | 7.68.0 |

Estas versiones describen el entorno de referencia utilizado durante el desarrollo. No representan necesariamente las versiones mínimas compatibles con todos los servicios.

## 9. Consideraciones finales

NootraBack requiere un entorno que permita ejecutar aplicaciones Python y .NET, mantener bases de datos PostgreSQL independientes y proporcionar acceso a Redis cuando corresponda.

La configuración correcta de las dependencias y variables de entorno es necesaria para que los microservicios puedan iniciar y comunicarse con sus recursos externos.

La preparación del entorno constituye el primer paso para instalar, ejecutar y verificar el backend de Nootra.