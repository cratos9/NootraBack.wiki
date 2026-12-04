# SubscriptionService

## 1. Información general

SubscriptionService es el microservicio encargado de administrar los planes de suscripción, límites de uso, consumo de recursos y pagos simulados de Nootra.

Su propósito es controlar las capacidades disponibles para cada usuario de acuerdo con el plan contratado.

Permite consultar los planes disponibles, conocer la suscripción actual, verificar si una operación puede realizarse, registrar el consumo de recursos y administrar métodos de pago.

También incorpora un mecanismo de pagos simulados que permite representar la adquisición de planes sin realizar transacciones monetarias reales ni conectarse con instituciones bancarias.

El servicio administra los siguientes recursos:

- Consultas mensuales de inteligencia artificial.
- Cantidad máxima de libros.
- Cantidad máxima de notas por libro.
- Cantidad máxima de archivos adjuntos por nota.

FastNotesService, TaskService y CalendarService no utilizan este servicio, debido a que sus funcionalidades son gratuitas e ilimitadas.

### 1.1 Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python | Lenguaje de programación |
| FastAPI | Framework para desarrollar la API REST |
| SQLAlchemy | ORM para interactuar con PostgreSQL |
| Pydantic | Validación de datos y esquemas |
| PostgreSQL | Sistema de gestión de base de datos |
| PyJWT | Validación de tokens JWT |
| Uvicorn | Servidor ASGI |

### 1.2 Información del servicio

| Propiedad | Valor |
|---|---|
| Nombre | SubscriptionService |
| Tecnología | Python / FastAPI |
| Base de datos | `nootra_subscriptions` |
| Tablas principales | `plans`, `subscriptions`, `usage_counters`, `payment_methods`, `payment_transactions` |
| Autenticación | JWT Bearer |
| Proveedor de pagos | Simulación interna |

## 2. Funcionamiento general

SubscriptionService administra la relación entre los planes disponibles y los recursos que puede utilizar cada usuario.

El servicio consulta los límites establecidos en el plan asociado a la suscripción y los compara con los contadores de consumo registrados.

Su funcionamiento comprende las siguientes operaciones:

1. Obtener el usuario autenticado mediante JWT.
2. Consultar su suscripción y el plan asociado.
3. Obtener los límites correspondientes.
4. Consultar los contadores de consumo.
5. Comparar el consumo actual con los límites.
6. Determinar si una operación está permitida.
7. Registrar los incrementos o decrementos de consumo cuando corresponda.

Además, administra las operaciones relacionadas con la adquisición de planes y los métodos de pago ficticios.

## 3. API de suscripciones

El servicio proporciona endpoints para consultar planes, revisar suscripciones y administrar el consumo de recursos.

### 3.1 Consultar planes disponibles

**Método:** `GET`

**Ruta:** `/plans/`

**Autenticación:** No requerida.

Permite consultar los planes disponibles dentro de una categoría determinada.

#### Parámetros de consulta

| Parámetro | Descripción | Valor predeterminado |
|---|---|---|
| `category` | Categoría de los planes: `individual`, `education` o `enterprise`. | `individual` |

#### Proceso

1. Consultar los planes registrados.
2. Filtrar únicamente los planes activos.
3. Aplicar el filtro de categoría.
4. Ordenar los resultados por precio ascendente.
5. Devolver los planes disponibles.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve una lista de planes con su identificador, categoría, tipo, límites y precio.

Si no existen planes que cumplan los filtros, se devuelve una lista vacía.

### 3.2 Consultar plan específico

**Método:** `GET`

**Ruta:** `/plans/{plan_code}`

**Autenticación:** No requerida.

Permite consultar la información de un plan mediante su código.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `plan_code` | String | Código del plan: `free`, `pro` o `mega`. |
| `category` | Query | Categoría del plan. |

La categoría utiliza `individual` como valor predeterminado.

#### Proceso

1. Recibir el código del plan.
2. Consultar el registro correspondiente.
3. Validar que pertenezca a la categoría solicitada.
4. Verificar que el plan esté activo.
5. Devolver su información.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información del plan y sus límites.

Si el plan no existe o está inactivo, se devuelve `404 Not Found`.

### 3.3 Consultar suscripción actual

**Método:** `GET`

**Ruta:** `/subscriptions/current`

**Autenticación:** Requerida.

Permite consultar la suscripción vigente del usuario autenticado.

