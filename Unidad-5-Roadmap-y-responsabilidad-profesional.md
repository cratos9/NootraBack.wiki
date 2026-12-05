# Unidad 5. Roadmap y responsabilidad profesional

## 1. Introducción

La quinta unidad aborda la evolución tecnológica de Nootra y la responsabilidad profesional que debe orientar su desarrollo, implementación, operación y mantenimiento.

Nootra cuenta con un backend compuesto por ocho servicios independientes, desarrollado mediante tecnologías como ASP.NET Core, FastAPI, PostgreSQL y Redis. Su propósito es ofrecer herramientas digitales que faciliten la organización académica de los estudiantes.

Aunque el backend se encuentra desarrollado, todavía existen etapas necesarias para convertirlo en una plataforma completamente operativa e integrada. Por esta razón, se establece un roadmap dividido en tres fases:

1. Consolidación y puesta en operación.
2. Expansión e integración tecnológica.
3. Inteligencia y evolución continua.

Además, se identifican cuatro ámbitos de responsabilidad profesional: seguridad, privacidad, cumplimiento y ética.

## 2. Objetivo

Establecer una propuesta de evolución tecnológica para Nootra mediante tres fases de desarrollo, considerando las medidas de seguridad, privacidad, cumplimiento y responsabilidad ética necesarias durante el crecimiento y mantenimiento de la plataforma.

## 3. Estado actual del proyecto

El punto de partida del roadmap es el backend desarrollado durante el proyecto integrador.

Nootra está organizado en ocho servicios independientes:

| Servicio | Responsabilidad |
|---|---|
| AuthService | Autenticación, administración de cuentas y seguridad de acceso. |
| BookService | Administración de libros, notas y archivos adjuntos. |
| IAService | Administración de conversaciones y consultas a inteligencia artificial. |
| MensajeService | Comunicación entre usuarios mediante mensajería. |
| FastNotesService | Administración de notas rápidas. |
| TaskService | Administración de tareas académicas. |
| CalendarService | Administración de eventos y actividades del calendario. |
| SubscriptionService | Administración de planes, suscripciones y transacciones simuladas. |

La arquitectura utiliza PostgreSQL para la persistencia de información y Redis como infraestructura compartida para los servicios que requieren almacenamiento temporal o mecanismos de caché.

El desarrollo del backend permite establecer una base técnica para continuar con la integración de las funcionalidades y la evolución de la plataforma.

Sin embargo, el desarrollo de los servicios no representa por sí mismo una puesta en producción. Todavía deben realizarse actividades de despliegue, configuración, supervisión y preparación de la interfaz de usuario.

## 4. Roadmap de evolución tecnológica

La evolución de Nootra se organiza en tres fases progresivas. Cada una tiene objetivos y actividades particulares, así como un resultado esperado que permite identificar su avance.

### 4.1. Fase 1: Consolidación y puesta en operación

**Objetivo:**

Preparar la versión actual de Nootra para su despliegue y garantizar que sus servicios funcionen de manera estable en un entorno operativo.

Esta fase busca llevar el backend terminado a un entorno accesible, conservar la separación de responsabilidades entre servicios y establecer mecanismos básicos de supervisión y recuperación.

**Actividades principales:**

- Desplegar los ocho servicios de Nootra en un servidor, conservando su arquitectura independiente.
- Configurar PostgreSQL para mantener las bases de datos separadas por servicio y Redis como infraestructura compartida.
- Configurar variables de entorno y secretos para evitar almacenar credenciales directamente en el código fuente.
- Implementar respaldos periódicos de las bases de datos.
- Establecer procedimientos para restaurar la información ante posibles fallos.
- Incorporar registros de errores y eventos relevantes para facilitar el diagnóstico de problemas.
- Verificar que los mecanismos de autenticación, autorización y validación continúen funcionando en el entorno desplegado.
- Documentar los procedimientos de instalación, ejecución y mantenimiento.

**Resultado esperado:**

