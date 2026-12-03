# Diseño UI

_Presentar al menos un wireframe por pantalla o módulo relevante._
_Los wireframes van en `diagramas/wireframes/`; acá se documenta la justificación de cada
uno._

> **Nota general:** el sistema se usa principalmente desde una computadora de oficina, por
> eso los wireframes están en formato escritorio (1280 × 800). El diseño es responsive: en
> pantallas angostas el menú superior se pliega en un botón, las tablas se desplazan en
> horizontal dentro de su tarjeta y los formularios pasan a una sola columna.
>
> **Sobre la identidad visual:** los wireframes son esquemas en grises para mostrar
> estructura. La aplicación usa un tema oscuro violeta (`#18172b` en barra y encabezados,
> `#19143a` en el contenido), con violeta como color de acento, **turquesa** como color
> secundario reservado a la carga de archivos, y la tipografía IBM Plex Sans. La única
> superficie clara es el formulario de ingreso. El objetivo fue un estilo sobrio y formal,
> sin estética genérica, que no canse en una jornada de trabajo.
>
> **Estructura común:** todas las pantallas internas comparten una barra superior (logo,
> nombre del sistema, menú según permisos y menú del usuario), un encabezado oscuro con el
> título de la sección y sus controles principales, el contenido y un pie diferenciado con
> los datos de la Dirección y del CIL.

---

## Pantalla / Módulo 1 — Ingreso

**Wireframe:** `diagramas/wireframes/01-login.svg`

**Patrones de diseño utilizados:** Pantalla dividida (Split Screen), Formulario simple en
tarjeta (Card).

**Justificación:** La mitad izquierda, oscura, presenta el sistema (logo de la
Municipalidad, "Parques y Paseos", "SUA Webservices" y una línea que explica para qué
sirve), y la derecha tiene el formulario sobre fondo claro: es la única pantalla con una
superficie blanca, para que el punto de entrada se lea sin esfuerzo. El mensaje de error es
siempre "Usuario o contraseña incorrectos", sin distinguir qué falló (RF-02); un problema de
conexión muestra otro texto, para que nadie piense que escribió mal la contraseña cuando en
realidad el servidor no responde. La opción "Recordar usuario" precarga el email, nunca la
contraseña.

**Formulario (si aplica):**
- Cantidad de campos: 2 (email, contraseña) más la casilla "Recordar usuario".
- Flujo: todo en una pantalla.
- Validaciones relevantes: los dos campos son obligatorios antes de enviar; la política de
  contraseñas **no** se valida acá (RNF-05), para no dar pistas.

---

## Pantalla / Módulo 2 — Inicio

**Wireframe:** `diagramas/wireframes/02-inicio.svg`

**Patrones de diseño utilizados:** Panel de indicadores (KPI Tiles), Tarjetas de acceso
(Card Layout), Lista de actividad con barras de progreso.

**Justificación:** El encabezado saluda con el nombre del usuario y la fecha, y muestra los
cuatro indicadores que responden "¿hay algo que atender?": pendientes, en proceso, con
errores y próxima ejecución (RF-38). Cada indicador es un enlace a Estado de cargas. Debajo,
a la izquierda, los accesos a los módulos habilitados (solo los que permiten los roles,
RF-11) y, a la derecha, los últimos 6 lotes con una barra de avance coloreada por estado
(RF-39). Un usuario sin acceso a SUA ve solo los accesos, sin indicadores.

**Formulario (si aplica):** No aplica.

---

## Pantalla / Módulo 3 — Gestión SUA

**Wireframe:** `diagramas/wireframes/03-gestion-sua.svg` (formulario con el archivo vacío) y
`diagramas/wireframes/03b-vista-previa-csv.svg` (archivo cargado con filas válidas,
duplicadas e inválidas)

**Patrones de diseño utilizados:** Pestañas (Tabs) para el tipo de proceso, Formulario por
secciones numeradas, Zona de arrastre (Drop Zone), Barra de acción fija con estado.

