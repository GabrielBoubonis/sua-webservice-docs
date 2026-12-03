# Historias de usuario
_Presentar al menos una historia de usuario representativa por módulo._
_Cada historia debe incluir formato clásico, criterios de aceptación y validación INVEST._

---

## HU-01 — Inicio de sesión en el sistema

| Campo | Detalle |
|-------|---------|
| Historia | Como usuario del sistema, quiero ingresar con mi email y contraseña, para acceder a los módulos habilitados para mis roles. |
| Módulo | Autenticación y gestión de usuarios |
| Requisitos relacionados | RF-01, RF-02, RF-03, RF-04, RF-11 |

### Criterios de aceptación

1. Dado que ingreso un email y una contraseña válidos, cuando envío el formulario, el sistema me da acceso y me muestra el inicio con los módulos que permiten mis roles.
2. Dado que ingreso una contraseña incorrecta o un email inexistente, cuando envío el formulario, el sistema muestra "Usuario o contraseña incorrectos", sin indicar cuál de los dos datos falló.
3. Dado que fallé 5 veces seguidas con el mismo usuario en 15 minutos, cuando intento de nuevo, el sistema me indica que espere unos minutos, aunque esta vez la contraseña sea correcta.
4. Dado que el servidor no responde, cuando envío el formulario, el sistema muestra un mensaje de problema de conexión, distinto del de credenciales.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Parcial | Es la base de la que dependen las demás historias (nadie llega a ninguna pantalla sin ingresar). Es una dependencia estructural, no de negocio. |
| Negociable | Sí | El mecanismo de sesión (JWT, vigencia de 12 horas) puede cambiarse sin afectar los criterios, que solo exigen el acceso y los mensajes. |
| Valiosa | Sí | Se verifica con el criterio 1: sin un ingreso exitoso no se puede usar ninguna función del sistema. |
| Estimable | Sí | Las reglas están cerradas en RF-01 a RF-04: dos campos, un mensaje genérico y un límite de intentos con valores concretos. |
| Pequeña | Sí | Se limita al ingreso; el cambio de contraseña y el alta de usuarios son otras historias (HU-02, HU-03). |
| Verificable | Sí | Se comprueba con el criterio 3: tras 5 fallos, el sexto intento con la contraseña correcta responde 429 y el mensaje de espera. |

---

## HU-02 — Cambiar mi propia contraseña

| Campo | Detalle |
|-------|---------|
| Historia | Como usuario del sistema, quiero cambiar mi contraseña indicando la actual, para reemplazar la que me dio el administrador por una que solo yo conozca. |
| Módulo | Autenticación y gestión de usuarios |
| Requisitos relacionados | RF-04, RF-05, RNF-05 |

### Criterios de aceptación

1. Dado que ingreso mi contraseña actual y una nueva que cumple la política, cuando confirmo, el sistema la guarda, mantiene mi sesión abierta y cierra las que tenía en otros equipos.
2. Dado que la contraseña actual que ingreso es incorrecta, cuando confirmo, el sistema rechaza el cambio y lo indica.
3. Dado que la nueva contraseña no cumple algún requisito, mientras la escribo el sistema marca qué requisitos faltan y no habilita el botón de guardar.
4. Dado que la nueva contraseña es igual a la actual, cuando confirmo, el sistema rechaza el cambio.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Solo depende del ingreso (HU-01); no necesita lotes ni otros usuarios cargados. |
| Negociable | Sí | Dónde se accede (menú del usuario) y cómo se muestran los requisitos pueden cambiar sin alterar el valor. |
| Valiosa | Sí | Se verifica con el criterio 1: la contraseña inicial la conoce el administrador; sin esta historia nunca deja de conocerla. |
| Estimable | Sí | La política está definida en RNF-05 y compartida entre frontend y backend. |
| Pequeña | Sí | Un formulario de tres campos y un endpoint. |
| Verificable | Sí | Se comprueba con el criterio 1: después del cambio, un token emitido antes en otro navegador recibe 401. |

---

## HU-03 — Gestionar usuarios y sus roles

