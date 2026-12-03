# Ejercicio: partir una épica en slices verticales

## La épica

> Como Solicitante de un área, quiero pedir un vehículo indicando para cuándo y para qué
> lo necesito, para que los encargados lo asignen o me propongan una alternativa.
> _(HU-11 — `historias-de-usuario.md`)_

_Así como está escrita, es una épica: junta el alta de la solicitud, la visibilidad por
área, la negociación con el encargado (propuesta, aceptación, rechazo), el hilo de
mensajes y la cancelación. La validación INVEST de HU-11 lo señala ("Pequeña: No") y el
`DoR.md` la usa como ejemplo de historia que **no pasa** el filtro. Este ejercicio es la
resolución: la misma épica, partida en historias que se pueden estimar y entregar de punta
a punta._

---

## Parte A — Historias verticales

_Entre 5 y 8 historias VERTICALES. Vertical significa que cada historia, sola, entrega algo
usable de punta a punta ("diseñar la pantalla de solicitud" no es vertical; "pedir un
vehículo y verlo en el calendario" sí lo es)._

### Historia 1 — Pedir un vehículo y verlo en el calendario

| Campo | Detalle |
|-------|---------|
| Historia | Como Solicitante, quiero cargar un pedido de vehículo con fecha, horario, destino y motivo, para que quede registrado y visible en el calendario de mi área. |

**Criterios de aceptación**

1. Dado que completo fecha, horario, destino y motivo, cuando envío, la solicitud queda Pendiente y aparece en la celda de mi área y ese día del calendario.
2. Dado que el horario de fin es anterior al de inicio, el sistema no permite enviar.

---

### Historia 2 — Ver solo las solicitudes de mi área

| Campo | Detalle |
|-------|---------|
| Historia | Como Solicitante, quiero ver las solicitudes de mi área, incluidas las de mis compañeros, para seguir los pedidos aunque no los haya cargado yo. |

**Criterios de aceptación**

1. Dado que soy Solicitante de Arbolado, el backend me devuelve solo solicitudes de Arbolado, aunque llame a la API sin filtros.
2. Dado que soy Encargado, veo las solicitudes de todas las áreas.

---

### Historia 3 — Asignar vehículo y chofer

| Campo | Detalle |
|-------|---------|
| Historia | Como Encargado, quiero asignar un vehículo y un chofer a una solicitud pendiente, para confirmarle al área que tiene el vehículo. |

**Criterios de aceptación**

1. Dado que elijo vehículo y chofer y confirmo, la solicitud pasa a Asignada y el área lo ve en el calendario.
2. Dado que el vehículo ya está asignado en ese horario, el sistema me avisa antes de confirmar.

---

### Historia 4 — Proponer una alternativa y que el área responda

| Campo | Detalle |
|-------|---------|
| Historia | Como Encargado, quiero proponer otra fecha, horario o tipo de vehículo cuando no hay disponibilidad, para que el área decida si le sirve en lugar de recibir un rechazo. |

**Criterios de aceptación**

1. Dado que propongo una alternativa, la solicitud pasa a En negociación y el área ve la propuesta.
2. Dado que el área acepta, la solicitud vuelve a mí para asignar con los datos nuevos; si rechaza, queda Cancelada.

---

### Historia 5 — Conversar sobre una solicitud

| Campo | Detalle |
|-------|---------|
| Historia | Como Solicitante o Encargado, quiero dejar mensajes en una solicitud, para que la negociación quede registrada en un solo lugar. |

**Criterios de aceptación**

1. Dado que escribo un mensaje en una solicitud, queda en el hilo con mi nombre, la fecha y la hora.
2. Dado que se propuso, aceptó, rechazó o asignó algo, el sistema lo agrega solo al hilo.

---

### Historia 6 — Rechazar o cancelar una solicitud

| Campo | Detalle |
|-------|---------|
| Historia | Como Encargado, quiero rechazar una solicitud indicando el motivo, y como Solicitante, quiero cancelar una que ya no necesito, para que el calendario refleje solo los pedidos vigentes. |

**Criterios de aceptación**

1. Dado que rechazo una solicitud, el sistema exige el motivo y lo muestra al área.
2. Dado que cancelo una solicitud de mi área que todavía no se usó, deja de ocupar el vehículo asignado.

---

## Parte B — Los caminos que no salen bien

_Elegimos UNA de las historias de la Parte A. Para cada pregunta, indicamos qué debería
hacer el sistema y quién tendría que decidirlo._

**Historia elegida:** Historia 3 — Asignar vehículo y chofer. _(Es la que trabaja sobre un
recurso compartido —el vehículo— entre varios encargados y varias áreas a la vez, a
diferencia de las Historias 1 y 2, que solo leen o crean datos propios del área.)_

| Pregunta | Qué hace el sistema | Quién decide (analista / negocio / técnica) |
|----------|----------------------|-----------------------------------------------|
| ¿Qué pasa si no hay ningún vehículo del tipo pedido disponible en ese horario? | No asigna nada: muestra que no hay disponibilidad y ofrece directamente proponer una alternativa (Historia 4) o rechazar con motivo (Historia 6). | Negocio (qué alternativas se ofrecen primero) + Analista funcional (cómo se muestra). |
| ¿Qué pasa si dos encargados asignan el mismo vehículo a dos solicitudes superpuestas al mismo tiempo? | La asignación se confirma de forma atómica en el backend, verificando la superposición en el mismo momento de guardar; la segunda recibe "el vehículo ya fue asignado en ese horario" y no se guarda. | Técnica (verificación y guardado en una sola operación) + Negocio (el primero que confirma gana). |
| ¿Qué pasa si el vehículo pasa a mantenimiento después de asignado? | La solicitud sigue Asignada pero el sistema la marca con un aviso para el Encargado, que debe reasignarla o proponer una alternativa. | Negocio (si se avisa al área de inmediato) + Técnica (cómo se detectan las asignaciones afectadas). |
| ¿Qué pasa si el área cancela mientras el Encargado está asignando? | Al confirmar, el backend verifica que la solicitud siga Pendiente; si ya fue cancelada, rechaza la asignación y lo informa. | Técnica (verificación de estado al guardar, igual que en los lotes). |
| ¿Qué pasa si el chofer asignado no está disponible ese día? | En esta etapa no se controla la disponibilidad de choferes (queda como pendiente en HU-12); el Encargado lo resuelve reasignando. | Negocio (definir con los encargados cómo se registra la disponibilidad de un chofer). |

---

## Parte C — Defensa

_Se presenta oralmente al equipo y a la Dirección. No se documenta en este archivo._
