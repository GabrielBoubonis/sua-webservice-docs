# Formato de los archivos CSV — detalle

_Detalle del archivo que se carga en Gestión SUA y de los archivos que descarga Estado de
cargas. Es el respaldo de las pantallas 3 y 4 de `diseño-ui.md` y de RF-15 a RF-18 y RF-33.
La lectura la hace el frontend (`src/utils/parseRequestCsv.js`, con PapaParse) y el backend
vuelve a validar los ids al recibir el lote._

---

## Archivo de carga (Gestión SUA)

| Regla | Detalle |
|---|---|
| Columna de id | `id`, o uno de sus alias: `id_solicitud`, `idsolicitud`, `solicitud`, `nro_solicitud`. No distingue mayúsculas. |
| Otras columnas | Se permiten y se ignoran (por ejemplo, un CSV exportado del SUA con varias columnas). |
| Sin encabezado | Se acepta un archivo de **una sola columna** cuya primera fila ya es un id numérico. |
| Valor válido | Un número entero positivo (solo dígitos, mayor a 0), por ejemplo `8148633`. Se ignoran los espacios alrededor. |
| Filas vacías | Se ignoran. |
| Duplicados | Un id repetido se marca "Duplicado, se omite" y se envía una sola vez. |
| Inválidos | Una fila vacía en la columna de id o con letras, decimales o signos se marca "Id inválido" y **bloquea** el agendado hasta corregir el archivo. |
| Formato anterior | Si el archivo tiene columnas `sua` o `anio` y no tiene columna de id, se rechaza explicando que ahora se usa el id de la solicitud. |
| Tamaño | Hasta 5000 ids por lote (lo valida el backend). |
| Codificación | UTF-8, con o sin BOM; separador detectado automáticamente (coma o punto y coma). |

### Ejemplos

Válido, con encabezado:

```
id
8148633
8148745
8148747
```

Válido, sin encabezado:

```
8148633
8148745
```

Válido, con otras columnas (se usa solo `id_solicitud`):

```
id_solicitud;direccion;fecha
8148633;San Martín 1234;2026-11-20
8148745;Córdoba 2010;2026-11-21
```

Rechazado (formato de la API v1):

```
sua;anio
123456;2025
```

---

## Archivos que descarga Estado de cargas

| Archivo | Cuándo | Columnas |
|---|---|---|
| `errores_lote.csv` | Acción "Errores" en un lote con algún registro fallido. | `id`, `detalle_error` |
| `resultados_lote.csv` | Acción "Resultados" en un lote con algún registro exitoso. | `id`, `estado` (`OK` o `ERROR`), `detalle_error` |

Los dos tienen la columna `id`, así que **se pueden volver a cargar tal cual en Gestión
SUA**: la columna `detalle_error` se ignora. Es el camino previsto para reintentar los
registros que fallaron, una vez corregida la causa (no hay reintento automático, ver
`alcance.md` §3).

---

## Conteo

| Concepto | Cantidad |
|---|---|
| Nombres aceptados para la columna de id | 5 |
| Estados posibles de una fila en la vista previa | 3 (Válido, Duplicado, Id inválido) |
| Filas visibles en la vista previa | Hasta 200 |
| Ids por lote | Hasta 5000 |