Una versión desplegada y funcional de Nootra, con servicios accesibles, configuración controlada y procedimientos básicos de respaldo y supervisión.

### 4.2. Fase 2: Expansión e integración tecnológica

**Objetivo:**

Ampliar las capacidades de Nootra y fortalecer la comunicación entre sus servicios para soportar un mayor volumen de información y usuarios.

En esta fase se busca evolucionar de una plataforma con servicios funcionales a un ecosistema integrado, incorporando una interfaz de usuario y mecanismos que faciliten su mantenimiento.

**Actividades principales:**

- Incorporar un cliente web desarrollado con React para consumir las API existentes.
- Integrar progresivamente los módulos de autenticación, libros, inteligencia artificial, mensajería, tareas, calendario y notas rápidas.
- Implementar mecanismos de monitoreo para conocer el estado de los servicios y detectar interrupciones.
- Automatizar la integración y entrega continua (CI/CD), de manera que los cambios puedan verificarse antes de publicarse.
- Mejorar el manejo de errores y los tiempos de respuesta mediante el uso adecuado de caché y consultas optimizadas.
- Establecer políticas de versionado de API para reducir problemas de compatibilidad.
- Incorporar pruebas automatizadas en los procesos de integración y despliegue.

**Resultado esperado:**

Una plataforma integrada, con una interfaz de usuario funcional, servicios coordinados y un proceso de actualización más controlado.

### 4.3. Fase 3: Inteligencia y evolución continua

**Objetivo:**

Transformar Nootra en una plataforma capaz de aprovechar la información generada durante su utilización para ofrecer herramientas más inteligentes y mejorar la experiencia académica.

Esta fase considera tecnologías que permitan relacionar la información de los diferentes módulos, automatizar tareas y proporcionar asistencia adaptada a las necesidades de los usuarios.

**Actividades principales:**

- Ampliar las capacidades de inteligencia artificial para apoyar la organización, consulta y comprensión de información académica.
- Incorporar mecanismos de análisis de actividad que permitan generar estadísticas personales de productividad.
- Explorar modelos semánticos que relacionen tareas, eventos, notas y libros para facilitar búsquedas contextuales.
- Evaluar el uso de servicios en la nube y contenedores para mejorar la escalabilidad y facilitar la administración de los servicios.
- Incorporar herramientas de análisis automatizado de código, dependencias y vulnerabilidades.
- Evaluar mecanismos de recomendación que ayuden a organizar actividades sin tomar decisiones importantes de manera completamente automatizada.
- Mantener un ciclo permanente de retroalimentación, mantenimiento y mejora de las funcionalidades.

**Resultado esperado:**

Una plataforma académica más inteligente, con capacidades de análisis y asistencia, manteniendo el control del usuario sobre sus datos y decisiones.

### 4.4. Resumen del roadmap

| Fase | Enfoque | Resultado esperado |
|---|---|---|
| 1. Consolidación y puesta en operación | Despliegue, configuración, respaldos y supervisión. | Backend desplegado y estable. |
| 2. Expansión e integración tecnológica | Interfaz web, integración, monitoreo y automatización. | Plataforma integrada y funcional. |
| 3. Inteligencia y evolución continua | IA, análisis de actividad y herramientas inteligentes. | Plataforma académica con capacidades avanzadas de asistencia. |

Las fases representan una propuesta de evolución. Su ejecución deberá realizarse progresivamente, considerando los recursos disponibles, las necesidades de los usuarios y los resultados obtenidos durante cada etapa.

## 5. Responsabilidad profesional en el desarrollo de Nootra

La responsabilidad profesional comprende las obligaciones que deben considerarse durante el diseño, desarrollo, implementación y mantenimiento de un sistema de software.

No se limita a conseguir que las funcionalidades operen correctamente. También implica proteger la información de los usuarios, prevenir accesos no autorizados, cumplir con las disposiciones aplicables y evitar comportamientos que puedan perjudicar a las personas.

En Nootra se identifican cuatro ámbitos principales:

