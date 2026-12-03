# Requisitos del sistema

## Descripción del sistema

SUA Webservices permite resolver y derivar de forma masiva y programada solicitudes del SUA
(Sistema Único de Atención de la Municipalidad de Rosario). Un operador sube un CSV con los
ids de las solicitudes, completa una sola vez los datos de la operación y elige cuándo se
ejecuta; un proceso programado del backend llama a la API SUA v2 por cada solicitud y
registra el resultado de cada una. El sistema incluye gestión de usuarios con un rol por
sistema (SUA y Rodados) y un módulo Rodados, en desarrollo, para pedir y asignar vehículos
de la flota.

> **Estado de implementación:** los Módulos 1 a 5 están implementados. El Módulo 6
> (Rodados) está **propuesto**: hoy la pantalla muestra un calendario con datos de ejemplo
> y el backend solo tiene los modelos y el alta de vehículos, choferes y propietarios.

## Requisitos funcionales

### Módulo 1 — Autenticación y gestión de usuarios

| ID | Requisito |
|----|-----------|
| RF-01 | El sistema debe permitir el inicio de sesión con email y contraseña, validados contra la base de datos propia del sistema (el email se compara sin distinguir mayúsculas). |
| RF-02 | Ante cualquier fallo de credenciales (usuario inexistente o contraseña incorrecta), el sistema debe mostrar un único mensaje genérico ("Usuario o contraseña incorrectos"), sin indicar cuál de los dos datos falló. Si el servidor no responde o responde con un error que no es de credenciales, debe mostrar un mensaje distinto de problema de conexión. |
| RF-03 | El sistema debe bloquear temporalmente el inicio de sesión tras 5 intentos fallidos para una misma combinación de IP y usuario, o 30 intentos fallidos desde una misma IP, dentro de una ventana de 15 minutos, informando que se espere unos minutos. |
| RF-04 | El sistema debe mantener la sesión mediante un token JWT con una vigencia configurable (12 horas por defecto) y debe invalidar todos los tokens emitidos antes de un cambio o blanqueo de la contraseña del usuario. |
| RF-05 | El sistema debe permitir a cualquier usuario cambiar su propia contraseña, indicando la contraseña actual; la nueva debe cumplir la política (RNF-05) y ser distinta de la actual. La sesión en uso sigue activa y las demás se cierran. |
| RF-06 | El sistema debe permitir a un Administrador dar de alta, modificar y eliminar usuarios (nombre, apellido, email, área y accesos). La eliminación es lógica: el usuario no puede volver a ingresar, pero sus lotes siguen visibles. |
| RF-07 | El sistema debe permitir a un Administrador blanquear la contraseña de un usuario, escribiéndola o generando una aleatoria que cumpla la política; al blanquearla se cierran las sesiones abiertas de ese usuario. |
| RF-08 | El sistema debe asignar a cada usuario, de forma independiente, un rol en Gestión SUA (Sin acceso, Consulta, Operador o Supervisor), un rol en Rodados (Sin acceso, Solicitante o Encargado de vehículos) y la marca de Administrador, que da acceso total. |
| RF-09 | El sistema debe impedir que un Administrador se quite a sí mismo la marca de Administrador o elimine su propio usuario. |
| RF-10 | El sistema debe exigir un área asignada para que un usuario pueda tener el rol Solicitante de Rodados. |
| RF-11 | El sistema debe mostrar en el menú, en el inicio y en las rutas de la aplicación solo los módulos y acciones que el rol del usuario permite, y el backend debe rechazar con "sin permisos" cualquier operación no permitida aunque se llame directamente a la API. |
| RF-12 | El sistema debe ofrecer una herramienta de consola para administrar usuarios desde el servidor (listar, crear, blanquear contraseña, asignar roles y área, dar o quitar Administrador, eliminar y recuperar), pensada para crear el primer administrador y destrabar situaciones sin acceso a la web. |
| RF-13 | Al iniciar, el backend debe convertir automáticamente a los usuarios guardados con el esquema de roles anterior (rol global + permisos por módulo) al esquema actual (RF-08), sin intervención manual y sin quitarles acceso. |