**Justificación:** El tipo de proceso (Resolución / Derivación) se elige con pestañas en el
encabezado porque cambia los campos del formulario: con pestañas, el cambio se ve antes de
empezar a completar. El formulario se ordena en tres secciones que siguen el orden mental
de la tarea: **1. Solicitudes** (el CSV), **2. Solución** (la leyenda) y **3. Área y
fechas**. La zona de carga usa el color turquesa, reservado a archivos, con borde punteado
e ícono; al arrastrar un archivo encima se ilumina y dice "Soltá el archivo para cargarlo".
Ya cargado, se reemplaza por una barra con el nombre y el resumen (válidos, duplicados,
inválidos) y una tabla de vista previa con el estado de cada fila (RF-17); un filtro
permite ver solo las filas con problemas.

La barra inferior muestra qué falta completar ("Falta: área, fecha de ejecución") o "Listo
para agendar", con una barra de progreso, y el botón principal no se habilita hasta que
todo esté completo. Antes de agendar, un diálogo resume cantidad, área y fecha para
confirmar, porque el lote va a modificar cientos de solicitudes reales.

**Formulario (si aplica):**
- Cantidad de campos: Resolución: archivo, leyenda, área (o id de otra área), fecha de
  resolución, fecha de ejecución (5). Derivación: archivo, leyenda, área de destino, fecha
  de ejecución (4).
- Flujo: una sola pantalla en tres secciones, con confirmación final.
- Validaciones relevantes: CSV sin filas inválidas (RF-18), id de área entero positivo,
  fecha de ejecución futura (RF-21). El detalle del CSV está en `formato-csv.md`.

---

## Pantalla / Módulo 4 — Estado de cargas

**Wireframe:** `diagramas/wireframes/04-estado-cargas.svg` (tabla de lotes) y
`diagramas/wireframes/04b-detalle-errores.svg` (detalle de errores de un lote)

**Patrones de diseño utilizados:** Tabla con filtros por pestañas y contadores, Indicador
de estado con texto (Status Badge), Barra de progreso, Acciones en línea, Diálogo de
detalle.

**Justificación:** Es una tabla porque se compara un lote con otro (fecha, tipo, quién lo
cargó, cantidad, estado). Los filtros por estado van como pestañas en el encabezado con la
cantidad de cada uno, para responder "¿cuántos pendientes hay?" sin filtrar. La columna
Tipo incluye debajo la fecha de resolución, para no sumar una columna. Un lote en proceso
muestra "Procesando NN%" con una barra que avanza, y la tabla se actualiza sola mientras
haya lotes pendientes o en proceso (RF-31).

Las acciones aparecen solo cuando aplican y el usuario puede hacerlas: "Resultados" y
"Errores" en lotes completados; "Cambiar fecha" y "Cancelar" en lotes pendientes con más
de 15 minutos de margen, **solo si el lote es propio o el usuario es Supervisor**; y
"Eliminar" solo para Supervisores (RF-34 a RF-37). Las acciones destructivas van en rojo y
piden confirmación (RNF-14). El detalle de errores muestra cada id con su código y mensaje,
y ofrece descargar el CSV que después se puede volver a cargar.

**Formulario (si aplica):** Solo el de reprogramar: un campo de fecha y hora, que debe ser
futura.

---

## Pantalla / Módulo 5 — Usuarios (Administrador)

**Wireframe:** `diagramas/wireframes/05-usuarios.svg` (tabla) y
`diagramas/wireframes/05b-editar-usuario.svg` (formulario de alta y edición)

**Patrones de diseño utilizados:** Tabla con búsqueda, Contadores en el encabezado,
Formulario en diálogo, Selector con descripción contextual.

**Justificación:** La tabla muestra nombre, email, área y un **resumen de accesos** en
texto ("SUA: Operador · Rodados: Solicitante", o "Acceso total" para un Administrador), para
que se lea qué puede hacer cada persona sin abrir su ficha. El encabezado tiene el buscador
y tres contadores: usuarios, administradores y sin acceso (este último sirve para detectar
cuentas creadas a las que falta asignar un rol).

El formulario agrupa los accesos en un bloque: la casilla **Administrador** primero (si se
marca, se ocultan los demás roles porque no hacen falta) y después un selector por sistema
(**Gestión SUA** y **Rodados**). Debajo de cada selector una línea explica qué permite el
rol elegido, para que quien asigna no tenga que saber de memoria la diferencia entre
Operador y Supervisor. El propio usuario aparece marcado "(vos)" y no tiene la acción
"Eliminar" (RF-09).

