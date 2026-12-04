# Introducción

## 1.1 ¿Qué es Nootra?

Nootra es una plataforma integral de productividad y organización académica dirigida a estudiantes. Su propósito es reunir en un mismo entorno digital herramientas que normalmente se encuentran distribuidas entre distintas aplicaciones, como la administración de materiales de estudio, la organización de actividades, la planificación de fechas importantes, la comunicación y la asistencia mediante inteligencia artificial.

La plataforma busca ofrecer un espacio de trabajo académico unificado, en el que los estudiantes puedan organizar, almacenar, consultar, compartir y aprovechar su información sin depender de múltiples herramientas independientes.

Nootra se concibe como un producto modular. Cada área funcional tiene una responsabilidad definida y se encuentra respaldada por servicios especializados que conforman su infraestructura backend.

## 1.2 Problemática

Durante un ciclo académico, los estudiantes realizan actividades que requieren distintas herramientas digitales: utilizan aplicaciones para guardar apuntes, organizar libros, registrar pendientes, consultar fechas, compartir archivos y comunicarse con otras personas.

Cuando estas actividades se administran mediante plataformas independientes, la información queda fragmentada y el estudiante necesita alternar constantemente entre diferentes aplicaciones para mantener organizadas sus actividades.

Nootra surge como una propuesta para atender esta problemática mediante la centralización de las principales herramientas de productividad académica.

En lugar de limitarse a resolver una necesidad específica, el sistema busca integrar distintas áreas relacionadas con la vida académica del estudiante, manteniendo una separación funcional que permita administrar cada una de manera independiente.

## 1.3 Objetivo general

Desarrollar una plataforma integral de productividad académica que permita a los estudiantes centralizar la organización de sus actividades, la administración de información de estudio, la comunicación y el acceso a herramientas de asistencia mediante inteligencia artificial, utilizando una arquitectura modular que facilite el mantenimiento y la evolución del sistema.

## 1.4 Objetivos específicos

- Proporcionar mecanismos de registro, autenticación y administración de cuentas de usuario.
- Facilitar la organización y consulta de libros, notas y material relacionado con el estudio.
- Incorporar herramientas para registrar, organizar y dar seguimiento a tareas y actividades pendientes.
- Permitir la administración de eventos y fechas relevantes mediante un calendario.
- Proporcionar mecanismos de comunicación entre usuarios, incluyendo conversaciones y transferencia de archivos.
- Incorporar un servicio de inteligencia artificial que permita mantener conversaciones y realizar consultas.
- Ofrecer herramientas para la captura rápida de información mediante notas breves.
- Administrar los planes de suscripción y los recursos asociados a cada modalidad del producto.
- Mantener una arquitectura modular que permita desarrollar y evolucionar las áreas funcionales de manera independiente.

## 1.5 Usuarios y escenarios de uso

El usuario principal de Nootra es el estudiante. La plataforma está diseñada para acompañar distintas actividades que se presentan durante un ciclo académico.

Entre los escenarios de uso contemplados se encuentran:

| Escenario | Descripción |
|---|---|
| Organización personal | Registrar y conservar información académica para consultarla posteriormente. |
| Gestión del estudio | Organizar libros, notas y materiales relacionados con las asignaturas o periodos académicos. |
| Seguimiento de compromisos | Administrar tareas pendientes y consultar eventos o fechas importantes. |
| Comunicación | Establecer contactos, mantener conversaciones e intercambiar mensajes o archivos. |
| Asistencia con IA | Realizar consultas mediante conversaciones con un servicio de inteligencia artificial. |
| Administración de recursos | Consultar y gestionar los aspectos relacionados con los planes y suscripciones de la plataforma. |

## 1.6 Alcance funcional

El alcance de Nootra supera las 150 funcionalidades distribuidas entre sus diferentes áreas. El producto no se limita a operaciones básicas de creación, consulta, actualización y eliminación de registros; contempla procesos y responsabilidades que permiten integrar las distintas necesidades académicas del usuario.

Los principales módulos funcionales son:

