# Definition of Ready (DoR)

_Antes de que una historia entre a desarrollo, tiene que pasar un filtro: el Definition of
Ready. Es un acuerdo del equipo sobre qué condiciones mínimas debe cumplir una historia para
considerarse "lista para trabajar". Si no las cumple, vuelve a refinamiento._

---

## Checklist del equipo

_Entre 6 y 10 ítems. Cada uno redactado como una condición verificable ("la historia tiene
criterios de aceptación escritos"), no como un deseo ("la historia está bien definida")._

| # | Ítem | Justificación (qué problema evita, máx. 3 renglones) |
|---|------|--------------------------------------------------------|
| 1 | La historia está redactada en formato clásico completo (rol, acción, beneficio), y el rol es uno de los roles del sistema (Consulta, Operador, Supervisor, Administrador, Solicitante, Encargado). | Evita historias para "el usuario" en general, que dejan sin definir qué permiso hace falta y terminan con rutas abiertas a todos. |
| 2 | La historia tiene al menos un criterio de aceptación en formato Dado/Cuando/Entonces (o equivalente verificable). | Sin criterios concretos, "terminado" queda a criterio de quien programa y no hay contra qué probar. |
| 3 | Los RF/RNF de los que depende la historia están escritos en `requisitos.md`, con sus valores concretos (límites, plazos, códigos). | Si un valor queda abierto (por ejemplo, cuántos minutos antes se bloquea un lote), cada parte del sistema lo resuelve distinto. |
| 4 | Está identificado el permiso que exige la historia y, si es uno nuevo, a qué roles se agrega en `src/utils/roles.js`. | Evita funciones visibles para roles que no deberían tenerlas, o protegidas en la pantalla pero no en la API. |
| 5 | Si la historia llama a la API SUA, están definidos el endpoint, el cuerpo y el código de respuesta que se considera éxito, confirmados con el equipo de APIs. | La API es externa y cambia: suponer un formato o un código de éxito lleva a lotes enteros marcados mal. |
| 6 | Las dependencias con otras historias están identificadas y resueltas o priorizadas antes en el mismo sprint. | Evita bloqueos a mitad de sprint por depender de una pantalla o un endpoint que todavía no existe. |
| 7 | La historia cumple el criterio "Pequeña" de INVEST: se puede completar dentro de un sprint sin dividirla. | Una historia grande no se puede estimar con confianza y arriesga quedar a medio terminar. |
| 8 | Existe al menos un wireframe o una pantalla de referencia para la interfaz involucrada. | Sin referencia visual, la pantalla se rehace cuando se define el diseño. |
| 9 | Está acordado cómo se prueba, incluido el dato de prueba (usuario QA con el rol correcto, CSV de ejemplo, API simulada). | Si nadie sabe cómo probarlo, el criterio de aceptación no se ejecuta en la práctica. Probar contra la API real del SUA modifica solicitudes reales. |

---

## Aplicación a tres historias propias

_Elegimos tres historias de `historias-de-usuario.md` con resultados distintos a
propósito: una que pasa el filtro completo (HU-09), una que pasa con una observación
(HU-07) y una que no pasa (HU-11)._

### Historia 1 — HU-09 — Cancelar o reprogramar un lote

| Ítem (según checklist) | ¿Pasa? | Qué le falta (si no pasa) |
|-------------------------|--------|-----------------------------|
| 1 | Sí | — |
| 2 | Sí | — |
| 3 | Sí | — |
| 4 | Sí | — (usa `lotes.gestionar_propios` y `lotes.gestionar_todos`, ya definidos) |
| 5 | Sí | — (no llama a la API SUA) |
| 6 | Sí | — |
| 7 | Sí | — |
| 8 | Sí | — |
| 9 | Sí | — |

**Resultado: pasa el filtro completo.** Las reglas de estado (15 minutos de margen,
reactivación de cancelados) y de autoría están cerradas en RF-34 a RF-37, tiene wireframe
(`04-estado-cargas.svg`) y una prueba concreta: un usuario QA con rol Operador recibe 403
al reprogramar un lote ajeno y 200 con uno propio.

---

### Historia 2 — HU-07 — Ejecutar automáticamente los lotes programados

| Ítem (según checklist) | ¿Pasa? | Qué le falta (si no pasa) |
|-------------------------|--------|-----------------------------|
| 1 | Parcial | El que ejecuta es el Planificador, no un rol; se aceptó porque el beneficiario sí es el Operador. |
| 2 | Sí | — |
| 3 | Sí | — |
| 4 | Sí | — (no exige permiso: no la inicia un usuario) |
| 5 | Parcial | Endpoints, cuerpos y criterio de éxito (200 OK) definidos; falta que el equipo de APIs confirme la dirección publicada en testing (el primer intento devolvió 404 "No context-path matches"). |
| 6 | Sí | — |
| 7 | Sí | — |
| 8 | Sí | — (no tiene pantalla propia; el resultado se ve en Estado de cargas) |
| 9 | Sí | — (API simulada local que responde 200, 201, 204, 302, 400 y 500) |

**Resultado: pasa con una observación.** Puede desarrollarse y probarse por completo
contra la API simulada; la prueba contra el gateway de testing queda pendiente de que el
equipo de APIs confirme la dirección base.

---

### Historia 3 — HU-11 — Pedir un vehículo

| Ítem (según checklist) | ¿Pasa? | Qué le falta (si no pasa) |
|-------------------------|--------|-----------------------------|
| 1 | Sí | — |
| 2 | Sí | — |
| 3 | Sí | — |
| 4 | Sí | — (`rodados.solicitar` y `rodados.ver_area` ya existen) |
| 5 | Sí | — (no llama a la API SUA) |
| 6 | No | Depende del modelo `SolicitudVehiculo` y su hilo de mensajes, que todavía no existen en el backend. |
| 7 | No | Junta alta, visibilidad por área y respuesta a propuestas: hay que partirla (ver `Slicing.md`). |
| 8 | Parcial | Hay wireframe del calendario (`07-rodados.svg`), pero no del formulario de pedido. |
| 9 | Sí | — |

**Resultado: no pasa.** Vuelve a refinamiento: primero se parte en historias verticales
(`Slicing.md`) y se crea el modelo de solicitud de vehículo como parte de la primera de
ellas.
