# Modelo Entidad-Relación

## Diagrama

_El código PlantUML se encuentra en `diagramas/er.puml`._
_Visualizar en [plantuml.com](https://www.plantuml.com/plantuml/uml/)._

> **Nota sobre la base de datos:** el sistema usa MongoDB, una base de documentos. Cada
> entidad es una colección y las relaciones se guardan como referencias (`ObjectId`) a
> otro documento, que Mongoose resuelve con `populate`. El modelo se presenta igual como
> entidad-relación porque las relaciones existen y se respetan en el código, aunque la base
> no las imponga con claves foráneas. Las entidades marcadas _(propuesta)_ son del módulo
> Rodados y todavía no existen.

## Entidades

| Entidad | Descripción | Relaciones clave |
|---------|-------------|-----------------|
| Usuario | Persona con acceso al sistema, creada por un Administrador. Guarda su rol en cada sistema y la marca de Administrador. | Carga muchos Lote; _(propuesta)_ crea muchas SolicitudVehiculo y escribe muchos MensajeSolicitud. |
| Lote | Un pedido de resolución o derivación masiva: tipo, datos comunes (área, fecha, leyenda), hora de ejecución, estado y avance. | Lo carga un Usuario; tiene muchos RegistroLote. |
| RegistroLote | Una solicitud del SUA dentro de un lote, con su resultado individual (pendiente, éxito o error) y la respuesta o el detalle del error. | Pertenece a un Lote. |
| Vehiculo | Un vehículo de la flota, con su documentación, contrato y estado operativo. | Pertenece a un Propietario; tiene un Chofer actual; _(propuesta)_ se asigna a muchas SolicitudVehiculo. |
| Chofer | Persona que maneja vehículos de la flota. | Es el chofer actual de cero o más Vehiculo. |
| Propietario | Persona o empresa dueña de vehículos contratados. | Tiene muchos Vehiculo. |
| TarifaVehiculo | Valor por hora vigente para un tipo de vehículo desde una fecha, según un decreto. | Se relaciona con Vehiculo por el tipo, no por referencia. |
| SolicitudVehiculo _(propuesta)_ | Un pedido de vehículo de un área, con su estado de negociación y, si se asignó, el vehículo y el chofer. | La crea un Usuario; pertenece a un área; tiene muchos MensajeSolicitud; puede tener un Vehiculo y un Chofer asignados. |
| MensajeSolicitud _(propuesta)_ | Un mensaje o evento (propuesta, aceptación, rechazo, asignación) en el hilo de una solicitud de vehículo. | Pertenece a una SolicitudVehiculo; lo escribe un Usuario. |

## Descripción de atributos principales

### Usuario

- `_id` (PK, `ObjectId`): identificador interno.
- `email` (`string`, único): con el que el usuario ingresa; es su identificador funcional.
- `name`, `surname` (`string`): nombre y apellido.
- `password` (`string`): hash bcrypt de la contraseña; nunca se devuelve en las respuestas.
- `passwordChangedAt` (`date`): fecha del último cambio o blanqueo. Todo token emitido antes
  deja de valer (RF-04).
- `isAdmin` (`boolean`): acceso total, incluida la gestión de usuarios.
- `suaRole` (`string`, nulo): `consulta`, `operador` o `supervisor`. Nulo = sin acceso a Gestión SUA.
- `rodadosRole` (`string`, nulo): `solicitante` o `encargado`. Nulo = sin acceso a Rodados.
- `area` (`string`, nulo): una de las áreas de la Dirección (Arbolado, Espacios Verdes,
  Vivero, Taller, Centralización, etc.). Obligatoria para un Solicitante (RF-10).
- `deleted`, `deletedAt`: eliminación lógica (ver Decisión 4).
- `createdAt`, `updatedAt` (`date`): fechas de alta y última modificación.

### Lote (`Batch`)

- `_id` (PK, `ObjectId`).
- `processType` (`string`): `RESOLUCION` o `DERIVACION`. El modelo admite también
  `INTERVENCION` y `ASIGNACION`, que la API v2 todavía no soporta y el backend rechaza.
- `idArea` (`int`): área que resuelve. Obligatorio solo en `RESOLUCION`.
- `date` (`string`): fecha de resolución, guardada como `DD/MM/YYYY HH:MM:SS` y convertida a
  `yyyy-MM-dd HH:mm:ss` al enviarla a la API. Obligatoria solo en `RESOLUCION`.
- `extraData` (`object`): datos propios del tipo. `legend` (leyenda de solución) en ambos
  tipos e `idAreaDerivada` en `DERIVACION` (ver Decisión 3).
- `user` (FK → Usuario): quien cargó el lote. Es la base del permiso "gestionar propios".
- `totalRecords`, `processed`, `errorsCount` (`int`): total, procesados y fallidos.
- `scheduledAt` (`date`): hora de ejecución.
- `status` (`string`): `PENDING`, `PROCESSING`, `COMPLETED` o `CANCELED` (ver
  `diagramas/estados-lote.puml`).
- `deleted`, `deletedAt`, `createdAt`, `updatedAt`.

### RegistroLote (`BatchItem`)

- `_id` (PK, `ObjectId`).
- `batch` (FK → Lote).
- `requestId` (`string`): id numérico de la solicitud en la API SUA v2.
- `sua`, `year` (`string`): número y año del SUA de la API v1. Solo existen en lotes viejos
  y se conservan para poder mostrarlos (ver Decisión 5).
- `status` (`string`): `PENDING`, `SUCCESS` o `ERROR`.
- `apiResponse` (`object`): respuesta de la API cuando el registro fue exitoso.
- `errorDetail` (`string`): código HTTP y detalle cuando falló (por ejemplo,
  `[400] Solicitud ya resuelta`).
- `processedAt` (`date`): cuándo se procesó.
- Índices por `status` y por `batch`, para que el proceso programado encuentre rápido los
  pendientes de un lote.

### Vehiculo (`Vehicle`)

- `plate` (`string`, único, en mayúsculas): patente.
- `brand`, `model`, `year`: marca, modelo y año.
- `type` (`string`): uno de 13 tipos (Auto, Utilitario, Pick up, Camión volcador, Camión
  regador, Microómnibus furgón, etc.), compartidos con TarifaVehiculo.
- `engineNumber`, `chassisNumber`, `rnpa`, `seccional`: documentación del vehículo.
- `maxHours` (`int`), `contractDuration` (`int`), `contractStartDate` (`date`): tope de horas
  y datos del contrato.
- `owner` (FK → Propietario), `currentDriver` (FK → Chofer).
- `status` (`string`): `AVAILABLE`, `MAINTENANCE` u `OUT_OF_SERVICE`.

### Chofer (`Driver`) y Propietario (`Owner`)

- Chofer: `nationalId` (DNI, único), `name`, `surname`, `taxId` (CUIT/CUIL).
- Propietario: `name` y `taxId` (CUIT, único).
- Ambos: `nationality` (por defecto Argentina), `email`, `realAddress` (domicilio real),
  `legalAddress` (domicilio legal), `active`.

### TarifaVehiculo (`VehicleRate`)

- `vehicleType` (`string`): mismo catálogo de tipos que Vehiculo.
- `hourlyRate` (`decimal`): valor por hora.
- `validFrom` (`date`): desde cuándo rige.
- `decreeNumber` (`string`): decreto que la fija.

### SolicitudVehiculo _(propuesta)_

- `area` (`string`): área que pide; se toma del usuario y es el campo por el que se filtra la
  visibilidad (RF-41).
- `createdBy` (FK → Usuario).
- `date`, `startTime`, `endTime`: fecha y horario.
- `destination`, `reason` (`string`): destino y motivo.
- `passengers` (`int`), `vehicleType` (`string`), `needsDriver` (`boolean`).
- `status` (`string`): `PENDIENTE`, `EN_NEGOCIACION`, `ASIGNADA`, `FINALIZADA`,
  `RECHAZADA` o `CANCELADA`.
- `vehicle` (FK → Vehiculo, nulo), `driver` (FK → Chofer, nulo): lo asignado.
- `rejectionReason` (`string`, nulo).

### MensajeSolicitud _(propuesta)_

- `request` (FK → SolicitudVehiculo), `author` (FK → Usuario).
- `kind` (`string`): `MENSAJE`, `PROPUESTA`, `ACEPTACION`, `RECHAZO`, `ASIGNACION`,
  `CANCELACION`.
- `text` (`string`), `proposal` (`object`, nulo): la alternativa propuesta (fecha, horario,
  tipo de vehículo).
- `createdAt` (`date`).

## Decisiones de diseño

### Decisión 1 — Rol por sistema como atributo del Usuario, y permisos en código

Se consideró guardar los permisos como datos (una colección de roles con su lista de
permisos, o una lista de permisos por usuario). Se descartó: los roles son pocos y fijos, y
guardar permisos en la base obliga a sincronizar datos cada vez que cambia lo que puede
hacer un rol. Cada usuario guarda solo **qué rol tiene en cada sistema** (`suaRole`,
`rodadosRole`) y si es Administrador; qué permisos da cada rol vive en un único archivo del
backend (`src/utils/roles.js`), y las rutas preguntan por permisos, no por nombres de rol.
El esquema anterior (un rol global más un rol por módulo, con tres módulos) generaba
combinaciones sin sentido —por ejemplo, poder cargar lotes sin poder ver su estado—, y se
reemplazó con una migración automática al arrancar el backend (RF-13).

### Decisión 2 — Lote y registros separados, no un único documento con un arreglo

Se consideró guardar los registros como un arreglo dentro del documento del lote. Se
descartó porque un lote puede tener hasta 5000 registros, cada uno con la respuesta de la
API: el documento crecería hacia el límite de tamaño de MongoDB y cada actualización de un
registro reescribiría el lote completo. Con una colección aparte, cada registro se
actualiza solo, el avance del lote se lleva con contadores (`processed`, `errorsCount`) que
se incrementan de forma atómica, y el detalle se consulta filtrado (por ejemplo, solo los
errores) sin traer el resto.

### Decisión 3 — Datos propios del tipo en `extraData`, no columnas fijas

La leyenda y el área de destino se guardan en un objeto `extraData` en lugar de campos
fijos, porque cada tipo de proceso de la API necesita datos distintos y la API v2 todavía
va a sumar tipos (intervenciones, asignaciones). Los datos comunes y obligatorios
(`processType`, `scheduledAt`, `status`) sí son campos fijos, con validación del esquema;
la validación de `extraData` la hace el controlador según el tipo.

### Decisión 4 — Eliminación lógica en usuarios, lotes y registros

Ningún usuario, lote ni registro se borra físicamente desde la aplicación: se marca como
eliminado (`deleted`, `deletedAt`) con el plugin `mongoose-delete`, que además oculta los
eliminados de las consultas normales. El motivo es la trazabilidad: un lote ya modificó
solicitudes reales del SUA, y tiene que poder saberse qué se envió y quién lo cargó aunque
después se elimine de la lista o se dé de baja al usuario. Un usuario eliminado se puede
recuperar desde la consola (RF-12).

### Decisión 5 — Id de la solicitud como texto, conservando los datos de la API v1

La API v1 identificaba una solicitud por número de SUA y año; la v2 la identifica por un
id numérico. Se guarda `requestId` como texto (validado como entero positivo) para no
perder ceros ni depender del tamaño del número, y se conservan `sua` y `year` en los
registros viejos para que los lotes anteriores a la migración sigan mostrándose. Un
registro viejo sin `requestId` que llegara a procesarse falla con un mensaje que pide
recargarlo con el id.

### Decisión 6 — Transiciones de estado atómicas en la base

Cancelar un lote, tomarlo para procesar y reprogramarlo se hacen con una única operación
condicionada al estado actual (`findOneAndUpdate` con el estado esperado en el filtro), no
leyendo y guardando por separado. Así, si un usuario cancela un lote en el mismo instante
en que el proceso programado lo toma, solo una de las dos operaciones gana, y nunca se
ejecuta un lote cancelado ni se procesa dos veces el mismo lote.

### Decisión 7 — Visibilidad por área a partir del área del usuario _(propuesta)_

Las solicitudes de vehículo guardan el área del usuario que las crea, y el backend filtra
por esa área cuando quien consulta es Solicitante. Se descartó guardar una lista de
usuarios con acceso a cada solicitud: las áreas son el criterio que usa la Dirección, y si
alguien cambia de área ve automáticamente las solicitudes de la nueva, sin migrar datos.