Se consideran las suscripciones con estado `active`, `paused` o `past_due`. Las suscripciones canceladas no se consideran vigentes para esta consulta.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la suscripción actual del usuario.
3. Consultar el plan asociado.
4. Devolver la información de la suscripción.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información de la suscripción actual o `null` si el usuario no tiene una.

La respuesta incluye los datos de la suscripción y la información del plan asociado.

### 3.4 Crear suscripción

**Método:** `POST`

**Ruta:** `/subscriptions/`

**Autenticación:** Requerida.

Permite registrar una suscripción para el usuario autenticado.

La operación valida el plan solicitado y determina si necesita un método de pago.

#### Entrada

| Campo | Descripción | Valor predeterminado |
|---|---|---|
| `plan_code` | Código del plan que se desea contratar. | Obligatorio |
| `auto_renew` | Indica si se desea renovar automáticamente la suscripción. | `true` |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el plan solicitado.
3. Validar que el plan esté activo.
4. Verificar que el usuario no tenga otra suscripción vigente.
5. Comprobar si el plan requiere un método de pago.
6. Simular el pago cuando corresponda.
7. Registrar la transacción.
8. Crear la suscripción.
9. Registrar las fechas de inicio y finalización.
10. Devolver la información de la operación.

#### Reglas de negocio

- El plan gratuito no necesita método de pago.
- Los planes de pago requieren un método de pago predeterminado.
- Las suscripciones se manejan mediante periodos mensuales.
- La renovación automática se deshabilita para el plan gratuito.
- No se permite crear otra suscripción si ya existe una vigente.

#### Salida

**Código esperado:** `201 Created` cuando la operación se completa correctamente.

La respuesta contiene la información de la suscripción creada.

Si el pago inicial falla, se conserva una transacción fallida y una suscripción con estado `past_due`; posteriormente se devuelve `400 Bad Request`.

### 3.5 Cambiar plan de suscripción

**Método:** `PATCH`

**Ruta:** `/subscriptions/plan`

**Autenticación:** Requerida.

Permite cambiar el plan asociado a la suscripción activa del usuario.

#### Entrada

| Campo | Descripción |
|---|---|
| `plan_code` | Código del nuevo plan. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la suscripción activa.
3. Buscar el nuevo plan.
4. Validar que el plan esté activo.
5. Verificar que no sea el plan gratuito.
6. Comprobar que sea diferente del plan actual.
7. Obtener el método de pago predeterminado.
8. Simular el pago correspondiente.
9. Registrar la transacción.
10. Actualizar el plan y las fechas de la suscripción.
11. Devolver la información actualizada.

#### Reglas de negocio

- Se requiere una suscripción activa.
- El nuevo plan debe estar activo.
- No se permite cambiar al mismo plan.
- No se permite utilizar esta operación para cambiar al plan gratuito.
- Se requiere un método de pago predeterminado.
- El nuevo periodo mensual comienza desde la fecha del cambio.

Si el pago falla, se registra la transacción fallida y se conserva la configuración anterior de la suscripción.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada de la suscripción.

### 3.6 Cancelar suscripción

**Método:** `POST`

**Ruta:** `/subscriptions/cancel`

**Autenticación:** Requerida.

Permite solicitar la cancelación de la renovación automática de una suscripción.

La cancelación no elimina inmediatamente la suscripción ni el historial de pagos.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la suscripción vigente.
3. Deshabilitar la renovación automática.
4. Activar `cancel_at_period_end`.
5. Registrar `cancellation_requested_at`.
6. Conservar la fecha de finalización del periodo.
7. Devolver la información actualizada.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada de la suscripción.

#### Consideraciones

- La cancelación no es inmediata.
- La suscripción conserva su fecha de finalización.
- No se elimina el historial de pagos.
- No se eliminan los registros de consumo.
- No se documenta un proceso automático que finalice la suscripción al alcanzar la fecha límite.

### 3.7 Pausar suscripción

**Método:** `POST`

**Ruta:** `/subscriptions/pause`

**Autenticación:** Requerida.

Permite pausar una suscripción activa.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la suscripción activa.
3. Cambiar su estado a `paused`.
4. Registrar `paused_at`.
5. Deshabilitar la renovación automática.
6. Devolver la información actualizada.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada de la suscripción.

#### Consideraciones