- **Seguridad:** establecer reglas verificables, controles de acceso y registros de auditoría.
- **Privacidad:** proteger los datos personales mediante cifrado, minimización de información y acceso restringido.
- **Cumplimiento:** respetar las disposiciones legales y las políticas aplicables al sistema.
- **Ética profesional:** evitar decisiones automatizadas perjudiciales, sesgos y usos inadecuados de la información.

Estos ámbitos son especialmente relevantes porque la plataforma administra cuentas de usuario, información de perfil, contenido académico, conversaciones y otros datos asociados con la actividad de los estudiantes.

## 6. Matriz de responsabilidad profesional

La siguiente matriz identifica los principales riesgos relacionados con el uso de Nootra, los mecanismos que ya forman parte del backend y las medidas propuestas para fortalecer la responsabilidad profesional durante las siguientes fases del roadmap.

| Ámbito | Riesgo identificado | Medidas actuales | Medidas propuestas |
|---|---|---|---|
| Seguridad | Acceso no autorizado a cuentas, robo de credenciales, uso indebido de sesiones o manipulación de solicitudes. | Autenticación mediante JWT, contraseñas protegidas con BCrypt, revocación de identificadores de tokens mediante Redis y validación de solicitudes. | Mantener pruebas de autorización, configurar HTTPS en el despliegue, proteger secretos mediante variables de entorno, registrar eventos relevantes y realizar revisiones periódicas de vulnerabilidades. |
| Privacidad | Exposición de información personal, conversaciones, notas y contenido académico. | Cifrado AES-GCM para determinados campos del perfil y protección de contraseñas mediante BCrypt. | Elaborar un aviso de privacidad, limitar la recopilación de datos, definir periodos de conservación, restringir accesos por usuario y establecer procedimientos para atender solicitudes relacionadas con los datos personales. |
| Cumplimiento | Tratamiento de datos personales sin información suficiente para los usuarios o sin controles adecuados. | Separación de bases de datos por servicio y mecanismos de protección implementados en el backend. | Identificar las disposiciones legales aplicables, documentar las finalidades del tratamiento, establecer políticas de conservación y eliminación de información y mantener evidencia de las medidas de seguridad. |
| Ética profesional | Uso de información académica sin autorización, recomendaciones automatizadas inadecuadas o generación de contenido incorrecto mediante inteligencia artificial. | Separación de responsabilidades entre servicios y consumo de funcionalidades de inteligencia artificial mediante un servicio específico. | Informar cuándo una respuesta es generada por inteligencia artificial, evitar utilizar información personal para fines distintos a los comunicados, permitir que el usuario conserve el control de sus decisiones y revisar posibles resultados sesgados o perjudiciales. |

### 6.1. Seguridad

La seguridad de Nootra debe garantizar que cada usuario pueda acceder únicamente a los recursos que le corresponden.

Para ello, el sistema utiliza:

- Autenticación basada en JWT.
- Contraseñas almacenadas mediante BCrypt.
- Mecanismos de revocación de tokens apoyados en Redis.
- Cifrado AES-GCM para determinados datos personales del perfil.
- Validaciones de acceso y pertenencia de recursos en los servicios correspondientes.

Como medidas de evolución, se propone reforzar la protección de las comunicaciones mediante HTTPS, realizar respaldos controlados, supervisar los registros de actividad y ejecutar pruebas periódicas de seguridad.

Estas medidas permitirán reducir el riesgo de accesos indebidos y pérdida de información.

### 6.2. Privacidad

Nootra administra información que puede identificar directamente a sus usuarios o revelar aspectos de su actividad académica.

Por esta razón, el tratamiento de los datos debe limitarse a las finalidades necesarias para proporcionar las funcionalidades de la plataforma.

Se propone implementar un aviso de privacidad que explique:

- Qué información se recopila.
- Para qué se utiliza.
- Durante cuánto tiempo se conserva.
- Qué servicios pueden procesarla.
- Qué mecanismos tienen los usuarios para ejercer sus derechos sobre ella.

