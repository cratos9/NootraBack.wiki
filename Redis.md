# Cache con Redis

## 1. Introducción

NootraBack utiliza Redis como infraestructura compartida para determinadas operaciones que requieren acceso rápido a información temporal.

Redis funciona como un almacén de datos en memoria, lo que permite consultar y administrar información sin depender exclusivamente de las bases de datos PostgreSQL.

Dentro del backend, Redis tiene dos responsabilidades identificadas:

- **Gestión de caché:** almacenar temporalmente información que puede recuperarse nuevamente desde la base de datos.
- **Revocación de tokens:** mantener identificadores de JWT invalidados para impedir que continúen utilizándose antes de su expiración natural.

Redis es compartido entre los servicios que lo utilizan, mientras que cada microservicio conserva su propia base de datos PostgreSQL.

## 2. Uso de Redis en la arquitectura

La infraestructura de Redis es independiente de las bases de datos de los microservicios.

```text
                  NootraBack
                      |
          +-----------+-----------+
          |                       |
     PostgreSQL                  Redis
          |                       |
   +------+------+          +-----+------+
   |      |      |          |            |
  DB 1   DB 2   DB 3      Caché       Revocación
   |      |      |          |            |
 Book   Auth   Otros     BookService  AuthService
```

El esquema representa las responsabilidades principales documentadas. No significa que todos los servicios utilicen Redis ni que compartan sus datos de PostgreSQL.

## 3. Redis en AuthService

AuthService utiliza Redis para administrar la revocación de tokens JWT.

Cuando un usuario cierra sesión o cambia su contraseña, el servicio puede invalidar el token de acceso actual mediante su identificador único (`jti`).

### 3.1. Identificación de tokens revocados

Cada token JWT contiene un identificador único mediante el claim `jti`.

AuthService utiliza ese identificador para construir una clave en Redis:

```text
blacklist:{jti}
```

Por ejemplo:

```text
blacklist:7c2f9a10-1234-4567-8901-abcdef123456
```

La clave representa un token que ya no debe aceptarse.

### 3.2. Proceso de revocación

Cuando se ejecuta una operación que invalida el token:

1. AuthService obtiene el identificador `jti` del token.
2. Calcula el tiempo restante de validez del token.
3. Registra una clave en Redis con el prefijo `blacklist:`.
4. Configura su expiración utilizando el tiempo restante del token.
5. Cuando el token vuelve a presentarse, el mecanismo de validación puede comprobar si su identificador está revocado.

La expiración evita conservar indefinidamente registros de tokens que ya no serían válidos por tiempo.

### 3.3. Operaciones que invalidan tokens

AuthService utiliza este mecanismo principalmente en:

- Cierre de sesión.
- Cambio de contraseña.

La revocación permite invalidar el token antes de que termine su periodo de vigencia original.

## 4. Redis en BookService

BookService utiliza Redis para almacenar temporalmente información de libros, notas y archivos adjuntos.

El objetivo es reducir consultas repetidas a PostgreSQL cuando se solicita un recurso que ya se encuentra almacenado en caché.

### 4.1. Organización de las claves

Las claves incorporan el identificador del recurso y el identificador del usuario:

| Recurso | Formato de clave |
|---|---|
| Libro | `book:{book_id}:{user_id}` |
| Nota | `note:{note_id}:{user_id}` |
| Archivo adjunto | `attachment:{attachment_id}:{user_id}` |

Incluir el identificador del usuario permite separar las entradas de caché correspondientes a distintos propietarios.

### 4.2. Consulta de información

El proceso general de consulta es el siguiente:

1. BookService recibe una solicitud para consultar un recurso.
2. Obtiene los identificadores necesarios para construir la clave.
3. Comprueba si existe información correspondiente en Redis.
4. Si encuentra la información, puede utilizarla para responder sin realizar una consulta equivalente a PostgreSQL.
5. Si no encuentra la información, consulta PostgreSQL.
6. La información recuperada puede almacenarse en Redis para futuras consultas.

Este comportamiento corresponde a una estrategia de consulta de caché en la que la base de datos continúa siendo la fuente persistente de información.

### 4.3. Invalidación de caché

Cuando se modifica un recurso, BookService invalida las entradas de caché relacionadas para evitar devolver información desactualizada.

Las operaciones de modificación y eliminación requieren considerar esta invalidación.

Entre los recursos contemplados se encuentran:

- Libros.
- Notas.
- Archivos adjuntos.

La invalidación permite que las consultas posteriores recuperen la información actualizada desde PostgreSQL cuando sea necesario.

### 4.4. Disponibilidad de Redis

BookService contempla la posibilidad de que Redis no esté disponible.

Cuando ocurre un fallo en la caché, el servicio puede recurrir directamente a PostgreSQL para recuperar la información.

Esto permite que la consulta no dependa exclusivamente de Redis y que la persistencia continúe siendo responsabilidad de la base de datos.

## 5. Redis y PostgreSQL

Redis y PostgreSQL cumplen responsabilidades diferentes dentro de NootraBack.

| Característica | Redis | PostgreSQL |
|---|---|---|
| Función principal | Caché y datos temporales | Persistencia de información |
| Almacenamiento | Memoria | Base de datos |
| Uso en AuthService | Revocación de JWT | Información persistente de usuarios |
| Uso en BookService | Caché de recursos | Libros, notas y archivos adjuntos |
| Duración de los datos | Depende de la expiración y operación | Persistente |

Redis no sustituye a PostgreSQL. Su función es complementar el funcionamiento de los microservicios mediante operaciones temporales y acceso rápido a información.

## 6. Configuración

Los servicios que utilizan Redis necesitan conocer la dirección de conexión correspondiente.

En los servicios .NET, la conexión se configura mediante la sección `ConnectionStrings`:

```json
{
  "ConnectionStrings": {
    "Redis": "localhost:6379"
  }
}
```

En este ejemplo:

- `localhost` representa el servidor donde se encuentra Redis.
- `6379` corresponde al puerto de conexión utilizado en la configuración.

La dirección debe ajustarse al entorno donde se ejecuta el backend.

Las credenciales y configuraciones sensibles deben mantenerse fuera del repositorio, utilizando los mecanismos de configuración segura correspondientes.

## 7. Consideraciones de implementación

Para mantener un comportamiento consistente entre los servicios, deben considerarse los siguientes aspectos:

- Redis es una infraestructura compartida, no una base de datos independiente por microservicio.
- Cada servicio debe utilizar sus propias convenciones de claves.
- Las claves de caché deben identificar correctamente el recurso y su propietario cuando corresponda.
- Las modificaciones y eliminaciones deben considerar la invalidación de las entradas relacionadas.
- La información persistente debe mantenerse en PostgreSQL.
- La revocación de JWT debe conservarse hasta que el token deje de ser válido.
- Los servicios deben contemplar el comportamiento esperado cuando Redis no esté disponible.

## 8. Resumen

Redis complementa la arquitectura de NootraBack mediante dos mecanismos principales:

1. **Caché de recursos:** BookService almacena temporalmente información de libros, notas y archivos adjuntos para reducir consultas repetidas a PostgreSQL.
2. **Revocación de tokens:** AuthService utiliza una lista de revocación para impedir que determinados JWT continúen siendo aceptados después de operaciones como el cierre de sesión o el cambio de contraseña.

La infraestructura compartida permite que los servicios aprovechen Redis sin perder su independencia en cuanto a persistencia y responsabilidades funcionales.