- Solamente se pueden pausar suscripciones activas.
- La fecha de finalización del periodo no se modifica.
- Una suscripción pausada continúa considerándose vigente.
- No existe un endpoint de reanudación en el alcance documentado.

## 4. Administración de consumo

SubscriptionService controla el consumo de los recursos sujetos a límites.

Los contadores permiten determinar cuánto ha utilizado un usuario y cuánto tiene disponible según su plan.

### 4.1 Recursos administrados

| Recurso | Descripción | Reinicio |
|---|---|---|
| `ai_queries` | Consultas realizadas al servicio de inteligencia artificial. | Mensual |
| `books` | Cantidad de libros registrados. | No se reinicia |
| `notes` | Cantidad de notas por libro. | No se reinicia |
| `attachments` | Cantidad de archivos por nota. | No se reinicia |

Los límites de notas se aplican individualmente por libro.

Los límites de archivos adjuntos se aplican individualmente por nota.

No se limita el almacenamiento individual de los usuarios.

### 4.2 Comprobar disponibilidad de un recurso

**Método:** `POST`

**Ruta:** `/subscriptions/check-limit`

**Autenticación:** Requerida.

Permite verificar si el usuario puede realizar una operación sin superar los límites de su plan.

#### Entrada

| Campo | Descripción | Obligatorio |
|---|---|---|
| `resource` | Recurso que se desea utilizar. | Sí |
| `scope_id` | Identificador del libro o nota cuando corresponda. | No |
| `quantity` | Cantidad que se pretende consumir. | No, predeterminado `1` |

#### Valores de resource

| Valor | Recurso |
|---|---|
| `books` | Libros. |
| `notes` | Notas. |
| `attachments` | Archivos adjuntos. |
| `ai_queries` | Consultas de inteligencia artificial. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la suscripción vigente.
3. Obtener los límites del plan.
4. Identificar el contador correspondiente.
5. Consultar el consumo actual.
6. Comparar el consumo actual más la cantidad solicitada contra el límite.
7. Determinar si la operación está permitida.
8. Devolver el resultado.

#### Salida

**Código esperado:** `200 OK`.

La respuesta contiene:

| Campo | Descripción |
|---|---|
| `allowed` | Indica si la operación está permitida. |
| `resource` | Recurso consultado. |
| `used` | Consumo actual. |
| `limit` | Límite permitido. |
| `remaining` | Cantidad disponible. |
| `message` | Explicación del resultado. |

#### Consideraciones

Si el usuario alcanzó el límite, `allowed` será `false`.

Esto representa una respuesta válida de negocio y no un error interno del servidor.

### 4.3 Incrementar consumo

**Método:** `POST`

**Ruta:** `/subscriptions/usage/increment`

**Autenticación:** Requerida.

Permite incrementar el contador de un recurso después de que la operación correspondiente se haya realizado correctamente.

#### Entrada

| Campo | Descripción |
|---|---|
| `resource` | Recurso consumido. |
| `scope_id` | Identificador del libro o nota cuando corresponda. |
| `quantity` | Cantidad que se incrementará. |

La cantidad predeterminada es `1`.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Identificar el recurso.
3. Buscar el contador correspondiente.
4. Crear el registro si todavía no existe.
5. Incrementar `used_count`.
6. Actualizar `updated_at`.
7. Devolver el nuevo consumo.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve el recurso, el nuevo `used_count` y el `scope_id` correspondiente.

### 4.4 Decrementar consumo

**Método:** `POST`

**Ruta:** `/subscriptions/usage/decrement`

**Autenticación:** Requerida.

Permite disminuir el consumo registrado cuando un recurso se elimina.

#### Entrada

| Campo | Descripción |
|---|---|
| `resource` | Recurso cuyo consumo se reducirá. |
| `scope_id` | Identificador del libro o nota cuando corresponda. |
| `quantity` | Cantidad que se reducirá. |

La cantidad predeterminada es `1`.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Identificar el recurso.
3. Buscar el contador correspondiente.
4. Reducir el consumo registrado.
5. Evitar que el contador tenga un valor negativo.
6. Actualizar `updated_at`.
7. Devolver el nuevo consumo.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada del contador.

## 5. Métodos de pago

SubscriptionService permite registrar y administrar métodos de pago ficticios.

Estos registros permiten identificar las tarjetas que el usuario puede utilizar durante las simulaciones de adquisición o cambio de plan.

No se almacenan números completos de tarjeta ni códigos CVV.

