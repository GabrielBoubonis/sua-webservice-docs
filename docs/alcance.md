# Alcance del Proyecto

> **Nota:** este documento describe el alcance del sistema tal como está implementado
> (módulos de autenticación, Gestión SUA, procesamiento programado, Estado de cargas e
> Inicio) y el alcance **propuesto** del módulo Rodados, que todavía está en desarrollo. Lo
> propuesto se marca como tal para no mezclar "qué hace hoy" con "qué se va a construir".

---

## 1. Propósito del sistema

El sistema permite **resolver y derivar solicitudes del SUA de forma masiva y
programada**. Un operador carga un CSV con los ids de las solicitudes, completa una sola
vez los datos de la operación y elige cuándo se ejecuta; un proceso programado llama a la
API SUA v2 por cada solicitud y deja registrado el resultado de cada una, para consultarlo
y volver a cargar las que fallaron. Además, gestiona los usuarios y sus roles, y suma un
módulo en desarrollo para pedir y asignar vehículos de la flota (Rodados).

---

## 2. Alcance funcional

### 2.1 Autenticación y usuarios

- El ingreso es con **email y contraseña** propios del sistema, validados contra su base de
  datos. No hay integración con un sistema de autenticación institucional.
- Ante cualquier fallo de credenciales el sistema muestra siempre el **mismo mensaje
  genérico** ("Usuario o contraseña incorrectos"), sin indicar si el usuario existe (RF-02).
  Un servidor caído o mal configurado muestra otro mensaje, de conexión, para no confundir
  una falla técnica con una contraseña mal escrita.
- Tras **5 intentos fallidos** para el mismo usuario desde la misma IP (o 30 desde la misma
  IP) en 15 minutos, el login se bloquea temporalmente (RF-03).
- La sesión dura **12 horas** por defecto. Cambiar o blanquear la contraseña **cierra todas
  las sesiones** abiertas de ese usuario (RF-04).
- No hay registro público: los usuarios los crea un **Administrador**, desde la pantalla
  Usuarios o desde la consola del servidor (RF-06, RF-12, RNF-07).
- Cada usuario tiene un **rol en Gestión SUA**, un **rol en Rodados** y, aparte, la marca
  de **Administrador** (RF-08). El detalle de qué permite cada rol está en
  `stakeholders.md` (Modelo de roles y permisos).
- La política de contraseñas (8 a 64 caracteres, mayúscula, minúscula, número, carácter
  especial y sin espacios) se exige al crear, blanquear o cambiar una contraseña, no al
  ingresar (RNF-05).

### 2.2 Carga de lotes (Gestión SUA)

- El operador elige el **tipo de proceso**: Resolución o Derivación.
- Sube un **CSV con la columna `id`** de cada solicitud (o alias, o una sola columna sin
  encabezado). El sistema lo lee al instante y muestra una **vista previa**: filas válidas,
  duplicadas (se procesan una sola vez) e inválidas (RF-15 a RF-18). Con alguna fila
  inválida no se puede agendar.
- Completa los datos comunes a todo el lote:
  - **Resolución:** área que resuelve, fecha de resolución que se informa al SUA y leyenda
    de solución.
  - **Derivación:** área de destino y leyenda.
  - Las áreas frecuentes (Parques y Paseos 2098 y Parques y Paseos, futuras
    planificaciones 2115) se eligen de una lista; cualquier otra se carga por su id.
- Elige la **fecha y hora de ejecución**, que debe ser futura, y confirma.
- Un lote admite hasta **5000 solicitudes** (RF-22).

### 2.3 Procesamiento programado

- Cada **5 minutos** el backend busca lotes pendientes cuya hora ya llegó y los toma de a
  uno, cambiando su estado a Procesando de forma atómica (RF-23).
- Por cada solicitud llama a la API SUA v2 (`resolver` o `derivar`) con una pausa de 200 ms
  entre llamadas y un tiempo máximo de 30 segundos por llamada (RNF-01, RNF-02).
- Un registro es **exitoso solo si la API responde 200 OK** (RF-26). Cualquier otra
  respuesta queda como error con su código y su detalle; el lote sigue con el resto.
- Al terminar, el lote pasa a **Completado**, aunque tenga errores.
- **No hay reintento automático** de los registros fallidos: se descargan como CSV desde
  Estado de cargas y se vuelven a cargar como un lote nuevo cuando se corrige la causa.

### 2.4 Estado de cargas

- Lista todos los lotes con su avance, filtrable por estado, y se refresca sola mientras
  haya lotes pendientes o en proceso (RF-30, RF-31).
- Permite ver y descargar los resultados y los errores de cada lote (RF-33).
- Permite **cancelar** un lote pendiente y **reprogramarlo**, hasta 15 minutos antes de su
  ejecución, y **eliminar** los cancelados o los que fallaron por completo (RF-34 a RF-36).
- Un **Operador** solo gestiona sus propios lotes; un **Supervisor** gestiona los de
  cualquiera y es el único, junto al Administrador, que puede eliminar (RF-37).

### 2.5 Inicio

- Resume la actividad: lotes pendientes, en proceso, con errores y la próxima ejecución
  (RF-38).