### Módulo 2 — Carga de lotes (Gestión SUA)

| ID | Requisito |
|----|-----------|
| RF-14 | El sistema debe permitir a un usuario con rol Operador o Supervisor agendar un lote de tipo Resolución o Derivación sobre un conjunto de solicitudes del SUA. |
| RF-15 | El sistema debe leer un archivo CSV con una columna de id de solicitud (`id` o sus alias `id_solicitud`, `idsolicitud`, `solicitud`, `nro_solicitud`), o un CSV de una sola columna de números sin encabezado. Debe aceptarse también arrastrando el archivo a la pantalla. El detalle del formato está en `formato-csv.md`. |
| RF-16 | El sistema debe rechazar un CSV con el formato anterior (columnas `sua` y `anio`) con un mensaje que explique que ahora se necesita el id de la solicitud. |
| RF-17 | Al cargar el CSV, el sistema debe mostrar una vista previa que marque cada fila como Válida, Duplicada (se omite) o Id inválido, con el total de cada tipo, la opción de mostrar solo las filas con problemas y un máximo de 200 filas visibles. |
| RF-18 | El sistema debe impedir agendar un lote mientras el CSV tenga filas con id inválido; las filas duplicadas se procesan una sola vez. |
| RF-19 | Para una Resolución, el sistema debe pedir el área que resuelve (Parques y Paseos 2098, Parques y Paseos futuras planificaciones 2115, u otra área ingresando su id), la fecha de resolución que se informa al SUA y la leyenda de solución. |
| RF-20 | Para una Derivación, el sistema debe pedir el área de destino (con las mismas opciones que RF-19) y la leyenda que acompaña la derivación. |
| RF-21 | El sistema debe permitir elegir la fecha y hora de ejecución del lote, que debe ser futura, y debe pedir confirmación antes de agendarlo. |
| RF-22 | El backend debe aceptar como máximo 5000 registros por lote, rechazar el lote completo si algún registro no tiene un id entero positivo (indicando las filas) y registrar qué usuario cargó el lote. |

### Módulo 3 — Procesamiento programado contra la API SUA v2

| ID | Requisito |
|----|-----------|
| RF-23 | El backend debe revisar cada 5 minutos si hay lotes pendientes con la hora de ejecución cumplida, y tomarlos de a uno, de forma atómica (Pendiente → Procesando), para que ningún lote se procese dos veces ni se ejecute uno cancelado a último momento. |
| RF-24 | Para cada registro de un lote de Resolución, el sistema debe llamar a `PUT {ROSARIO_API_URL}/v2/solicitudes/{id}/resolver` con `{ idArea, fecha ("yyyy-MM-dd HH:mm:ss"), solucion }`. |
| RF-25 | Para cada registro de un lote de Derivación, el sistema debe llamar a `PUT {ROSARIO_API_URL}/v2/solicitudes/{id}/derivar` con `{ idAreaDerivada, solucion }`. |
| RF-26 | El sistema debe considerar exitoso un registro **solo si la API responde HTTP 200 OK**. Cualquier otro código, incluidos otros 2xx y las redirecciones (que no se siguen), debe registrarse como error. |
| RF-27 | Por cada registro con error, el sistema debe guardar un detalle legible con el código HTTP y el mensaje que devuelva la API (por ejemplo, "[400] Solicitud ya resuelta"), o el motivo de la falla de red. |
| RF-28 | El sistema debe actualizar el avance del lote (procesados y errores) a medida que procesa cada registro, y marcar el lote como Completado al terminar, aunque algún registro haya fallado. |
| RF-29 | El sistema debe reemplazar en la leyenda las comillas dobles por la comilla tipográfica de cierre y los saltos de línea por espacios antes de enviarla, para no romper el JSON del lado de la API. |

### Módulo 4 — Estado de cargas