### 5.1 Registrar método de pago

**Método:** `POST`

**Ruta:** `/payment-methods/`

**Autenticación:** Requerida.

Permite registrar un método de pago asociado al usuario autenticado.

#### Entrada

| Campo | Descripción | Restricciones |
|---|---|---|
| `cardholder_name` | Nombre del titular. | Entre 1 y 100 caracteres. |
| `card_brand` | Marca o tipo de tarjeta. | Entre 1 y 30 caracteres. |
| `last_four` | Últimos cuatro dígitos. | Exactamente 4 dígitos. |
| `expiration_month` | Mes de vencimiento. | Entre 1 y 12. |
| `expiration_year` | Año de vencimiento. | Mínimo 2000. |
| `is_default` | Indica si será el método predeterminado. | Predeterminado `false`. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Validar los datos proporcionados.
3. Registrar el método de pago.
4. Generar el identificador ficticio del proveedor.
5. Si es el primer método registrado, establecerlo como predeterminado.
6. Si se seleccionó como predeterminado, actualizar los demás métodos.
7. Devolver la información registrada.

#### Salida

**Código esperado:** `201 Created`.

Se devuelve el identificador del método de pago y sus datos identificativos.

### 5.2 Consultar métodos de pago

**Método:** `GET`

**Ruta:** `/payment-methods/`

**Autenticación:** Requerida.

Permite consultar los métodos de pago activos del usuario autenticado.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Consultar los métodos de pago activos.
3. Ordenar el método predeterminado primero.
4. Ordenar los demás por fecha de creación descendente.
5. Devolver los resultados.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve una lista de métodos de pago sin información sensible.

### 5.3 Consultar método de pago individual

**Método:** `GET`

**Ruta:** `/payment-methods/{payment_method_id}`

**Autenticación:** Requerida.

Permite consultar un método de pago específico.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `payment_method_id` | UUID | Identificador del método de pago. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el método de pago.
3. Validar que esté activo.
4. Verificar que pertenezca al usuario.
5. Devolver la información.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información del método de pago.

### 5.4 Actualizar método de pago

**Método:** `PUT`

**Ruta:** `/payment-methods/{payment_method_id}`

**Autenticación:** Requerida.

Permite modificar determinados datos de un método de pago existente.

La operación utiliza actualización parcial: solamente modifica los campos proporcionados.

#### Entrada

| Campo | Descripción |
|---|---|
| `cardholder_name` | Nuevo nombre del titular. |
| `expiration_month` | Nuevo mes de vencimiento. |
| `expiration_year` | Nuevo año de vencimiento. |
| `is_default` | Indica si será el método predeterminado. |

No permite modificar la marca de la tarjeta ni sus últimos cuatro dígitos.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el método de pago.
3. Verificar que pertenezca al usuario y esté activo.
4. Validar los campos proporcionados.
5. Actualizar la información permitida.
6. Si se establece como predeterminado, desmarcar los demás métodos.
7. Guardar los cambios.
8. Devolver el método actualizado.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información actualizada.

#### Consideraciones

- Se requiere al menos un campo modificable.
- Los valores nulos se ignoran.
- Si existen varios métodos activos, no se permite dejar todos sin método predeterminado.
- Si solamente existe un método activo, no se permite desmarcarlo como predeterminado sin reemplazarlo.

### 5.5 Establecer método de pago predeterminado

**Método:** `PATCH`

**Ruta:** `/payment-methods/{payment_method_id}/default`

**Autenticación:** Requerida.

Permite establecer un método de pago como predeterminado.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el método de pago.
3. Verificar que pertenezca al usuario y esté activo.
4. Marcarlo como predeterminado.
5. Desmarcar los demás métodos activos.
6. Devolver la información actualizada.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve el método de pago actualizado.

### 5.6 Eliminar método de pago

**Método:** `DELETE`

**Ruta:** `/payment-methods/{payment_method_id}`

**Autenticación:** Requerida.

Permite desactivar un método de pago registrado.

La operación realiza una desactivación lógica, conservando el registro en la base de datos.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar el método de pago.
3. Validar que pertenezca al usuario y esté activo.
4. Cambiar `is_active` a `false`.
5. Cambiar `is_default` a `false`.
6. Si era el método predeterminado y existen otros métodos activos, seleccionar otro.
7. Guardar los cambios.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve un mensaje de confirmación.

Los pagos anteriores conservan la información identificativa de la tarjeta utilizada.