| Campo | Detalle |
|-------|---------|
| Historia | Como Administrador, quiero dar de alta, editar y eliminar usuarios y asignarles un rol en cada sistema, para controlar quién puede hacer qué. |
| Módulo | Autenticación y gestión de usuarios |
| Requisitos relacionados | RF-06, RF-08, RF-09, RF-10, RF-11, RNF-07 |

### Criterios de aceptación

1. Dado que soy Administrador, cuando creo un usuario con nombre, apellido, email, una contraseña inicial que cumple la política, un rol en Gestión SUA y uno en Rodados, el sistema lo da de alta y muestra en la tabla un resumen de sus accesos (por ejemplo, "SUA: Operador").
2. Dado que elijo un rol en el formulario, el sistema muestra debajo, en una línea, qué permite ese rol.
3. Dado que asigno el rol Solicitante de Rodados a un usuario sin área, cuando guardo, el sistema rechaza el cambio y pide asignarle un área.
4. Dado que intento quitarme la marca de Administrador o eliminarme, el sistema lo impide.
5. Dado que elimino un usuario, cuando esa persona intenta ingresar, el sistema rechaza el acceso, y sus lotes siguen visibles en Estado de cargas.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Se prueba con un Administrador y usuarios de prueba, sin lotes cargados. |
| Negociable | Sí | Los nombres de los roles y su descripción pueden ajustarse sin cambiar el valor de la historia. |
| Valiosa | Sí | Se verifica con el criterio 1: sin alta de usuarios nadie más que el administrador inicial puede usar el sistema. |
| Estimable | Sí | Los roles y sus permisos están cerrados en `stakeholders.md` y en un único archivo del backend. |
| Pequeña | Sí | Alta, edición y baja de un usuario por vez; el blanqueo de contraseña es HU-04. |
| Verificable | Sí | Se comprueba con el criterio 3: la API responde 400 con el mensaje del área faltante. |

---

## HU-04 — Blanquear la contraseña de un usuario

| Campo | Detalle |
|-------|---------|
| Historia | Como Administrador, quiero blanquear la contraseña de un usuario que la olvidó, para que pueda volver a ingresar sin crear otra cuenta. |
| Módulo | Autenticación y gestión de usuarios |
| Requisitos relacionados | RF-04, RF-07, RNF-05 |

### Criterios de aceptación

1. Dado que elijo "Blanquear" en un usuario, cuando escribo una contraseña que cumple la política y confirmo, el sistema la guarda y cierra las sesiones abiertas de ese usuario.
2. Dado que elijo "Generar", el sistema crea una contraseña segura de 12 caracteres, la muestra y permite copiarla.
3. Dado que la contraseña no cumple la política, el sistema no habilita la confirmación.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Solo requiere un usuario existente. |
| Negociable | Sí | Que la contraseña se genere o se escriba es negociable; el valor es recuperar el acceso. |
| Valiosa | Sí | Se verifica con el criterio 1: sin blanqueo, un usuario que olvidó su contraseña queda afuera. |
| Estimable | Sí | Reutiliza la política y el modal de contraseña de HU-02. |
| Pequeña | Sí | Un modal y una actualización de un campo. |
| Verificable | Sí | Se comprueba con el criterio 1: el token anterior del usuario blanqueado recibe 401. |

---

## HU-05 — Agendar una resolución masiva

| Campo | Detalle |
|-------|---------|
| Historia | Como Operador, quiero cargar un CSV con los ids de las solicitudes atendidas y programar su resolución con una misma leyenda, para no tener que resolverlas una por una en el SUA. |
| Módulo | Carga de lotes (Gestión SUA) |
| Requisitos relacionados | RF-14, RF-15, RF-16, RF-17, RF-18, RF-19, RF-21, RF-22 |

### Criterios de aceptación