| ID | Requisito |
|----|-----------|
| RF-30 | El sistema debe listar todos los lotes con tipo, fecha de ejecución, usuario que lo cargó, cantidad de solicitudes, avance y estado, con filtros por estado (Todos, Pendientes, Procesando, Completados, Cancelados) y la cantidad de cada uno. Lo pueden ver todos los roles de SUA. |
| RF-31 | El sistema debe mostrar el avance de los lotes en proceso y refrescar la lista automáticamente mientras haya lotes pendientes o en proceso. |
| RF-32 | El sistema debe distinguir un lote Completado de uno Completado con errores o Con errores (todos los registros fallaron). |
| RF-33 | El sistema debe permitir ver el detalle de un lote completado, con los registros exitosos y los fallidos, y descargar cada lista en CSV. El CSV de errores debe tener la columna `id` para poder volver a cargarse directamente en Gestión SUA. |
| RF-34 | El sistema debe permitir cancelar un lote Pendiente hasta 15 minutos antes de su ejecución. |
| RF-35 | El sistema debe permitir reprogramar un lote Pendiente (hasta 15 minutos antes de su ejecución) o Cancelado, a una fecha al menos un minuto en el futuro; un lote cancelado y reprogramado vuelve a Pendiente. |
| RF-36 | El sistema debe permitir eliminar (lógicamente) un lote Cancelado, o uno Completado en el que fallaron todos los registros. Solo pueden hacerlo los roles Supervisor y Administrador. |
| RF-37 | Un Operador solo puede cancelar o reprogramar los lotes que cargó él; Supervisor y Administrador pueden hacerlo con cualquier lote. |

### Módulo 5 — Inicio

| ID | Requisito |
|----|-----------|
| RF-38 | El sistema debe mostrar en el inicio, a los roles con acceso a SUA, la cantidad de lotes pendientes, en proceso y con errores, y la fecha de la próxima ejecución, cada uno con acceso a Estado de cargas. |
| RF-39 | El sistema debe mostrar en el inicio los accesos a los módulos habilitados para el usuario y los últimos 6 lotes con su avance, refrescándose cada 30 segundos. |

### Módulo 6 — Rodados (propuesto)

| ID | Requisito |
|----|-----------|
| RF-40 | El sistema debe permitir a un Solicitante crear una solicitud de vehículo indicando fecha, horario, destino, motivo, cantidad de personas, tipo de vehículo y si necesita chofer. |
| RF-41 | Un Solicitante debe ver solo las solicitudes de su área (las propias y las de sus compañeros); el filtro debe aplicarse en el backend. |
| RF-42 | Un Encargado de vehículos debe ver todas las solicitudes, la flota y un calendario semanal por área. |
| RF-43 | El sistema debe permitir a un Encargado asignar a una solicitud un vehículo y, si corresponde, un chofer. |
| RF-44 | El sistema debe permitir a un Encargado proponer una alternativa (otra fecha, horario o tipo de vehículo), y al área aceptarla o rechazarla. |
| RF-45 | El sistema debe permitir a un Encargado rechazar una solicitud indicando el motivo, y al área cancelar una solicitud propia que todavía no se usó. |
| RF-46 | Cada solicitud de vehículo debe tener un hilo de mensajes entre el área y los encargados, que deje registrada la negociación. |
| RF-47 | Al asignar, el sistema debe avisar si el vehículo ya está asignado en ese horario o si está en mantenimiento o fuera de servicio. |
| RF-48 | El sistema debe permitir marcar una solicitud asignada como Finalizada cuando termina el uso del vehículo. |
| RF-49 | El sistema debe permitir a un Encargado administrar la flota: vehículos (patente, marca, modelo, tipo, año, documentación, propietario, chofer actual, estado), choferes, propietarios y tarifas por hora según tipo de vehículo. |

## Requisitos no funcionales

### Rendimiento y disponibilidad

