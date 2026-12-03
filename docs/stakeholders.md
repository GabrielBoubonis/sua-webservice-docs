# Stakeholders
_Identificar y justificar las partes interesadas relevantes para el sistema._
_Para cada una: describir su rol y por qué es clave para el proyecto._

> **Nota de alcance:** el sistema actúa únicamente sobre solicitudes que ya existen en el
> SUA y ya están en manos de la Dirección General de Parques y Paseos: las cierra
> (resolución) o las pasa a otra área (derivación) en forma masiva. Por eso no aparecen
> como stakeholders directos los canales de ingreso de reclamos (Munibot, atención
> presencial o telefónica). Sí se incluye al vecino como usuario indirecto, porque la
> resolución que el sistema registra en el SUA es la respuesta que finalmente le llega.
> Los stakeholders del módulo Rodados se marcan aparte, porque ese módulo todavía está en
> desarrollo.

---

## Vecino solicitante
**Tipo:** Externo
**Subtipo:** Usuario indirecto
**Descripción:** Persona que inició el reclamo en el SUA. Nunca usa este sistema, pero la
resolución o derivación que el sistema registra es lo que ve cuando consulta el estado de
su reclamo.
**Por qué es clave:** Es el destinatario final del trabajo: una leyenda de solución mal
cargada o una solicitud que queda sin cerrar impactan directamente en la respuesta que
recibe.

---

## Dirección General de Parques y Paseos
**Tipo:** Interno
**Subtipo:** Propietario del producto
**Descripción:** Repartición municipal responsable del arbolado y los espacios verdes.
Recibe a diario solicitudes del SUA que deben cerrarse o derivarse una vez atendidas.
**Por qué es clave:** Es quien define qué operaciones se automatizan, con qué áreas y
leyendas, y quién puede ejecutarlas; sus decisiones se traducen directamente en las reglas
del sistema (roles, áreas disponibles, criterio de éxito).

---

## Áreas operativas que cierran solicitudes
**Tipo:** Interno
**Subtipo:** Usuario primario
**Descripción:** Personal administrativo de las áreas de la Dirección (por ejemplo,
Centralización o Procesamiento de Datos) que, una vez atendidos los trabajos en el
terreno, resuelve o deriva las solicitudes en el SUA. Usa el sistema para cargar los CSV,
programar los lotes y revisar los resultados.
**Por qué es clave:** Es la tarea que el sistema automatiza: pasar de resolver una por una
a cargar cientos de solicitudes en un solo lote es el principal beneficio del proyecto.

---

## Supervisores de área
**Tipo:** Interno
**Subtipo:** Usuario primario
**Descripción:** Responsables que controlan lo que carga su equipo: revisan el estado de
todos los lotes, reprograman o cancelan los de cualquier operador y eliminan los que
quedaron sin efecto.
**Por qué es clave:** Son el control sobre una herramienta que modifica el SUA en volumen:
un lote mal cargado afecta cientos de solicitudes a la vez, y necesitan poder frenarlo o
corregirlo aunque no lo hayan cargado ellos.

---

## Centro de Informática Local (CIL)
**Tipo:** Interno
**Subtipo:** Administrador técnico / Desarrollo y soporte
**Descripción:** Área técnica de la Dirección. Desarrolla y mantiene el sistema, lo
despliega, configura la conexión con el gateway (dirección de la API y API key) y
administra los usuarios y sus roles, desde la web o desde la consola del servidor.
**Por qué es clave:** Sin su intervención el sistema no se despliega ni se conecta con el
SUA, y nadie puede ingresar, porque es quien da de alta los usuarios.

---

## Equipo de APIs municipales (gateway)
**Tipo:** Externo a la Dirección (interno a la Municipalidad)
**Subtipo:** Proveedor técnico
**Descripción:** Equipo que publica y administra la API SUA v2 en el gateway de APIs de la
Municipalidad (Gravitee), en sus entornos de testing y producción, y emite la API key del
sistema.
**Por qué es clave:** Define las rutas, los formatos y los códigos de respuesta de la API.
Un cambio de su lado (por ejemplo, el nombre con el que publica la API) hace fallar todos
los registros con "No context-path matches the request URI", como ya ocurrió en testing.

---

## SUA (Sistema Único de Atención)
**Tipo:** Sistema externo
**Subtipo:** — (no aplica; es un sistema, no una persona o rol)
**Descripción:** Sistema municipal donde se cargan, derivan y resuelven los reclamos
vecinales. Expone la API v2 con las operaciones `resolver` y `derivar` sobre cada
solicitud, identificada por su id numérico.
**Por qué es clave:** Es el destino de todo lo que hace el módulo de Gestión SUA. El
sistema no lee ni escribe su base: depende por completo de su API.

---

## Gateway de APIs (Gravitee)
**Tipo:** Sistema externo
**Subtipo:** — (no aplica; es un sistema, no una persona o rol)
**Descripción:** Puerta de entrada a las APIs municipales. Valida la API key del sistema
(cabecera `X-Gravitee-Api-Key`) y enruta cada llamada a la API correspondiente según su
dirección.
**Por qué es clave:** Todas las llamadas pasan por él; sus respuestas propias (por
ejemplo, 401 por API key inválida o 404 por dirección inexistente) se registran como error
del registro y hay que saber distinguirlas de los errores de la API SUA.

---