1. Dado que elijo "Resolución" y subo un CSV con la columna `id`, cuando el archivo se lee, el sistema muestra cuántas filas son válidas, cuántas duplicadas y cuántas inválidas.
2. Dado que el CSV tiene alguna fila con un id que no es un número entero, el sistema lo marca, explica cómo corregirlo y no permite agendar.
3. Dado que el CSV usa el formato anterior (columnas `sua` y `anio`), el sistema lo rechaza explicando que ahora se necesita el id de la solicitud.
4. Dado que completo el área, la fecha de resolución, la leyenda y una fecha de ejecución futura, cuando confirmo, el sistema agenda el lote con las filas válidas sin duplicados y lo muestra como Pendiente en Estado de cargas.
5. Dado que la fecha de ejecución ya pasó, cuando intento agendar, el sistema me pide una fecha futura.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Se puede agendar sin que la API SUA esté disponible: el envío ocurre después, en HU-07. |
| Negociable | Sí | Las áreas frecuentes de la lista pueden cambiar sin afectar el valor; siempre queda "Otra área". |
| Valiosa | Sí | Se verifica con el criterio 4: un solo formulario reemplaza cientos de resoluciones manuales. |
| Estimable | Sí | El formato del CSV y las validaciones están cerrados en `formato-csv.md` y RF-15 a RF-22. |
| Pequeña | No del todo | Junta la lectura del CSV, la vista previa y el formulario de resolución. Se decidió mantenerla junta porque ninguna parte tiene valor sola, pero la derivación se separó en HU-06. |
| Verificable | Sí | Se comprueba con el criterio 2: un CSV con una fila "abc" deja el botón deshabilitado y la fila marcada como "Id inválido". |

---

## HU-06 — Agendar una derivación masiva

| Campo | Detalle |
|-------|---------|
| Historia | Como Operador, quiero derivar un conjunto de solicitudes a otra área con un solo lote, para pasarlas al área que corresponde sin hacerlo una por una. |
| Módulo | Carga de lotes (Gestión SUA) |
| Requisitos relacionados | RF-14, RF-15, RF-18, RF-20, RF-21 |

### Criterios de aceptación

1. Dado que elijo "Derivación", el formulario pide el área de destino y la leyenda, sin fecha de resolución.
2. Dado que elijo "Otra área", el sistema pide el id del área y no permite agendar si no es un número entero positivo.
3. Dado que completo los datos y confirmo, el sistema agenda el lote como Derivación y lo muestra como Pendiente.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Parcial | Reutiliza la carga del CSV de HU-05; puede construirse después sin rehacerla. |
| Negociable | Sí | Las áreas de la lista son configurables. |
| Valiosa | Sí | Se verifica con el criterio 3: el pase masivo a otra área es tan frecuente como la resolución. |
| Estimable | Sí | Solo cambia el formulario y el cuerpo enviado a la API (RF-25). |
| Pequeña | Sí | Dos campos sobre la base de HU-05. |
| Verificable | Sí | Se comprueba con el criterio 2: "Otra área" con id vacío no habilita agendar. |

---

## HU-07 — Ejecutar automáticamente los lotes programados

| Campo | Detalle |
|-------|---------|
| Historia | Como Operador, quiero que el sistema envíe al SUA mi lote a la hora que elegí y registre el resultado de cada solicitud, para no tener que estar presente cuando se ejecuta. |
| Módulo | Procesamiento programado contra la API SUA v2 |
| Requisitos relacionados | RF-23 a RF-29, RNF-01 a RNF-03, RNF-18 |

### Criterios de aceptación

1. Dado que un lote llega a su hora de ejecución, a más tardar 5 minutos después el sistema lo pasa a Procesando y empieza a enviar sus solicitudes a la API SUA v2.
2. Dado que la API responde 200 OK para una solicitud, el sistema la marca como exitosa y guarda la respuesta.
3. Dado que la API responde cualquier otro código (por ejemplo, 204, 302, 400 o 500), el sistema marca esa solicitud con error, guarda el código y el detalle, y sigue con la siguiente.
4. Dado que se procesaron todas las solicitudes, el sistema marca el lote como Completado, con la cantidad de procesadas y de errores.
5. Dado que el lote fue cancelado antes de su hora, el sistema no lo ejecuta.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Parcial | Necesita lotes agendados (HU-05 o HU-06), que pueden crearse directo en la base para probarla. |
| Negociable | Sí | La frecuencia de revisión (5 minutos) y la pausa entre llamadas son ajustables. |
| Valiosa | Sí | Se verifica con el criterio 2: es la parte que efectivamente cierra las solicitudes en el SUA. |
| Estimable | Sí | Los endpoints, los cuerpos y el criterio de éxito están cerrados en RF-24 a RF-26. |
| Pequeña | Sí | Un proceso programado con un bucle por registro. |
| Verificable | Sí | Se comprueba con el criterio 3 contra una API simulada que responde 200, 201, 204, 302, 400 y 500: solo el registro con 200 queda exitoso. |

