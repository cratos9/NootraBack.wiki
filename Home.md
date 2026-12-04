# Nootra — Wiki del Backend

Bienvenido a la documentación técnica de **Nootra**, un sistema orientado a estudiantes que integra diferentes herramientas y servicios para la organización de actividades académicas y la gestión de información personal.

Esta Wiki documenta la arquitectura, los servicios, la configuración, los procesos de instalación, las decisiones de ingeniería y la evolución del backend de Nootra.

El proyecto está desarrollado mediante una arquitectura distribuida en microservicios, utilizando tecnologías de .NET y Python, con PostgreSQL como sistema de persistencia y Redis como infraestructura compartida.

---

## 1. Estado del proyecto

| Componente | Estado |
|---|---|
| Backend | Completado |
| Microservicios | Implementados |
| Persistencia con PostgreSQL | Implementada |
| Infraestructura compartida con Redis | Implementada |
| Autenticación mediante JWT | Implementada |
| Documentación de APIs | Disponible por servicio |
| Frontend | Pendiente |
| Despliegue en producción | Pendiente |

> **Alcance de esta documentación:** esta Wiki describe el backend implementado. No representa funcionalidades de interfaz gráfica ni procesos de despliegue que todavía no se hayan realizado.

---

## 2. Arquitectura general

Nootra está organizado en ocho microservicios independientes. Cada servicio mantiene una responsabilidad funcional delimitada y utiliza su propia base de datos PostgreSQL.

La arquitectura combina dos tecnologías principales:

- **ASP.NET Core con .NET 8:** utilizado en los servicios de autenticación y mensajería.
- **Python con FastAPI:** utilizado en los servicios de libros, inteligencia artificial, notas rápidas, tareas, calendario y suscripciones.

La infraestructura de Redis es compartida entre los servicios que requieren mecanismos de almacenamiento temporal o caché.

### Microservicios

| Servicio | Tecnología | Responsabilidad |
|---|---|---|
| AuthService | ASP.NET Core / .NET 8 | Autenticación, administración de cuentas y seguridad de usuarios. |
| BookService | FastAPI | Gestión de libros, notas y archivos adjuntos. |
| IAService | FastAPI | Gestión de conversaciones e interacción con un proveedor de inteligencia artificial. |
| MensajeService | ASP.NET Core / .NET 8 | Comunicación y mensajería en tiempo real. |
| FastNotesService | FastAPI | Administración de notas rápidas. |
| TaskService | FastAPI | Administración de tareas. |
| CalendarService | FastAPI | Administración de eventos del calendario. |
| SubscriptionService | FastAPI | Administración de planes, suscripciones, métodos de pago y transacciones simuladas. |

### Infraestructura

- **PostgreSQL:** almacenamiento persistente, con bases de datos independientes por servicio.
- **Redis:** infraestructura compartida para operaciones temporales y mecanismos de caché.
- **JWT:** mecanismo de autenticación y transmisión de identidad entre servicios.
- **Entity Framework Core:** ORM utilizado por los servicios desarrollados en .NET.
- **SQLAlchemy:** ORM utilizado por los servicios desarrollados en Python.
- **Alembic:** administración de migraciones de bases de datos en los servicios FastAPI.

---

## 3. Documentación de servicios

Cada microservicio cuenta con documentación específica sobre su funcionamiento, responsabilidades, endpoints, modelos de datos, validaciones y mecanismos de seguridad.

| Servicio | Documentación |
|---|---|
| AuthService | [AuthService](AuthService) |
| BookService | [BookService](BookService) |
| IAService | [IAService](IAService) |
| MensajeService | [MensajeService](MensajeService) |
| FastNotesService | [FastNotesService](FastNotesService) |
| TaskService | [TaskService](TaskService) |
| CalendarService | [CalendarService](CalendarService) |
| SubscriptionService | [SubscriptionService](SubscriptionService) |

---

## 4. Instalación y configuración

Esta sección describe los requisitos del entorno de desarrollo, la preparación de las herramientas, la configuración de variables de entorno, la creación de bases de datos y los procedimientos para ejecutar los microservicios.

- [Requisitos del entorno](Installation-and-Requirements)
- [Configuración de PostgreSQL y Redis](Database-and-Infrastructure)
- [Configuración de variables de entorno](Environment-Configuration)
- [Instalación de dependencias](Dependencies-Installation)
- [Ejecución de los microservicios](Running-Services)
- [Migraciones de bases de datos](Database-Migrations)

---

## 5. Arquitectura y decisiones técnicas

Esta sección explica la organización interna de Nootra y las decisiones tomadas durante su desarrollo.

- [Arquitectura de microservicios](Architecture)
- [Organización del repositorio](Repository-Structure)
- [Comunicación y autenticación entre servicios](Service-Communication-and-Authentication)
- [Persistencia y gestión de datos](Data-Persistence)
- [Seguridad y protección de información](Security)

---

## 6. Ingeniería de software y trazabilidad académica

La construcción de Nootra se documenta también desde los conceptos de ingeniería de software abordados durante la asignatura **Tópicos Avanzados en la Ingeniería de Software**.

Esta sección relaciona las actividades académicas con las decisiones, especificaciones y resultados del proyecto.

### Unidad 1 — Métodos formales

Documentación de la aplicación de métodos formales, especificaciones y condiciones de las operaciones del sistema.

### Unidad 2 — Ingeniería de software de sala limpia

Documentación de especificaciones funcionales, refinamientos y actividades de verificación.

### Unidad 3 — Ingeniería de software basada en componentes

Documentación del análisis del dominio, identificación de responsabilidades, arquitectura y organización de componentes.

### Unidad 4 — Reingeniería de software

Documentación del análisis del sistema anterior, la transformación de su arquitectura y la modernización del backend.

### Unidad 5 — Evolución tecnológica y responsabilidad profesional

Documentación de las propuestas de evolución, mantenimiento, seguridad, privacidad, cumplimiento y consideraciones éticas.

---

## 7. Verificación y mantenimiento

Esta sección reúne los procedimientos utilizados para comprobar el comportamiento de los servicios y mantener el proyecto.

- [Verificación de APIs](API-Verification)
- [Validación manual con Postman y Swagger](Manual-Testing)
- [Gestión de migraciones](Database-Migrations)
- [Mantenimiento y resolución de problemas](Troubleshooting)

---

## 8. Equipo de desarrollo

| Integrante | Responsabilidades |
|---|---|
| Miguel Angel Quiroz Hernandez | AuthService, BookService, IAService y MensajeService. |
| Jesús Rafael Contreras Gálvez | FastNotesService, TaskService, CalendarService y SubscriptionService. |

---

## 9. Repositorio

Código fuente:

[GitHub — NootraBack](https://github.com/cratos9/NootraBack)

La estructura del repositorio y las instrucciones para trabajar con el código se describen en las páginas correspondientes de esta Wiki.

---

## 10. Convenciones de documentación

Para mantener la documentación consistente:

- Cada microservicio se documenta de manera independiente.
- Los endpoints se describen conforme a su implementación y contrato documentado.
- Las variables sensibles se representan mediante marcadores de posición; nunca se publican credenciales reales.
- Las instrucciones de instalación distinguen entre requisitos generales y configuraciones particulares de cada servicio.
- Las funcionalidades implementadas se diferencian de las propuestas futuras.
- Las decisiones técnicas se documentan sin atribuir al sistema características que no estén respaldadas por su implementación.

---

**Nootra — Backend Documentation**

Proyecto académico de ingeniería de software.