También deberán establecerse políticas para eliminar información cuando deje de ser necesaria, evitar que los servicios accedan a datos que no requieren y proteger la información transmitida hacia servicios externos, especialmente cuando se utilicen funcionalidades de inteligencia artificial.

### 6.3. Cumplimiento

Debido a que Nootra se desarrolla en México, debe considerarse la legislación mexicana en materia de protección de datos personales.

Como referencia principal se identifica la Ley Federal de Protección de Datos Personales en Posesión de los Particulares, publicada el 20 de marzo de 2025.

Entre los aspectos que deben considerarse para la operación de Nootra se encuentran:

- Informar a los usuarios sobre las finalidades del tratamiento de sus datos mediante un aviso de privacidad.
- Recopilar únicamente la información necesaria para las funcionalidades ofrecidas.
- Establecer medidas administrativas, técnicas y físicas para proteger los datos personales.
- Mantener controles que permitan prevenir accesos, modificaciones o usos no autorizados.
- Definir procedimientos para atender incidentes de seguridad y las obligaciones de comunicación que correspondan.

El cumplimiento debe considerarse desde el diseño del sistema y no únicamente cuando la plataforma se encuentre en operación.

La aplicación concreta de estas obligaciones deberá determinarse considerando quién opera Nootra, qué datos trata y en qué condiciones se ofrece el servicio. Por tanto, esta sección establece una orientación de cumplimiento y no representa una certificación legal de la plataforma.

### 6.4. Ética profesional

La responsabilidad ética implica considerar las consecuencias que puede tener el uso de Nootra sobre sus estudiantes.

En particular, esta responsabilidad resulta importante en las funcionalidades que utilizan inteligencia artificial. Las respuestas generadas pueden contener errores, interpretaciones incorrectas o recomendaciones que no se ajusten a las necesidades del estudiante.

Por ello, la inteligencia artificial debe funcionar como una herramienta de apoyo y no como una autoridad que sustituya el criterio del usuario.

También deben evitarse prácticas como:

- Utilizar conversaciones o contenido personal para propósitos distintos a los informados.
- Generar recomendaciones discriminatorias.
- Presentar resultados automatizados como si fueran necesariamente correctos.
- Tomar decisiones importantes sobre el usuario sin su conocimiento o participación.
- Ocultar que determinada respuesta fue generada mediante inteligencia artificial.

Estas consideraciones se relacionan con los principios de los códigos de ética profesional de ACM e IEEE, que destacan la responsabilidad de los profesionales del software respecto a la calidad, la seguridad, la privacidad y las consecuencias de los sistemas que desarrollan.

## 7. Tecnologías para la evolución del sistema

Durante las tres fases del roadmap se consideran diferentes tecnologías y prácticas que pueden fortalecer la arquitectura actual.

| Tecnología o práctica | Aplicación propuesta |
|---|---|
| React | Desarrollo de la interfaz web para consumir las API del backend. |
| CI/CD | Automatización de procesos de integración, verificación y publicación. |
| Monitoreo | Supervisión del estado de los servicios y detección de interrupciones. |
| Pruebas automatizadas | Verificación de funcionalidades antes de integrar o publicar cambios. |
| Contenedores | Evaluación de alternativas para facilitar la administración y ejecución de servicios. |
| Servicios en la nube | Evaluación de infraestructura para mejorar disponibilidad y escalabilidad. |
| Análisis de vulnerabilidades | Identificación de problemas en código y dependencias. |
| Inteligencia artificial | Ampliación de las herramientas de asistencia académica. |
| Modelos semánticos | Relación contextual entre tareas, eventos, notas y libros. |

La incorporación de estas tecnologías deberá justificarse de acuerdo con las necesidades reales del sistema. No se considera necesario adoptar todas las herramientas al mismo tiempo ni sustituir componentes que ya cumplen adecuadamente su responsabilidad.

## 8. Riesgos remanentes y consideraciones futuras

