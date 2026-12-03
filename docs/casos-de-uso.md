# Casos de uso

## Diagrama general

_El código PlantUML se encuentra en `diagramas/casos-de-uso.puml`._
_Visualizar en [plantuml.com](https://www.plantuml.com/plantuml/uml/)._

### Actores identificados

**Actores principales** (inician los casos de uso, son los roles del sistema):

- **Consulta** — rol de Gestión SUA de solo lectura. Consulta el estado y los resultados de los lotes.
- **Operador** — rol de Gestión SUA. Agenda lotes y gestiona los propios.
- **Supervisor** — rol de Gestión SUA. Como el Operador, pero gestiona los lotes de cualquiera y puede eliminarlos.
- **Administrador** — personal del CIL. Gestiona usuarios y roles; tiene además todos los permisos de los demás roles.
- **Solicitante** — rol de Rodados. Pide vehículos para su área _(módulo propuesto)_.
- **Encargado de vehículos** — rol de Rodados. Asigna vehículos y administra la flota _(módulo propuesto)_.
- **Planificador** — el proceso programado del backend, que se dispara cada 5 minutos. No es una persona, pero inicia CU-07.

**Actores secundarios** (sistemas externos que participan, pero no inician):

- **API SUA v2 (a través del gateway)** — recibe las resoluciones y derivaciones de cada registro y responde con un código HTTP.

### Relaciones principales

| Relación | Casos involucrados | Motivo |
|---|---|---|
| `<<include>>` | CU-05 incluye CU-06 | No se puede agendar un lote sin leer y validar antes el CSV. |
| `<<extend>>` | CU-09 extiende CU-08 | Solo se descargan resultados o errores de un lote completado. |
| `<<extend>>` | CU-10 extiende CU-08 | Solo se cancela un lote pendiente, desde Estado de cargas. |
| `<<extend>>` | CU-11 extiende CU-08 | Solo se reprograma un lote pendiente o cancelado, desde Estado de cargas. |
| `<<extend>>` | CU-12 extiende CU-08 | Solo se elimina un lote cancelado o que falló por completo. |
| `<<extend>>` | CU-15 extiende CU-13 | El área solo responde si un encargado propuso una alternativa. |

El Administrador puede iniciar todos los casos de uso; en el diagrama solo se lo vincula a
los exclusivos (CU-02, CU-03) para no saturarlo. CU-07 lo inicia el Planificador y no
depende de que haya un usuario conectado.

---

## CU-01 — Iniciar sesión

| Campo | Detalle |
|-------|---------|
| Identificador | CU-01 |
| Nombre | Iniciar sesión |
| Descripción | Un usuario se identifica con su email y contraseña para acceder a los módulos que permiten sus roles. |
| Actores | Principal: Consulta, Operador, Supervisor, Administrador, Solicitante, Encargado / Secundario: — |
| Precondiciones | El usuario fue dado de alta por un Administrador y no está eliminado. |
| Postcondiciones | Éxito: el usuario queda autenticado y ve el inicio con sus módulos. / Fallo: el acceso es denegado y el usuario permanece en la pantalla de ingreso. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario accede a la aplicación. | El sistema muestra el formulario de email y contraseña. |
| 2 | El usuario ingresa sus credenciales y confirma. | El sistema verifica que el usuario no esté bloqueado por intentos fallidos.<br>• 2.1 Si superó el límite (RF-03), el sistema deberá rechazar el intento e indicar que espere unos minutos. |
| 3 | — | El sistema busca el usuario por email (sin distinguir mayúsculas) y compara la contraseña con el hash guardado.<br>• 3.1 Si no coincide o el usuario no existe, el sistema deberá mostrar "Usuario o contraseña incorrectos" y sumar un intento fallido (RF-02). |
| 4 | — | El sistema emite un token de sesión y muestra el inicio con los módulos que permiten los roles del usuario (RF-11). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El servidor no responde o responde un error que no es de credenciales. | El sistema muestra "No se pudo conectar con el servidor. Intentá nuevamente.", distinto del mensaje de credenciales. |
| E2 | La sesión venció (12 horas) o la contraseña del usuario se cambió o blanqueó en otro lado. | La siguiente petición recibe 401 y el sistema vuelve a la pantalla de ingreso. |
| E3 | El usuario marcó "Recordar usuario". | El sistema precarga su email en el próximo ingreso, sin guardar la contraseña. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | El sistema deberá completar los pasos 2 al 4 sin demora perceptible. |
| Frecuencia | Al menos una vez por usuario por jornada. |
| Importancia | Vital |
| Urgencia | Inmediatamente |

---

## CU-02 — Gestionar usuarios y roles

| Campo | Detalle |
|-------|---------|
| Identificador | CU-02 |
| Nombre | Gestionar usuarios y roles |
| Descripción | El Administrador da de alta, edita o elimina usuarios y les asigna un rol en Gestión SUA, un rol en Rodados y, si corresponde, la marca de Administrador. |
| Actores | Principal: Administrador / Secundario: — |
| Precondiciones | El Administrador inició sesión (CU-01). |
| Postcondiciones | Éxito: el usuario queda creado, modificado o eliminado con sus accesos. / Fallo: no se altera ningún usuario. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El Administrador accede a Usuarios. | El sistema muestra la tabla de usuarios con su área y un resumen de accesos, el buscador y los totales. |
| 2 | El Administrador elige "Nuevo usuario". | El sistema muestra el formulario: nombre, apellido, email, contraseña inicial, área, Administrador, rol en Gestión SUA y rol en Rodados. |
| 3 | El Administrador completa los datos y elige los roles. | El sistema muestra debajo de cada rol qué permite, y marca qué requisitos de la contraseña faltan.<br>• 3.1 Si elige Solicitante de Rodados sin área, el sistema deberá rechazar el guardado y pedir el área (RF-10). |
| 4 | El Administrador confirma. | El sistema crea el usuario y lo muestra en la tabla.<br>• 4.1 Si el email ya existe, el sistema deberá rechazar el alta con "Ya existe un usuario con ese email". |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El Administrador edita un usuario existente. | El sistema abre el mismo formulario sin la contraseña, con los datos y roles actuales. |
| E2 | El Administrador intenta quitarse la marca de Administrador o eliminarse. | El sistema lo rechaza (RF-09); en la tabla no se ofrece "Eliminar" sobre el propio usuario. |
| E3 | El Administrador elimina un usuario. | El sistema pide confirmación y lo elimina de forma lógica; sus lotes siguen visibles (RF-06). |
| E4 | No hay acceso a la web (por ejemplo, no existe ningún Administrador). | El CIL usa la herramienta de consola del servidor (RF-12). |

| Campo | Detalle |
|-------|---------|
| Rendimiento | El sistema deberá guardar sin demora perceptible. |
| Frecuencia | Baja: unas pocas veces al mes. |
| Importancia | Vital |
| Urgencia | Hay presión |

---

## CU-03 — Blanquear contraseña de un usuario

| Campo | Detalle |
|-------|---------|
| Identificador | CU-03 |
| Nombre | Blanquear contraseña de un usuario |
| Descripción | El Administrador define una contraseña nueva para un usuario que no puede ingresar. |
| Actores | Principal: Administrador / Secundario: — |
| Precondiciones | El Administrador inició sesión; el usuario existe. |
| Postcondiciones | Éxito: el usuario tiene una contraseña nueva y sus sesiones abiertas se cerraron. / Fallo: la contraseña no cambia. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El Administrador elige "Blanquear" en un usuario. | El sistema muestra el modal con la contraseña nueva y su confirmación. |
| 2 | El Administrador escribe la contraseña o elige "Generar". | El sistema valida la política en vivo; si se generó, la muestra con la opción "Copiar". |
| 3 | El Administrador confirma. | El sistema guarda la contraseña, registra la fecha del cambio (invalida los tokens anteriores) y avisa que se cerraron las sesiones del usuario. |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | La contraseña no cumple la política. | El sistema no habilita la confirmación; si la recibe igual, el backend la rechaza indicando qué falta. |
| E2 | Las dos contraseñas no coinciden. | El sistema indica "Las contraseñas no coinciden." y no habilita la confirmación. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Baja. |
| Importancia | Alta |
| Urgencia | Hay presión |

---

## CU-04 — Cambiar la contraseña propia

| Campo | Detalle |
|-------|---------|
| Identificador | CU-04 |
| Nombre | Cambiar la contraseña propia |
| Descripción | Cualquier usuario reemplaza su contraseña indicando la actual. |
| Actores | Principal: Consulta, Operador, Supervisor, Administrador, Solicitante, Encargado / Secundario: — |
| Precondiciones | El usuario inició sesión. |
| Postcondiciones | Éxito: la contraseña cambió, la sesión actual sigue activa y las demás se cerraron. / Fallo: la contraseña no cambia. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario abre su menú y elige "Cambiar contraseña". | El sistema muestra contraseña actual, nueva y confirmación. |
| 2 | El usuario completa los campos y confirma. | El sistema verifica la contraseña actual.<br>• 2.1 Si es incorrecta, el sistema deberá rechazar el cambio con "La contraseña actual es incorrecta". |
| 3 | — | El sistema verifica la política y que la nueva sea distinta de la actual, guarda el cambio y entrega un token nuevo para la sesión en uso (RF-05). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | La nueva contraseña es igual a la actual. | El sistema rechaza el cambio con "La nueva contraseña debe ser distinta de la actual". |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Baja: al recibir la cuenta y cada tanto. |
| Importancia | Alta |
| Urgencia | Puede esperar |

---

## CU-05 — Agendar un lote

| Campo | Detalle |
|-------|---------|
| Identificador | CU-05 |
| Nombre | Agendar un lote |
| Descripción | El usuario programa la resolución o derivación de un conjunto de solicitudes del SUA cargadas desde un CSV. |
| Actores | Principal: Operador, Supervisor / Secundario: — |
| Precondiciones | El usuario inició sesión y tiene el permiso `lotes.crear`. |
| Postcondiciones | Éxito: el lote queda Pendiente con sus registros, a nombre del usuario. / Fallo: no se crea ningún lote. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario accede a Gestión SUA y elige el tipo de proceso. | El sistema muestra el formulario del tipo elegido. |
| 2 | El usuario carga el CSV. | El sistema lo valida (CU-06) y muestra la vista previa. |
| 3 | El usuario completa la leyenda y el área (y, en una Resolución, la fecha de resolución). | El sistema marca los datos que faltan en la barra inferior.<br>• 3.1 Si eligió "Otra área", el sistema deberá pedir un id de área entero positivo. |
| 4 | El usuario elige la fecha de ejecución y presiona "Agendar". | El sistema verifica que la fecha sea futura y pide confirmación con la cantidad de solicitudes, el área y la fecha.<br>• 4.1 Si la fecha ya pasó, el sistema deberá pedir una fecha futura. |
| 5 | El usuario confirma. | El sistema crea el lote y sus registros (sin duplicados), lo deja Pendiente y limpia el formulario. |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El backend rechaza el lote (más de 5000 registros, ids inválidos, tipo no soportado). | El sistema muestra el motivo devuelto por el backend y no crea el lote (RF-22). |
| E2 | Se pierde la conexión al confirmar. | El sistema informa que no se pudo agendar; el formulario conserva los datos. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | El alta de un lote de 5000 registros deberá completarse en pocos segundos. |
| Frecuencia | Varias veces por semana. |
| Importancia | Vital |
| Urgencia | Inmediatamente |

---

## CU-06 — Validar el archivo CSV

| Campo | Detalle |
|-------|---------|
| Identificador | CU-06 |
| Nombre | Validar el archivo CSV |
| Descripción | El sistema lee el CSV elegido o arrastrado y clasifica cada fila antes de permitir agendar. |
| Actores | Principal: Operador, Supervisor / Secundario: — |
| Precondiciones | El usuario está en Gestión SUA (CU-05). |
| Postcondiciones | Éxito: la vista previa muestra filas válidas, duplicadas e inválidas. / Fallo: el archivo se descarta con un mensaje que explica cómo corregirlo. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario elige o arrastra un archivo. | El sistema lo lee y busca la columna de id (RF-15).<br>• 1.1 Si tiene las columnas `sua` y `anio`, el sistema deberá rechazarlo explicando el formato nuevo (RF-16). |
| 2 | — | El sistema clasifica cada fila como Válida, Duplicada o Id inválido y muestra los totales (RF-17). |
| 3 | El usuario puede filtrar "solo filas con problemas". | El sistema muestra solo las duplicadas e inválidas, hasta 200 filas. |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El archivo está vacío o no tiene una columna de id reconocible. | El sistema informa "No se pudo leer el archivo" con el motivo. |
| E2 | Hay filas inválidas. | El sistema avisa que se corrija el archivo y no habilita "Agendar" (RF-18). |
| E3 | El usuario quiere otro archivo. | "Cambiar archivo" descarta la vista previa y vuelve a la zona de carga. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | La vista previa deberá aparecer al instante para archivos de hasta 5000 filas. |
| Frecuencia | Una o más veces por lote. |
| Importancia | Vital |
| Urgencia | Inmediatamente |

---

## CU-07 — Procesar un lote programado

| Campo | Detalle |
|-------|---------|
| Identificador | CU-07 |
| Nombre | Procesar un lote programado |
| Descripción | El Planificador toma los lotes cuya hora llegó y envía cada registro a la API SUA v2, registrando el resultado de cada uno. |
| Actores | Principal: Planificador / Secundario: API SUA v2 (gateway) |
| Precondiciones | Existe al menos un lote Pendiente con la hora de ejecución cumplida. |
| Postcondiciones | Éxito: el lote queda Completado y cada registro, exitoso o con error y su detalle. / Fallo: ante un error inesperado, el lote se marca Completado y el Planificador sigue con el próximo. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El Planificador se dispara (cada 5 minutos). | El sistema toma el lote pendiente más antiguo con la hora cumplida y lo pasa a Procesando de forma atómica (RF-23).<br>• 1.1 Si la vuelta anterior sigue en curso, el sistema deberá omitir esta. |
| 2 | — | Por cada registro pendiente, el sistema arma la dirección y el cuerpo según el tipo del lote (RF-24, RF-25) y llama a la API con la API key. |
| 3 | La API SUA responde. | El sistema marca el registro como exitoso si la respuesta es 200 OK y guarda la respuesta; si no, lo marca con error y guarda el código y el detalle (RF-26, RF-27). Suma el avance del lote. |
| 4 | — | El sistema espera 200 ms y sigue con el próximo registro. |
| 5 | — | Al terminar, el sistema marca el lote como Completado y busca el siguiente lote listo. |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | La API no responde en 30 segundos o no hay red. | El registro queda con error y el detalle de la falla; el lote continúa (RNF-02, RNF-03). |
| E2 | El gateway responde 404 "No context-path matches the request URI". | El registro queda con error; indica que `ROSARIO_API_URL` no corresponde a ninguna API publicada en el gateway. |
| E3 | Un registro viejo no tiene id de solicitud (formato SUA + año). | El registro queda con error pidiendo recargarlo con el id. |
| E4 | El lote se canceló justo antes de su hora. | El Planificador no lo toma, porque solo toma lotes en estado Pendiente. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Un lote de 5000 registros demora al menos 17 minutos solo por las pausas, más la respuesta de la API. |
| Frecuencia | Cada 5 minutos se revisa; los lotes se ejecutan varias veces por semana. |
| Importancia | Vital |
| Urgencia | Inmediatamente |

---

## CU-08 — Consultar el estado de cargas

| Campo | Detalle |
|-------|---------|
| Identificador | CU-08 |
| Nombre | Consultar el estado de cargas |
| Descripción | El usuario consulta todos los lotes, su avance y su estado. |
| Actores | Principal: Consulta, Operador, Supervisor / Secundario: — |
| Precondiciones | El usuario tiene el permiso `lotes.ver`. |
| Postcondiciones | El usuario ve el estado actualizado de los lotes; no se modifica nada. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario accede a Estado de cargas. | El sistema muestra la tabla de lotes y los filtros con la cantidad de cada estado (RF-30). |
| 2 | El usuario elige un filtro. | El sistema muestra solo los lotes de ese estado. |
| 3 | — | Mientras haya lotes pendientes o en proceso, el sistema actualiza la tabla sola y muestra el avance de los que están en proceso (RF-31). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | No hay lotes con el filtro elegido. | El sistema muestra un estado vacío con el texto correspondiente. |
| E2 | El lote pertenece a un usuario eliminado. | El sistema lo muestra igual, con el nombre de quien lo cargó. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | La tabla deberá cargarse en menos de un par de segundos. |
| Frecuencia | Varias veces al día. |
| Importancia | Alta |
| Urgencia | Hay presión |

---

## CU-09 — Descargar resultados y errores de un lote

| Campo | Detalle |
|-------|---------|
| Identificador | CU-09 |
| Nombre | Descargar resultados y errores de un lote |
| Descripción | El usuario ve los registros exitosos o fallidos de un lote completado y los descarga en CSV. |
| Actores | Principal: Consulta, Operador, Supervisor / Secundario: — |
| Precondiciones | El lote está Completado (CU-08). |
| Postcondiciones | El usuario obtiene el CSV; no se modifica nada. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario elige "Resultados" o "Errores" en un lote. | El sistema muestra el detalle con el id de cada solicitud y su estado o error. |
| 2 | El usuario elige descargar. | El sistema genera `resultados_lote.csv` o `errores_lote.csv` con la columna `id` (ver `formato-csv.md`). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El lote no tiene registros exitosos (o no tiene errores). | El sistema no ofrece esa acción. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Por cada lote con errores. |
| Importancia | Alta |
| Urgencia | Hay presión |

---

## CU-10 — Cancelar un lote

| Campo | Detalle |
|-------|---------|
| Identificador | CU-10 |
| Nombre | Cancelar un lote |
| Descripción | El usuario frena un lote pendiente antes de que se ejecute. |
| Actores | Principal: Operador (solo lotes propios), Supervisor / Secundario: — |
| Precondiciones | El lote está Pendiente y faltan más de 15 minutos para su ejecución. |
| Postcondiciones | Éxito: el lote queda Cancelado. / Fallo: el lote sigue Pendiente. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario elige "Cancelar" en un lote. | El sistema pide confirmación con el botón en rojo. |
| 2 | El usuario confirma. | El sistema verifica que el lote siga Pendiente y que el usuario pueda gestionarlo, y lo cancela de forma atómica.<br>• 2.1 Si el Operador no es el autor, el sistema deberá rechazarlo con "Solo podés modificar los lotes que cargaste vos" (RF-37). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El lote ya empezó a procesarse. | El sistema rechaza la cancelación: "Solo se pueden cancelar lotes pendientes." |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Ocasional. |
| Importancia | Alta |
| Urgencia | Inmediatamente |

---

## CU-11 — Reprogramar un lote

| Campo | Detalle |
|-------|---------|
| Identificador | CU-11 |
| Nombre | Reprogramar un lote |
| Descripción | El usuario cambia la fecha de ejecución de un lote pendiente o reactiva uno cancelado. |
| Actores | Principal: Operador (solo lotes propios), Supervisor / Secundario: — |
| Precondiciones | El lote está Pendiente (con más de 15 minutos de margen) o Cancelado. |
| Postcondiciones | Éxito: el lote queda Pendiente con la nueva fecha. / Fallo: el lote no cambia. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El usuario elige "Cambiar fecha". | El sistema pide la nueva fecha y hora. |
| 2 | El usuario la ingresa y confirma. | El sistema verifica que sea al menos un minuto en el futuro y que el usuario pueda gestionar el lote, y la guarda dejando el lote Pendiente (RF-35, RF-37). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El lote cambió de estado mientras se editaba. | El sistema pide actualizar la pantalla y no aplica el cambio. |
| E2 | Faltan menos de 15 minutos para la ejecución. | El sistema rechaza el cambio por estar bloqueado. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Ocasional. |
| Importancia | Media |
| Urgencia | Hay presión |

---

## CU-12 — Eliminar un lote

| Campo | Detalle |
|-------|---------|
| Identificador | CU-12 |
| Nombre | Eliminar un lote |
| Descripción | El Supervisor quita de la lista un lote que quedó sin efecto. |
| Actores | Principal: Supervisor / Secundario: — |
| Precondiciones | El lote está Cancelado, o Completado con todos sus registros fallidos. |
| Postcondiciones | Éxito: el lote y sus registros quedan eliminados de forma lógica. / Fallo: el lote no cambia. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El Supervisor elige "Eliminar". | El sistema pide confirmación con el botón en rojo. |
| 2 | El Supervisor confirma. | El sistema verifica el estado del lote y lo elimina junto con sus registros (RF-36). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El lote tiene algún registro exitoso. | El sistema lo rechaza: "No se puede eliminar un lote con resultados correctos." |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Baja. |
| Importancia | Baja |
| Urgencia | Puede esperar |

---

## CU-13 — Solicitar un vehículo _(propuesto)_

| Campo | Detalle |
|-------|---------|
| Identificador | CU-13 |
| Nombre | Solicitar un vehículo |
| Descripción | Un área pide un vehículo para una tarea. |
| Actores | Principal: Solicitante / Secundario: — |
| Precondiciones | El usuario tiene rol Solicitante y un área asignada. |
| Postcondiciones | Éxito: la solicitud queda Pendiente, visible para su área y para los encargados. / Fallo: no se crea. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El Solicitante elige "Nueva solicitud". | El sistema muestra el formulario con el área del usuario ya fijada. |
| 2 | El Solicitante completa fecha, horario, destino, motivo, personas, tipo de vehículo y si necesita chofer, y envía. | El sistema valida los datos y crea la solicitud Pendiente (RF-40). |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | El horario de fin es anterior al de inicio, o la fecha ya pasó. | El sistema rechaza el envío indicando el dato. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Varias veces por semana por área. |
| Importancia | Alta |
| Urgencia | Hay presión |

---

## CU-14 — Gestionar una solicitud de vehículo _(propuesto)_

| Campo | Detalle |
|-------|---------|
| Identificador | CU-14 |
| Nombre | Gestionar una solicitud de vehículo |
| Descripción | El Encargado asigna un vehículo y chofer, propone una alternativa o rechaza la solicitud. |
| Actores | Principal: Encargado de vehículos / Secundario: — |
| Precondiciones | Existe una solicitud Pendiente o En negociación. |
| Postcondiciones | Éxito: la solicitud queda Asignada, En negociación o Rechazada, con el mensaje registrado. / Fallo: no cambia. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El Encargado abre una solicitud desde el calendario. | El sistema muestra el detalle, el hilo de mensajes y los vehículos disponibles. |
| 2 | El Encargado elige vehículo y chofer. | El sistema avisa si el vehículo está ocupado en ese horario o fuera de servicio (RF-47). |
| 3 | El Encargado confirma la asignación. | El sistema pasa la solicitud a Asignada y lo registra en el hilo. |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | No hay disponibilidad. | El Encargado propone otra fecha, horario o tipo; la solicitud pasa a En negociación (RF-44). |
| E2 | La solicitud no puede atenderse. | El Encargado la rechaza con un motivo obligatorio (RF-45). |
| E3 | Termina el uso del vehículo. | El Encargado la marca como Finalizada (RF-48). |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Diaria. |
| Importancia | Alta |
| Urgencia | Hay presión |

---

## CU-15 — Responder una propuesta _(propuesto)_

| Campo | Detalle |
|-------|---------|
| Identificador | CU-15 |
| Nombre | Responder una propuesta |
| Descripción | El área acepta o rechaza la alternativa que propuso un encargado. |
| Actores | Principal: Solicitante / Secundario: — |
| Precondiciones | La solicitud está En negociación y pertenece al área del usuario. |
| Postcondiciones | Aceptada: la solicitud vuelve al Encargado para asignar con los datos nuevos. / Rechazada: queda Cancelada, o el área sigue negociando por mensaje. |

### Secuencia normal

| # | Acción (actor) | Reacción (sistema) |
|---|----------------|--------------------|
| 1 | El Solicitante abre la solicitud en negociación. | El sistema muestra la propuesta y el hilo de mensajes. |
| 2 | El Solicitante acepta o rechaza, con un mensaje opcional. | El sistema registra la respuesta en el hilo y actualiza el estado. |

### Excepciones

| # | Situación | Respuesta del sistema |
|---|-----------|-----------------------|
| E1 | Otro integrante del área ya respondió. | El sistema muestra la respuesta registrada y no permite responder dos veces. |

| Campo | Detalle |
|-------|---------|
| Rendimiento | Sin demora perceptible. |
| Frecuencia | Ocasional. |
| Importancia | Media |
| Urgencia | Hay presión |