**Formulario (si aplica):**
- Cantidad de campos: nombre, apellido, email, contraseña inicial (solo en el alta), área,
  Administrador, rol en Gestión SUA y rol en Rodados (8).
- Flujo: un diálogo, todo visible a la vez.
- Validaciones relevantes: nombre, apellido y email obligatorios; contraseña inicial con la
  política (RNF-05) y sus requisitos marcados en vivo; área obligatoria para un Solicitante
  de Rodados (RF-10).

---

## Pantalla / Módulo 6 — Cambiar contraseña y blanquear

**Wireframe:** `diagramas/wireframes/06-cambiar-contrasena.svg`

**Patrones de diseño utilizados:** Diálogo modal, Lista de requisitos con verificación en
vivo (Password Strength Checklist), Mostrar/ocultar contraseña.

**Justificación:** Se usa el mismo diálogo para el cambio propio (con "Contraseña actual")
y para el blanqueo por un Administrador (sin contraseña actual, con el botón "Generar").
La lista de requisitos se marca a medida que se escribe, así el usuario sabe qué falta
antes de enviar, y el botón no se habilita hasta que la contraseña cumple la política y la
confirmación coincide. Al generar una contraseña, se muestra con la opción "Copiar", porque
el Administrador tiene que pasársela a la persona.

**Formulario (si aplica):**
- Cantidad de campos: 3 en el cambio propio (actual, nueva, confirmación); 2 en el blanqueo.
- Flujo: un diálogo.
- Validaciones relevantes: política de contraseñas (RNF-05), coincidencia de la
  confirmación, nueva distinta de la actual (RF-05).

---

## Pantalla / Módulo 7 — Rodados _(en desarrollo)_

**Wireframe:** `diagramas/wireframes/07-rodados.svg`

**Patrones de diseño utilizados:** Calendario semanal en grilla (áreas × días),
Navegación por semanas, Leyenda de estados, Diálogo de detalle.

**Justificación:** La pregunta del día a día es "¿qué vehículos pidió cada área esta
semana?", por eso la vista principal es una grilla con las áreas en filas y los días en
columnas, con navegación por semana y un botón "Hoy". Cada celda muestra los pedidos del
día con un punto de color **y** su texto (confirmado, pendiente, rechazado). Un Solicitante
ve solo la fila de su área; un Encargado ve todas (RF-41, RF-42). Al tocar una celda se abre
el detalle con los pedidos; desde ahí el Solicitante crea uno nuevo y el Encargado asigna o
rechaza.

Hoy la pantalla muestra **datos de ejemplo** con un aviso de "Módulo en desarrollo", y los
menús Planificación, Agentes y Horas figuran como "Próximamente". El formulario de pedido y
el hilo de mensajes están pendientes de diseño (ver `DoR.md`, HU-11).

**Formulario (si aplica):** Pendiente: fecha, horario, destino, motivo, cantidad de
personas, tipo de vehículo y si necesita chofer (RF-40).

---

## Consideraciones de accesibilidad

- **Los estados no dependen solo del color:** cada estado (Pendiente, Procesando,
  Completado con errores, Válido, Duplicado, Id inválido) lleva siempre su texto junto al
  punto o la barra de color (RNF-15).
- **Movimiento reducido:** las animaciones de entrada, los contadores y el brillo de las
  barras de progreso se desactivan si el sistema operativo pide reducir el movimiento.
- **Contraste en el tema oscuro:** el texto principal (`#eceaf8`) y el secundario
  (`#aaa8c7`) sobre el fondo violeta respetan contraste AA; el acento se aclara
  (`#a394ff`) cuando se usa como texto sobre fondo oscuro.
- **Teclado y foco:** todos los controles son botones o enlaces reales, los diálogos se
  cierran con Escape (salvo mientras guardan) y el campo con foco se resalta.
- **Confirmación de acciones con efecto real:** agendar, cancelar y eliminar piden
  confirmación con un resumen de lo que va a pasar; el botón de las acciones destructivas
  va en rojo y el foco inicial queda en "Cancelar" (RNF-14).