## 6. Transacciones de pago

SubscriptionService registra las operaciones relacionadas con los pagos simulados.

El sistema utiliza un proveedor ficticio para representar las transacciones, sin procesar dinero real.

### 6.1 Consultar historial de transacciones

**Método:** `GET`

**Ruta:** `/payment-transactions/`

**Autenticación:** Requerida.

Permite consultar el historial de transacciones del usuario autenticado.

#### Proceso

1. Obtener el `user_id` del JWT.
2. Consultar las transacciones pertenecientes al usuario.
3. Ordenarlas por fecha de creación descendente.
4. Devolver los resultados.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve una lista de transacciones con su información identificativa, importe, moneda, estado y fecha.

### 6.2 Consultar transacciones de una suscripción

**Método:** `GET`

**Ruta:** `/payment-transactions/subscription/{subscription_id}`

**Autenticación:** Requerida.

Permite consultar las transacciones relacionadas con una suscripción específica.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `subscription_id` | UUID | Identificador de la suscripción. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la suscripción.
3. Verificar que pertenezca al usuario.
4. Consultar las transacciones asociadas.
5. Ordenarlas por fecha descendente.
6. Devolver los resultados.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la lista de transacciones asociadas a la suscripción.

### 6.3 Consultar transacción individual

**Método:** `GET`

**Ruta:** `/payment-transactions/{transaction_id}`

**Autenticación:** Requerida.

Permite consultar la información completa de una transacción específica.

#### Entrada

| Parámetro | Tipo | Descripción |
|---|---|---|
| `transaction_id` | UUID | Identificador de la transacción. |

#### Proceso

1. Obtener el `user_id` del JWT.
2. Buscar la transacción.
3. Verificar que pertenezca al usuario.
4. Devolver la información.

#### Salida

**Código esperado:** `200 OK`.

Se devuelve la información completa de la transacción.

## 7. Base de datos

SubscriptionService utiliza PostgreSQL y mantiene su propia base de datos independiente.

**Base de datos:** `nootra_subscriptions`

El servicio utiliza cinco tablas principales para administrar planes, suscripciones, consumo y operaciones de pago.

### 7.1 Tabla plans

Almacena los planes disponibles y los límites asociados a cada uno.

| Campo | Tipo PostgreSQL | Descripción |
|---|---|---|
| `id` | UUID | Identificador del plan. |
| `category` | VARCHAR(30) | Categoría del plan. |
| `plan_type` | VARCHAR(30) | Tipo de plan. |
| `monthly_query_limit` | INTEGER | Límite mensual de consultas de IA. |
| `max_books` | INTEGER | Cantidad máxima de libros. |
| `max_notes_per_book` | INTEGER | Cantidad máxima de notas por libro. |
| `max_attachments_per_note` | INTEGER | Cantidad máxima de archivos por nota. |
| `price_mxn` | NUMERIC(10,2) | Precio mensual en pesos mexicanos. |
| `is_active` | BOOLEAN | Indica si el plan está disponible. |
| `created_at` | TIMESTAMPTZ | Fecha de creación. |

Categorías permitidas:

- `individual`
- `education`
- `enterprise`

Tipos de plan:

- `free`
- `pro`
- `mega`

Los precios utilizan `NUMERIC(10,2)` para evitar los problemas de precisión asociados con los valores de punto flotante.

### 7.2 Tabla subscriptions

Almacena las suscripciones de los usuarios.

Entre sus responsabilidades se encuentran:

- Relacionar al usuario con el plan contratado.
- Registrar el estado de la suscripción.
- Administrar las fechas de inicio y finalización.
- Controlar la renovación automática.
- Registrar las solicitudes de cancelación.
- Registrar las pausas de suscripción.

Los estados administrados incluyen:

| Estado | Descripción |
|---|---|
| `active` | Suscripción activa. |
| `paused` | Suscripción pausada. |
| `past_due` | Suscripción con pago pendiente o fallido. |
| `cancelled` | Suscripción cancelada. |

La suscripción se relaciona con un plan mediante `plan_id`.

### 7.3 Tabla usage_counters

Almacena el consumo de recursos asociado a cada usuario.

Permite registrar cuánto ha utilizado el usuario de cada recurso y, cuando corresponde, identificar el ámbito al que pertenece el contador.

Se utiliza para controlar:

- Consultas de IA.
- Libros.
- Notas por libro.
- Archivos adjuntos por nota.

Los contadores de IA se reinician mensualmente.

Los contadores de libros, notas y archivos no se reinician automáticamente.

### 7.4 Tabla payment_methods

Almacena los métodos de pago ficticios registrados por los usuarios.

Incluye información identificativa de las tarjetas:

- Titular.
- Marca o tipo.
- Últimos cuatro dígitos.
- Mes de vencimiento.
- Año de vencimiento.
- Estado de activación.
- Indicador de método predeterminado.
- Identificador del proveedor simulado.

No se almacena el número completo de la tarjeta ni su CVV.

Un usuario puede registrar varios métodos de pago activos, pero solamente uno puede ser el predeterminado.

### 7.5 Tabla payment_transactions

Almacena el historial de transacciones simuladas.

Registra información como:

- Usuario asociado.
- Suscripción relacionada.
- Método de pago utilizado, cuando existe.
- Titular de la tarjeta.
- Últimos cuatro dígitos.
- Tipo de tarjeta.
- Importe.
- Moneda.
- Estado de la transacción.
- Descripción.
- Fecha de creación.

Los estados de las transacciones incluyen:

- `approved`
- `failed`

El historial se conserva aunque el usuario cambie de plan o elimine un método de pago.

## 8. Arquitectura interna

SubscriptionService organiza sus responsabilidades para separar la recepción de solicitudes, la lógica de negocio y el acceso a datos.

### 8.1 Routes

Las rutas reciben las solicitudes HTTP y exponen las operaciones disponibles.

Se organizan por responsabilidad:

- Plans.
- Subscriptions.
- Payment Methods.
- Payment Transactions.

### 8.2 Schemas

Los esquemas Pydantic validan los datos de entrada y definen la estructura de las respuestas.

Permiten controlar los campos de las operaciones de suscripción, consumo y métodos de pago.

### 8.3 Models

Los modelos SQLAlchemy representan las entidades almacenadas en PostgreSQL.

Los modelos principales corresponden a las cinco tablas del servicio.

### 8.4 Services

La capa de servicios concentra las reglas de negocio.

Entre sus responsabilidades se encuentran:

- Consultar planes.
- Administrar suscripciones.
- Calcular periodos de facturación.
- Validar límites de consumo.
- Incrementar y decrementar contadores.
- Administrar métodos de pago.
- Procesar pagos simulados.
- Registrar transacciones.

### 8.5 Repositories

La capa de repositorios concentra las operaciones de acceso a datos mediante SQLAlchemy.

Permite mantener separadas las consultas y modificaciones de PostgreSQL respecto de las reglas de negocio.

### 8.6 MockPaymentProvider

El proveedor de pagos simulado representa la comunicación con un sistema de procesamiento de pagos.

Su finalidad es permitir probar los flujos de adquisición y cambio de plan sin conectarse a una pasarela bancaria real.

No procesa dinero real.

## 9. Seguridad

### 9.1 Autenticación JWT

Los endpoints privados requieren un token JWT válido.

El cliente debe incluirlo en la cabecera HTTP:

```http
Authorization: Bearer <ACCESS_TOKEN>
```

El servicio utiliza PyJWT para validar los tokens emitidos por AuthService.

### 9.2 Validación de identidad

El identificador del usuario se obtiene del claim `sub`.

Este valor permite identificar al propietario de las suscripciones, contadores, métodos de pago y transacciones.

### 9.3 Aislamiento de información

Las operaciones que consultan o modifican información personal consideran el identificador del usuario autenticado.

Esto permite garantizar que:

- Un usuario solamente consulte su suscripción.
- Un usuario solamente consulte sus propios contadores.
- Un usuario solamente administre sus métodos de pago.
- Un usuario solamente consulte sus transacciones.
- Un usuario no pueda utilizar métodos de pago registrados por otra cuenta.

### 9.4 Protección de información financiera

El servicio no almacena el número completo de las tarjetas ni los códigos CVV.

Solamente conserva los datos identificativos necesarios para representar los métodos de pago ficticios.

Los registros de transacciones conservan la información de la tarjeta utilizada, aunque el método de pago sea posteriormente desactivado.

## 10. Integración con otros servicios

SubscriptionService funciona como un microservicio independiente dentro de Nootra.

Su responsabilidad consiste en administrar los límites y el consumo de recursos, sin depender directamente de las bases de datos de los demás servicios.