| Módulo | Responsabilidad |
|---|---|
| Usuarios y autenticación | Registro, acceso, administración de cuentas, perfiles y protección de identidad. |
| Libros | Organización y administración de libros y recursos de estudio. |
| Notas | Creación y administración de información escrita vinculada al estudio. |
| Notas rápidas | Captura y consulta ágil de información breve. |
| Tareas | Organización y seguimiento de actividades pendientes y compromisos académicos. |
| Calendario | Administración y consulta de eventos y fechas relevantes. |
| Comunicación y chat | Contactos, conversaciones, mensajes y estados de entrega y lectura. |
| Archivos y adjuntos | Administración e intercambio de archivos relacionados con las funciones de la plataforma. |
| Inteligencia artificial | Conversaciones y asistencia mediante un proveedor externo de modelos de IA. |
| Suscripciones | Administración de planes y aspectos relacionados con las suscripciones. |

Esta descripción representa el alcance funcional general del producto. Los contratos, endpoints, validaciones y comportamientos específicos se documentan en las páginas correspondientes a cada servicio.

## 1.7 Organización del backend

El backend de Nootra está organizado en ocho servicios independientes. Cada uno tiene una responsabilidad funcional delimitada y forma parte del mismo producto.

| Servicio | Área funcional | Responsable |
|---|---|---|
| AuthService | Autenticación, usuarios y seguridad de cuenta. | Miguel Angel Quiroz Hernandez |
| BookService | Libros y notas de estudio. | Miguel Angel Quiroz Hernandez |
| IAService | Asistencia y conversaciones con inteligencia artificial. | Miguel Angel Quiroz Hernandez |
| MensajeService | Contactos, conversaciones y mensajería. | Miguel Angel Quiroz Hernandez |
| CalendarService | Calendario y eventos. | Jesús Rafael Contreras Gálvez |
| TaskService | Tareas y seguimiento de actividades. | Jesús Rafael Contreras Gálvez |
| FastNotesService | Notas rápidas. | Jesús Rafael Contreras Gálvez |
| SubscriptionService | Planes y suscripciones. | Jesús Rafael Contreras Gálvez |

Los ocho servicios forman parte del backend de Nootra. La distribución de responsabilidades permite separar el desarrollo y mantenimiento de cada área, sin perder la visión integral del producto.

## 1.8 Estado actual del proyecto

El estado declarado del proyecto contempla la finalización del backend de Nootra al 100%. Los ocho servicios que lo componen se encuentran desarrollados y forman parte del alcance de entrega.

El frontend, previsto para desarrollarse con React, permanece pendiente. Por esta razón, el estado actual del proyecto se concentra en la implementación del lado del servidor: lógica de negocio, servicios, persistencia de información y APIs.

| Componente | Estado |
|---|---|
| Backend | Finalizado al 100%. |
| AuthService | Finalizado. |
| BookService | Finalizado. |
| IAService | Finalizado. |
| MensajeService | Finalizado. |
| CalendarService | Finalizado. |
| TaskService | Finalizado. |
| FastNotesService | Finalizado. |
| SubscriptionService | Finalizado. |
| Frontend React | Pendiente de desarrollo. |

La finalización del backend representa una etapa importante del proyecto, pero no significa que el producto completo se encuentre listo para su uso final. La construcción de la interfaz y su integración con los servicios forman parte de las etapas posteriores.

## 1.9 Organización de la documentación

Esta Wiki documenta Nootra desde una perspectiva técnica y funcional. Su contenido se organiza para facilitar la comprensión del sistema y permitir que cada componente pueda consultarse de manera independiente.

La documentación contempla los siguientes aspectos:

- Descripción general y objetivos del producto.
- Arquitectura y organización del repositorio.
- Responsabilidades y funcionamiento de los ocho servicios.
- Tecnologías y herramientas utilizadas.
- Requisitos e instrucciones de instalación.
- Configuración de variables de entorno y servicios externos.
- Administración de bases de datos y migraciones.
- Mecanismos de seguridad y protección de información.
- Procedimientos de ejecución y verificación.
- Evolución del proyecto y trabajo académico realizado.

Los detalles específicos de cada API se mantienen en la documentación correspondiente a su servicio, evitando duplicar contratos y definiciones técnicas en las páginas generales.

---

**Nootra**  
*Plataforma integral de productividad y organización académica.*