---

## HU-08 — Revisar el resultado de un lote y recargar los errores

| Campo | Detalle |
|-------|---------|
| Historia | Como Operador, quiero ver qué solicitudes de un lote fallaron y por qué, y descargarlas, para corregir la causa y volver a cargarlas. |
| Módulo | Estado de cargas |
| Requisitos relacionados | RF-30, RF-31, RF-32, RF-33 |

### Criterios de aceptación

1. Dado que un lote terminó con errores, en Estado de cargas figura como "Completado con errores" (o "Con errores" si fallaron todos) y ofrece la acción "Errores".
2. Dado que abro los errores, el sistema muestra cada id con su detalle (por ejemplo, "[404] No context-path matches the request URI.").
3. Dado que descargo el CSV de errores, el archivo tiene la columna `id` y puedo subirlo tal cual en Gestión SUA como un lote nuevo.
4. Dado que hay lotes en proceso, la lista se actualiza sola y muestra el avance.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Parcial | Necesita lotes procesados; se prueban con datos cargados directamente en la base. |
| Negociable | Sí | Las columnas del CSV descargado pueden ampliarse mientras se mantenga `id`. |
| Valiosa | Sí | Se verifica con el criterio 3: sin esta historia, los registros fallidos se perderían en un lote de cientos. |
| Estimable | Sí | Lectura de registros filtrada por estado y generación de un CSV. |
| Pequeña | Sí | Un modal y una descarga. |
| Verificable | Sí | Se comprueba con el criterio 3: el CSV descargado pasa la vista previa de Gestión SUA sin filas inválidas. |

---

## HU-09 — Cancelar o reprogramar un lote

| Campo | Detalle |
|-------|---------|
| Historia | Como Operador, quiero cancelar o cambiar la fecha de un lote que cargué, para corregir un error antes de que llegue al SUA. |
| Módulo | Estado de cargas |
| Requisitos relacionados | RF-34, RF-35, RF-36, RF-37 |

### Criterios de aceptación

1. Dado que un lote mío está Pendiente y faltan más de 15 minutos para su ejecución, puedo cancelarlo, y el sistema pide confirmación.
2. Dado que un lote mío está Pendiente o Cancelado, puedo elegir una nueva fecha futura; si estaba cancelado, vuelve a Pendiente.
3. Dado que faltan menos de 15 minutos para la ejecución, el sistema ya no ofrece cancelar ni reprogramar.
4. Dado que soy Operador y el lote es de otro usuario, no veo esas acciones, y si llamo a la API directamente recibo "Solo podés modificar los lotes que cargaste vos".
5. Dado que soy Supervisor, puedo gestionar cualquier lote y eliminar los cancelados o los que fallaron por completo.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Parcial | Necesita lotes pendientes de distintos usuarios. |
| Negociable | Sí | El margen de 15 minutos es un valor de negocio ajustable. |
| Valiosa | Sí | Se verifica con el criterio 1: es la única forma de frenar un lote mal cargado. |
| Estimable | Sí | Las reglas de estado y de autoría están cerradas en RF-34 a RF-37. |
| Pequeña | Sí | Tres acciones sobre una fila de la tabla. |
| Verificable | Sí | Se comprueba con el criterio 4: un operador recibe 403 al reprogramar un lote ajeno. |

---

## HU-10 — Ver el resumen de actividad al ingresar

| Campo | Detalle |
|-------|---------|
| Historia | Como usuario con acceso a SUA, quiero ver al ingresar cuántos lotes están pendientes, en proceso o con errores, y cuál es la próxima ejecución, para saber de un vistazo si hay algo que atender. |
| Módulo | Inicio |
| Requisitos relacionados | RF-38, RF-39 |

### Criterios de aceptación