### 10.1 AuthService

Utiliza los tokens JWT emitidos por AuthService para autenticar a los usuarios y obtener su identificador.

### 10.2 BookService, IAService y servicios con recursos limitados

La coordinación del consumo se realiza desde el frontend.

El proceso general es el siguiente:

1. React consulta a SubscriptionService si el usuario puede realizar una operación.
2. SubscriptionService compara el consumo actual con los límites del plan.
3. Si la operación está permitida, React realiza la solicitud al microservicio correspondiente.
4. El microservicio ejecuta la operación.
5. Si la operación termina correctamente, React notifica a SubscriptionService.
6. SubscriptionService incrementa el contador correspondiente.

Si la operación original falla, el contador no debe incrementarse.

Para eliminar recursos se sigue el proceso inverso: primero se elimina el recurso y, si la operación es exitosa, se notifica a SubscriptionService para decrementar el contador.

### 10.3 FastNotesService, TaskService y CalendarService

Estos servicios no necesitan consultar SubscriptionService.

Sus funcionalidades son gratuitas e ilimitadas, por lo que no utilizan cuotas ni contadores de consumo.

### 10.4 Consideración arquitectónica

La coordinación del consumo desde React es una decisión de arquitectura del proyecto.

Este mecanismo simplifica la comunicación entre microservicios, pero no garantiza por sí mismo que un usuario no pueda saltarse la comprobación llamando directamente a un servicio de recursos.

La validación de límites depende del flujo coordinado por el frontend.

## 11. Reglas de negocio

Las principales reglas que rigen el funcionamiento de SubscriptionService son:

1. Todos los usuarios deben contar con una suscripción inicial gratuita.
2. La suscripción se relaciona con un plan mediante `plan_id`.
3. Los planes disponibles pueden pertenecer a las categorías `individual`, `education` y `enterprise`.
4. Los tipos de plan son `free`, `pro` y `mega`.
5. Los pagos son simulados y no existe conexión con bancos ni pasarelas reales.
6. Los métodos de pago no almacenan números completos de tarjeta ni CVV.
7. El contador de consultas de IA se reinicia mensualmente.
8. Los contadores de libros, notas y archivos no se reinician.
9. Los límites de notas se aplican por libro.
10. Los límites de archivos se aplican por nota.
11. FastNotesService, TaskService y CalendarService no tienen cuotas.
12. No se limita el almacenamiento individual de los usuarios.
13. Los servicios de recursos no deben consultar directamente SubscriptionService.
14. Los servicios de recursos tampoco deben consultar su base de datos.
15. Los contadores no deben quedar con valores negativos.
16. El historial de pagos debe conservarse al cambiar de plan.
17. Las operaciones de pago y actualización de suscripción deben mantener consistencia transaccional.

## 12. Documentación interactiva

SubscriptionService utiliza FastAPI para generar su documentación OpenAPI.

La documentación permite consultar las rutas, parámetros, esquemas y respuestas disponibles.

Las interfaces de documentación proporcionadas por FastAPI utilizan las rutas predeterminadas:

| Ruta | Descripción |
|---|---|
| `/docs` | Interfaz Swagger UI. |
| `/redoc` | Documentación ReDoc. |
| `/openapi.json` | Especificación OpenAPI. |

Desde Swagger UI se pueden probar las operaciones protegidas proporcionando un token JWT válido.

## 13. Resumen técnico

| Característica | Descripción |
|---|---|
| Servicio | SubscriptionService |
| Lenguaje | Python |
| Framework | FastAPI |
| ORM | SQLAlchemy |
| Validación | Pydantic |
| Base de datos | PostgreSQL |
| Base de datos específica | `nootra_subscriptions` |
| Tablas | 5 |
| Autenticación | JWT mediante PyJWT |
| Proveedor de pagos | MockPaymentProvider |
| Planes | `free`, `pro`, `mega` |
| Categorías | `individual`, `education`, `enterprise` |
| Recursos limitados | IA, libros, notas y archivos |
| Métodos de pago | Simulados |
| Procesamiento monetario real | No implementado |
| Endpoints | 17 |
| Integración con frontend | Coordinación de consumo mediante React |

SubscriptionService concentra la administración de los planes, suscripciones y límites de Nootra. Su separación permite controlar el consumo de recursos y representar operaciones de pago sin mezclar estas responsabilidades con la lógica de los demás microservicios.