- Muestra los accesos a los módulos habilitados para el usuario y los últimos lotes con su
  avance (RF-39).

### 2.6 Rodados _(propuesto)_

- Un **Solicitante** pide un vehículo indicando fecha, horario, destino, motivo, cantidad
  de personas, tipo de vehículo y si necesita chofer (RF-40).
- Un **Encargado de vehículos** toma la solicitud y puede asignar vehículo y chofer,
  proponer una alternativa o rechazarla con un motivo (RF-43 a RF-45).
- Si hubo una propuesta, el área la acepta o la rechaza; toda la negociación queda en un
  hilo de mensajes de la solicitud (RF-44, RF-46).
- Estados: **Pendiente → En negociación → Asignada → Finalizada**, más **Rechazada** y
  **Cancelada** (ver `diagramas/estados-solicitud-vehiculo.puml`).
- **Visibilidad por área:** un Solicitante ve solo las solicitudes de su área; un Encargado
  ve todas. El filtro lo aplica el backend, no la pantalla (RF-41, RF-42).
- Al asignar, el sistema avisa si el vehículo está ocupado en ese horario o fuera de
  servicio (RF-47).
- El Encargado administra la flota: vehículos, choferes, propietarios y tarifas (RF-49).
- **Estado actual:** la pantalla muestra un calendario semanal con datos de ejemplo y el
  menú del módulo marcado como "Próximamente"; el backend tiene los modelos de vehículo,
  chofer, propietario y tarifa, y el alta y consulta de los tres primeros.

---

## 3. Fuera de alcance

- **Carga o modificación individual de solicitudes**: el sistema trabaja por lotes; una
  solicitud suelta se resuelve desde el SUA.
- **Intervenciones y asignaciones del SUA**: el modelo de lote prevé esos tipos, pero la
  API v2 todavía no tiene endpoints definidos para ellos; el backend los rechaza.
- **Reintento automático de registros fallidos**: se decidió que un error se revise antes
  de reenviar (puede ser una solicitud ya resuelta o un área mal cargada); la recarga es
  manual, con el CSV de errores.
- **Lectura de solicitudes del SUA**: el sistema no consulta el estado de las solicitudes
  antes de enviarlas; confía en los ids del CSV y en la respuesta de la API.
- **Configuración del gateway y de la API**: las rutas, la publicación de la API y la
  emisión de la API key las administra el equipo de APIs municipales.
- **Notificaciones** por email o mensajería (de lotes terminados o de solicitudes de
  vehículos): no están contempladas en esta etapa.
- **Aprobación previa de un jefe de área en Rodados**: el modelo de permisos lo permite
  agregar como un paso más, pero no forma parte del alcance actual.

---

## 4. Actores y sistemas externos involucrados

Coherente con el documento de Stakeholders: todo actor mencionado en este Alcance
corresponde a uno ya identificado allí.

| Actor / Sistema | Interacción con el sistema |
|---|---|
| Áreas operativas (Operador) | Cargan y programan lotes, siguen su estado, recargan errores |
| Supervisores de área (Supervisor) | Controlan, reprograman, cancelan y eliminan lotes de cualquiera |
| Personal con rol Consulta | Consulta el estado y los resultados de los lotes |
| Centro de Informática Local (Administrador) | Gestiona usuarios y roles, configura y despliega el sistema |
| Áreas que piden vehículos (Solicitante) | Piden vehículos y negocian con los encargados _(propuesto)_ |
| Encargados de vehículos | Asignan vehículos y choferes, administran la flota _(propuesto)_ |
| SUA (API v2) | Recibe las resoluciones y derivaciones de cada registro |
| Gateway de APIs (Gravitee) | Valida la API key y enruta las llamadas a la API SUA |

---

## 5. Restricciones y supuestos

- La API SUA v2 se está probando en el **gateway de testing** (`t-apimgw.rosario.gob.ar`),
  que usa un certificado TLS no confiable; por eso la verificación TLS está deshabilitada
  en esta etapa y debe habilitarse en producción (RNF-12).
- La versión de la API (`/v2`) va en cada endpoint, no en la configuración, porque no todos
  los endpoints del SUA usan la misma versión. `ROSARIO_API_URL` es la base sin versión.
- Se asume que una respuesta **200 OK** de la API significa que la operación se aplicó en
  el SUA; es el criterio de éxito definido para la API v2.
- El backend corre en **una sola instancia**: el proceso programado y el límite de intentos
  de login no están preparados para varias instancias en paralelo (RNF-04).
- El frontend y el backend se despliegan **juntos**: comparten el formato de usuario y de
  permisos.

---

## 6. Identificación de entidades

- Cada **solicitud del SUA** se identifica por su **id numérico** en la API v2 (por
  ejemplo, `8148633`). Los lotes de la API v1 usaban número de SUA + año; esos datos se
  conservan solo para mostrar lotes viejos.
- Cada **lote** se identifica por su id interno (ObjectId de MongoDB) y cada **registro**
  de un lote por el suyo, vinculado al lote.
- Cada **usuario** se identifica por su **email**, que es único.