Aunque el backend de Nootra se encuentra desarrollado, existen riesgos y actividades pendientes que deben considerarse antes de su operación a mayor escala.

| Riesgo o pendiente | Consecuencia potencial | Acción recomendada |
|---|---|---|
| Ausencia de despliegue operativo | Los servicios no están disponibles para usuarios finales en un entorno de producción. | Completar la primera fase del roadmap. |
| Falta de interfaz web integrada | Los usuarios no cuentan todavía con una experiencia de uso unificada. | Desarrollar el cliente web e integrar las API. |
| Dependencia de servicios externos de IA | Una interrupción del proveedor puede afectar las consultas de inteligencia artificial. | Mantener manejo de errores y evaluar alternativas de disponibilidad. |
| Necesidad de respaldos y recuperación | Una falla de infraestructura podría ocasionar pérdida de información. | Establecer respaldos y procedimientos de restauración. |
| Evolución de dependencias | Las actualizaciones pueden introducir incompatibilidades o vulnerabilidades. | Revisar periódicamente dependencias y ejecutar pruebas. |
| Tratamiento de datos personales | Un manejo inadecuado puede afectar la privacidad de los estudiantes. | Formalizar políticas de privacidad, conservación y eliminación. |
| Respuestas incorrectas de IA | El usuario podría interpretar información generada como si fuera completamente confiable. | Informar las limitaciones de la IA y conservar el criterio humano. |

La identificación de estos riesgos permite establecer prioridades para la evolución del sistema y evita considerar que la finalización del desarrollo equivale a la ausencia de problemas futuros.

## 9. Conclusiones

La propuesta de evolución tecnológica permite establecer una dirección para el crecimiento de Nootra a partir de la arquitectura backend desarrollada durante el proyecto integrador.

Las tres fases propuestas permiten organizar el trabajo futuro de manera progresiva. La primera se enfoca en preparar los servicios para su operación; la segunda busca integrar las funcionalidades mediante una interfaz web y mecanismos de automatización; finalmente, la tercera plantea incorporar capacidades inteligentes que mejoren la organización y asistencia académica.

Por otra parte, la responsabilidad profesional demuestra que el desarrollo de software no debe evaluarse únicamente por el funcionamiento de sus operaciones. También es necesario considerar la protección de los datos personales, la seguridad de las cuentas, el cumplimiento de las disposiciones aplicables y las consecuencias éticas de las funcionalidades implementadas.

En particular, el uso de inteligencia artificial requiere mantener al usuario como responsable de sus decisiones, informar sobre las limitaciones de las respuestas generadas y evitar el tratamiento inadecuado de información personal.

En conclusión, Nootra cuenta con una base backend desarrollada y una propuesta de evolución que permite orientar sus siguientes etapas. La aplicación de las medidas de responsabilidad profesional será fundamental para que su crecimiento sea seguro, sostenible y centrado en las necesidades de los estudiantes.

## 10. Relación con las unidades anteriores

La quinta unidad complementa los resultados obtenidos durante las cuatro unidades anteriores:

| Unidad | Aplicación en Nootra |
|---|---|
| Unidad 1. Especificación formal | Se definieron 30 operaciones mediante notación Z para describir estados, condiciones previas y posteriores. |
| Unidad 2. Ingeniería de sala limpia | Se desarrollaron especificaciones funcionales y casos de prueba para verificar operaciones de AuthService. |
| Unidad 3. Ingeniería basada en componentes | Se identificaron los ocho servicios, sus responsabilidades, interfaces e interacciones. |
| Unidad 4. Reingeniería de software | Se analizó la evolución desde la versión monolítica anterior hacia una arquitectura backend basada en servicios independientes. |
| Unidad 5. Roadmap y responsabilidad profesional | Se establecieron tres fases de evolución y medidas relacionadas con seguridad, privacidad, cumplimiento y ética. |

De esta manera, las cinco unidades forman parte de un mismo proceso de ingeniería de software: desde la especificación del comportamiento hasta la propuesta de evolución responsable del producto.