1. Dado que ingreso, el inicio muestra los cuatro indicadores y cada uno lleva a Estado de cargas.
2. Dado que no hay lotes agendados, "Próxima ejecución" dice "Nada agendado".
3. Dado que no tengo acceso a SUA, el inicio muestra solo mis accesos, sin indicadores ni actividad.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Sí | Usa la misma lista de lotes que Estado de cargas. |
| Negociable | Sí | Qué indicadores se muestran puede ajustarse. |
| Valiosa | Sí | Se verifica con el criterio 1: un lote con errores se detecta sin entrar a otra pantalla. |
| Estimable | Sí | Cálculos simples sobre la lista de lotes. |
| Pequeña | Sí | Una pantalla de solo lectura. |
| Verificable | Sí | Se comprueba con el criterio 2 con la base sin lotes pendientes. |

---

## HU-11 — Pedir un vehículo _(Rodados, propuesto)_

| Campo | Detalle |
|-------|---------|
| Historia | Como Solicitante de un área, quiero pedir un vehículo indicando para cuándo y para qué lo necesito, para que los encargados lo asignen o me propongan una alternativa. |
| Módulo | Rodados |
| Requisitos relacionados | RF-40, RF-41, RF-44, RF-45, RF-46 |

### Criterios de aceptación

1. Dado que completo fecha, horario, destino, motivo, cantidad de personas, tipo de vehículo y si necesito chofer, cuando envío, la solicitud queda Pendiente y visible para los encargados.
2. Dado que soy Solicitante, en el listado y el calendario veo solo las solicitudes de mi área, incluidas las de mis compañeros.
3. Dado que un encargado me propone una alternativa, puedo aceptarla o rechazarla desde la solicitud, y la respuesta queda en el hilo de mensajes.
4. Dado que la solicitud todavía no se usó, puedo cancelarla.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Parcial | Depende de que existan usuarios con área y rol Solicitante (HU-03). |
| Negociable | Sí | Los campos del pedido pueden ajustarse con las áreas. |
| Valiosa | Sí | Se verifica con el criterio 1: reemplaza pedidos informales por un registro con estado. |
| Estimable | No del todo | El modelo de solicitud de vehículo y su hilo de mensajes todavía no están implementados (ver `er-modelo.md`, entidades propuestas). |
| Pequeña | No | Junta el alta, la visibilidad por área y la respuesta a propuestas; se parte en `Slicing.md`. |
| Verificable | Sí | Se comprueba con el criterio 2: un solicitante de Arbolado no recibe del backend las solicitudes de Vivero. |

---

## HU-12 — Asignar un vehículo a una solicitud _(Rodados, propuesto)_

| Campo | Detalle |
|-------|---------|
| Historia | Como Encargado de vehículos, quiero ver todas las solicitudes y asignarles un vehículo y un chofer, para organizar la flota sin superposiciones. |
| Módulo | Rodados |
| Requisitos relacionados | RF-42, RF-43, RF-44, RF-45, RF-47, RF-48 |

### Criterios de aceptación

1. Dado que soy Encargado, veo las solicitudes de todas las áreas en un calendario semanal.
2. Dado que asigno un vehículo y un chofer a una solicitud pendiente, la solicitud pasa a Asignada y el área lo ve.
3. Dado que el vehículo elegido ya está asignado en ese horario o está en mantenimiento, el sistema me avisa antes de confirmar.
4. Dado que no hay disponibilidad, puedo proponer otra fecha, horario o tipo de vehículo, o rechazar la solicitud indicando el motivo.

### Validación INVEST

| Criterio | ¿Se cumple? | Observación |
|----------|-------------|-------------|
| Independiente | Parcial | Necesita solicitudes (HU-11) y vehículos cargados. |
| Negociable | Sí | El aviso de superposición puede ser bloqueante o solo informativo. |
| Valiosa | Sí | Se verifica con el criterio 3: evita asignar el mismo vehículo dos veces. |
| Estimable | No del todo | Falta definir con los encargados cómo se mide la disponibilidad de un chofer. |
| Pequeña | No del todo | Asignar, proponer y rechazar podrían separarse si el sprint lo exige. |
| Verificable | Sí | Se comprueba con el criterio 3 con dos solicitudes superpuestas para el mismo vehículo. |