## Áreas que piden vehículos _(módulo Rodados, en desarrollo)_
**Tipo:** Interno
**Subtipo:** Usuario primario
**Descripción:** Áreas de la Dirección (Arbolado, Espacios Verdes, Vivero, Taller, entre
otras) que necesitan un vehículo para una tarea y lo piden indicando fecha, horario,
destino y motivo.
**Por qué es clave:** Son el origen de la demanda que el módulo ordena; solo deben ver lo
de su propia área, por eso cada usuario solicitante tiene un área asignada.

---

## Encargados de vehículos _(módulo Rodados, en desarrollo)_
**Tipo:** Interno
**Subtipo:** Usuario primario
**Descripción:** Personal que administra la flota y decide qué vehículo y chofer se asigna
a cada pedido, negociando con el área cuando no hay disponibilidad.
**Por qué es clave:** Concentran la decisión de asignación; necesitan ver todas las
solicitudes y el estado de la flota para evitar superposiciones.

---

## Propietarios y choferes contratados _(módulo Rodados, en desarrollo)_
**Tipo:** Externo
**Subtipo:** Usuario indirecto
**Descripción:** Personas o empresas dueñas de los vehículos contratados y los choferes
que los manejan. Sus datos (documento, CUIT, domicilio, contrato, horas máximas) se
registran en el sistema, pero no ingresan a él.
**Por qué es clave:** Las tarifas por hora y los topes de horas de los contratos
condicionan qué vehículo conviene asignar.

---

## Equipo de desarrollo
**Tipo:** Interno
**Subtipo:** Desarrolladores y mantenedores
**Descripción:** Integrantes del CIL que diseñan, desarrollan y mantienen el frontend y el
backend (ver `equipo.md`).
**Por qué es clave:** Define las decisiones técnicas que hacen posible operar contra el SUA
de forma segura y trazable, y adapta el sistema a los cambios de la API.

---

## Tabla resumen

| Stakeholder | Tipo | Subtipo | Nivel de impacto |
|-------------|------|---------|-------------------|
| Vecino solicitante | Externo | Usuario indirecto | Medio |
| Dirección General de Parques y Paseos | Interno | Propietario del producto | Alto |
| Áreas operativas que cierran solicitudes | Interno | Usuario primario | Alto |
| Supervisores de área | Interno | Usuario primario | Alto |
| Centro de Informática Local (CIL) | Interno | Administrador técnico / Desarrollo y soporte | Alto |
| Equipo de APIs municipales (gateway) | Externo a la Dirección | Proveedor técnico | Alto |
| SUA (Sistema Único de Atención) | Sistema externo | — | Alto |
| Gateway de APIs (Gravitee) | Sistema externo | — | Alto |
| Áreas que piden vehículos | Interno | Usuario primario | Medio (módulo en desarrollo) |
| Encargados de vehículos | Interno | Usuario primario | Medio (módulo en desarrollo) |
| Propietarios y choferes contratados | Externo | Usuario indirecto | Bajo |
| Equipo de desarrollo | Interno | Desarrolladores y mantenedores | Alto |

**Criterio usado para Nivel de impacto:** Alto = usa el sistema a diario, decide sobre él,
o es una dependencia técnica sin la cual el sistema no funciona. Medio = interviene de
forma indirecta o puntual, o pertenece a un módulo que todavía no está en uso. Bajo = sus
datos se registran en el sistema, pero no lo usa ni lo condiciona directamente.

---

## Modelo de roles y permisos

_No confundir con los stakeholders: estos son los roles **dentro del sistema**, propios
del software y asignados por un Administrador (ver stakeholder "Centro de Informática
Local")._

Cada usuario tiene un rol por sistema y, aparte, puede ser Administrador. Los roles no se
consultan por nombre en el código: cada uno es un conjunto de permisos concretos, definido
en un único archivo del backend (`src/utils/roles.js`), y las rutas piden permisos.

| Sistema | Rol | Permisos | Acceso |
|---|---|---|---|
| Gestión SUA | **Consulta** | `lotes.ver` | Estado de cargas: ver lotes, resultados y errores, y descargarlos (RF-30 a RF-33); Inicio (RF-38, RF-39) |
| Gestión SUA | **Operador** | `lotes.ver`, `lotes.crear`, `lotes.gestionar_propios` | Lo anterior, más agendar lotes (RF-14 a RF-22) y cancelar o reprogramar **los propios** (RF-34, RF-35, RF-37) |
| Gestión SUA | **Supervisor** | Lo anterior + `lotes.gestionar_todos` | Lo anterior, sobre los lotes **de cualquiera**, más eliminar lotes (RF-36) |
| Rodados | **Solicitante** | `rodados.solicitar`, `rodados.ver_area` | Pedir vehículos y ver las solicitudes de su área (RF-40, RF-41, RF-44 a RF-46) |
| Rodados | **Encargado de vehículos** | Lo anterior + `rodados.ver_todo`, `rodados.asignar`, `rodados.flota` | Ver todo, asignar, proponer alternativas, rechazar y administrar la flota (RF-42 a RF-49) |
| — | **Administrador** | Todos, más `usuarios.administrar` | Todo lo anterior, más la gestión de usuarios (RF-06 a RF-10) |

Un usuario sin rol en un sistema no ve ese sistema en el menú, y el backend le responde
"sin permisos" si intenta usarlo (RF-11).