| ID | Requisito |
|----|-----------|
| RNF-01 | El sistema debe procesar lotes de hasta 5000 registros, con una pausa de 200 ms entre llamadas a la API SUA para no saturar el gateway. |
| RNF-02 | Cada llamada a la API SUA debe tener un tiempo máximo de espera de 30 segundos; si se cumple sin respuesta, el registro se marca con error y el lote continúa. |
| RNF-03 | Un registro con error no debe detener el procesamiento del resto del lote, y una falla inesperada al procesar un lote no debe detener el procesamiento de los siguientes. |
| RNF-04 | El backend debe correr en una sola instancia: el proceso programado y el límite de intentos de login guardan su estado en memoria. Escalar a varias instancias requiere moverlos a un almacenamiento compartido (ver `arquitectura-tecnica.md`). |

### Seguridad

| ID | Requisito |
|----|-----------|
| RNF-05 | Las contraseñas deben tener entre 8 y 64 caracteres, al menos una mayúscula, una minúscula, un número y un carácter especial, y no pueden tener espacios. La política se valida al crear, blanquear o cambiar una contraseña, nunca en el login. Se almacenan con bcrypt, nunca en texto plano. |
| RNF-06 | Los tokens JWT deben firmarse con HS256 y una clave (`SECRET_KEY`) de al menos 16 caracteres; el backend no debe arrancar si falta o es más corta. |
| RNF-07 | El alta de usuarios debe estar restringida a Administradores; no debe existir registro público. |
| RNF-08 | La API solo debe aceptar desde la web los campos editables de cada recurso (por ejemplo, un usuario no puede escribir su fecha de cambio de contraseña ni su marca de eliminado), y las respuestas nunca deben incluir el hash de la contraseña. |
| RNF-09 | El backend debe enviar cabeceras de seguridad (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Cache-Control: no-store`), ocultar `X-Powered-By`, limitar el cuerpo de las peticiones a 2 MB y no devolver nunca trazas de error al cliente. |
| RNF-10 | El backend debe aceptar peticiones solo desde los orígenes configurados en `CORS_ORIGIN`; si no está definido, debe advertirlo en el log al arrancar. |
| RNF-11 | La API key del gateway (`ROSARIO_API_KEY`) y el resto de las credenciales deben vivir solo en el `.env` del servidor, nunca en el repositorio ni en el frontend. |
| RNF-12 | La verificación del certificado TLS del gateway debe habilitarse en producción (en testing está deshabilitada porque el gateway usa un certificado no confiable). |

### Usabilidad

| ID | Requisito |
|----|-----------|
| RNF-13 | La interfaz debe estar en español rioplatense, con mensajes de error que indiquen qué hacer (por ejemplo, cómo corregir el CSV) en lugar de códigos técnicos. |
| RNF-14 | Las acciones destructivas (cancelar o eliminar un lote, eliminar un usuario) deben pedir confirmación y mostrar el botón de confirmar en rojo. |
| RNF-15 | La interfaz debe respetar la preferencia del sistema operativo de reducir el movimiento, y los estados no deben distinguirse solo por color (siempre llevan texto). |
| RNF-16 | La interfaz debe ser usable en pantallas de escritorio y de celular (diseño responsive), aunque el uso principal es desde una computadora de oficina. |

### Almacenamiento y continuidad

| ID | Requisito |
|----|-----------|
| RNF-17 | Los lotes, sus registros y los usuarios deben eliminarse de forma lógica (marca de eliminado y fecha), nunca físicamente desde la aplicación, para conservar la trazabilidad de qué se envió al SUA y quién lo cargó. |
| RNF-18 | Por cada registro procesado con éxito debe guardarse la respuesta de la API, y por cada registro con error, el detalle del error y la fecha de procesamiento. |
| RNF-19 | El sistema debe contar con copias de seguridad periódicas de la base de datos; la frecuencia y el destino los define el CIL. |

### Plataforma

| ID | Requisito |
|----|-----------|
| RNF-20 | El frontend debe funcionar en las versiones actuales de Chrome, Edge y Firefox. |
| RNF-21 | El backend debe correr sobre Node.js (versión LTS vigente) con MongoDB como base de datos. |
| RNF-22 | La dirección del backend en el frontend (`VITE_ENDPOINT`) y la dirección base de la API SUA en el backend (`ROSARIO_API_URL`, sin versión) deben ser configurables por entorno, sin cambiar código. |
