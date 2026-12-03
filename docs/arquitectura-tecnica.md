# Arquitectura técnica

_Este documento complementa a los demás con las decisiones técnicas concretas de la
implementación: stack, contrato de la API interna, integración con la API SUA v2,
seguridad, proceso programado, configuración y operación. Los `.md` funcionales llevan
una referencia breve hacia acá cuando aplica; el detalle vive solo en este archivo._

_Todas las piezas son gratuitas / de código abierto, sin costo de licencia._

---

## 1. Stack tecnológico

| Capa | Elección | Motivo |
|---|---|---|
| Frontend | React 19 + Vite 7 | Ecosistema amplio, build rápido; el equipo ya lo usaba. |
| Estilos | Tailwind CSS 4 (tokens de color en `@theme`) | Estilos en el mismo componente; el tema se define con variables, lo que permitió el tema oscuro sin reescribir componentes. |
| Estado del frontend | Redux Toolkit + React Redux | Un store para sesión, lotes y usuarios, con thunks para las llamadas a la API. |
| Formularios y avisos | Formik + Yup (ingreso), SweetAlert2 (confirmaciones y avisos) | Validación declarativa del ingreso; diálogos de confirmación con estilo propio. |
| Lectura de CSV | PapaParse | Lee el archivo en el navegador, detecta el separador y tolera BOM. |
| Backend | Node.js + Express 5 (ES modules) | Mismo lenguaje que el frontend; Express alcanza para el tamaño del sistema. |
| Base de datos | MongoDB + Mongoose 8 + `mongoose-delete` | Documentos flexibles para los datos propios de cada tipo de lote; el plugin resuelve la eliminación lógica. |
| Autenticación | JWT (`jsonwebtoken`, `passport-jwt`) + `bcryptjs` | Sesión sin estado en el servidor, firmada con HS256; contraseñas con bcrypt. |
| Proceso programado | `node-cron` | Revisión cada 5 minutos dentro del mismo proceso del backend, sin infraestructura extra. |
| Cliente HTTP hacia el SUA | `axios` | Control fino de timeout, redirecciones y validación del código de respuesta. |
| Validación de entrada | `joi` | Esquemas para el alta de usuarios por la ruta de autenticación. |
| Calidad | ESLint 9 (frontend) | Reglas de React Hooks y Fast Refresh. No hay tests automatizados todavía (ver §10). |

**Fuera de esta elección (y por qué):** no se usa TypeScript (el proyecto arrancó en
JavaScript y el tamaño no lo justificó todavía); no se usa una cola de trabajos externa
(Redis/BullMQ), porque el volumen —unos pocos lotes por día— no lo necesita (ver RNF-04).

---

## 2. Estructura de los repositorios

```
sua-webservices/                  (frontend)
├── src/
│   ├── Api.jsx                   ← cliente axios: base VITE_ENDPOINT, token, cierre de sesión en 401
│   ├── Router.jsx                ← rutas protegidas por permisos
│   ├── components/               ← ui/ (Page, Dialog, Tabs, Status…), navbar, footer, csvProcessor, password…
│   ├── pages/                    ← home, gestionesSua, estadoCargas, usuarios, rodados
│   ├── redux/slices/             ← auth, users, batches
│   └── utils/                    ← access.js (permisos), parseRequestCsv.js, passwordPolicy.js, batchFormat.js
└── .env.example

sua-webservices-backend/          (backend)
├── src/
│   ├── index.js                  ← app Express, cabeceras, CORS, rutas, manejador de errores, scheduler
│   ├── config/database.js        ← conexión a MongoDB + migración de roles al arrancar
│   ├── controllers/              ← auth/, sua/batch.controller.js, rodados/
│   ├── jobs/scheduler.js         ← proceso programado contra la API SUA v2
│   ├── middlewares/              ← passport.js (JWT), auth.js (requireAuth, requireAdmin, requirePermission)
│   ├── models/                   ← User, Batch, BatchItem, Vehicle, Driver, Owner, VehicleRate
│   ├── routes/
│   └── utils/                    ← roles.js, migrateRoles.js, loginLimiter.js, password.util.js, token.util.js, date.util.js
└── scripts/
    ├── user-admin.js             ← consola de administración de usuarios
    └── seed-qa-user.js           ← usuario de prueba local (credenciales en qa-user.local.json, ignorado por git)
```

---

## 3. Contrato de API interno

API REST, JSON, base `/api`. Salvo el ingreso, todas las rutas exigen
`Authorization: Bearer <token>`. Respuesta típica: `{ success, response, error }`.

| Recurso | Endpoints | Permiso | RF relacionados |
|---|---|---|---|
| `/api/auth` | `POST /signin` (ingreso), `GET /token` (datos del usuario a partir del token), `POST /` (alta de usuario) | Público / sesión / Administrador | RF-01 a RF-04 |
| `/api/users` | `PUT /changepassword` | Sesión | RF-05 |
| `/api/users` | `GET /`, `GET /search/:search`, `GET /getone/:id`, `POST /create`, `PUT /update/:id` (incluye blanqueo si trae `password`), `PUT /softdelete/:id` | `usuarios.administrar` (Administrador) | RF-06 a RF-10 |
| `/api/batches` | `GET /`, `GET /getone/:id?onlyErrors=&fields=&itemsFields=` | `lotes.ver` | RF-30 a RF-33 |
| `/api/batches` | `POST /` | `lotes.crear` | RF-14 a RF-22 |
| `/api/batches` | `PATCH /cancel/:id`, `PATCH /reschedule/:id` | `lotes.gestionar_propios` o `lotes.gestionar_todos` (el controlador verifica la autoría) | RF-34, RF-35, RF-37 |
| `/api/batches` | `DELETE /deleteone/:id` | `lotes.gestionar_todos` | RF-36 |
| `/api/rodados/vehicles`, `/drivers`, `/owners` | `GET /`, `GET /:search`, `GET /getone/:id` | `rodados.solicitar` o `rodados.flota` | RF-49 |
| `/api/rodados/vehicles`, `/drivers`, `/owners` | `POST /` | `rodados.flota` | RF-49 |

**Usuario que recibe el frontend** (al ingresar y en `GET /auth/token`):

```json
{
  "id": "…", "email": "…", "name": "…", "surname": "…", "area": "Centralizacion",
  "isAdmin": false, "suaRole": "operador", "rodadosRole": null,
  "permissions": ["lotes.ver", "lotes.crear", "lotes.gestionar_propios"]
}
```

El frontend decide qué mostrar con `permissions`, sin repetir la lógica de los roles.

**Alta de un lote** (`POST /api/batches`):

```json
{
  "type": "RESOLUCION",
  "date": "2026-11-28T10:00",
  "idArea": 2098,
  "scheduledFor": "2026-11-28T22:00",
  "data": { "legend": "Se realizó la poda solicitada." },
  "records": [{ "id": "8148633" }, { "id": "8148745" }]
}
```

En una derivación no van `date` ni `idArea`, y `data` lleva `idAreaDerivada`.

---

## 4. Integración con la API SUA v2

| Concepto | Valor |
|---|---|
| Dirección base | `ROSARIO_API_URL`, **sin versión** (testing: `https://t-apimgw.rosario.gob.ar/sua-api`). Se le quita una `/` final si la tiene. |
| Versión | Va en cada endpoint (`/v2/...`), porque no todos los endpoints del SUA usan la misma. |
| Autenticación | Cabecera `X-Gravitee-Api-Key: ROSARIO_API_KEY`. |
| Resolver | `PUT /v2/solicitudes/{id}/resolver` — cuerpo `{ "idArea": 2098, "fecha": "2026-11-28 10:00:00", "solucion": "…" }` (sin adjuntos). |
| Derivar | `PUT /v2/solicitudes/{id}/derivar` — cuerpo `{ "idAreaDerivada": 2115, "solucion": "…" }`. Si la solicitud tiene una derivación vigente, la API la resuelve parcialmente y la rederiva. |
| Éxito | **Solo HTTP 200 OK** (RF-26). `axios` se configura con `validateStatus: () => true` y `maxRedirects: 0`, y el código se evalúa a mano. |
| Error | Se guarda `[código] detalle`, tomando `detail`, `message` o `error` del cuerpo, o el texto (hasta 300 caracteres). Si fue un 2xx distinto de 200 o una redirección: "La API no confirmó la operación (se esperaba 200 OK)". |
| Timeout | 30 segundos por llamada (RNF-02). |
| Ritmo | 200 ms de pausa entre llamadas (RNF-01). |
| Leyenda | Comillas dobles → `”`, saltos de línea → espacio (RF-29). |
| TLS | Verificación deshabilitada en testing (`rejectUnauthorized: false`) por el certificado del gateway; debe habilitarse en producción (RNF-12). |

**Errores frecuentes y su causa:**

| Detalle registrado | Causa probable |
|---|---|
| `[404] No context-path matches the request URI.` | El gateway no tiene una API publicada en esa dirección: `ROSARIO_API_URL` está mal o la API no está publicada en ese entorno. |
| `[401]` o `[403]` del gateway | API key inválida, vencida o sin suscripción a la API. |
| `[400]` / `[409]` de la API SUA | Problema de la solicitud (por ejemplo, ya resuelta o área inválida): revisar el detalle. |
| `timeout of 30000ms exceeded` | El gateway o la API no respondieron a tiempo. |

---

## 5. Mecanismos de seguridad

| Mecanismo | Implementación | Requisito |
|---|---|---|
| Contraseñas | bcrypt; política única en `password.util.js` (backend) y `passwordPolicy.js` (frontend), que deben mantenerse iguales. | RNF-05 |
| Sesión | JWT HS256 con `SECRET_KEY` (mínimo 16 caracteres o el backend no arranca), vigencia `JWT_EXPIRES_IN` (12 h). Se valida además por `iat`, lo que invalida también tokens viejos sin vencimiento. | RF-04, RNF-06 |
| Invalidación | El token deja de valer si `iat` es anterior a `passwordChangedAt`. El cambio propio devuelve un token nuevo para la sesión en uso. | RF-04, RF-05 |
| Error genérico | Mensaje único y comparación contra un hash ficticio cuando el usuario no existe, para que el tiempo de respuesta no revele si existe. | RF-02 |
| Límite de intentos | En memoria: 5 fallos por IP+usuario o 30 por IP en 15 minutos → 429. Detrás de un proxy, `TRUST_PROXY=1` para que la IP sea la real. | RF-03 |
| Permisos | `requirePermission(...)` en cada ruta; la autoría de un lote se verifica en el controlador. | RF-11, RF-37 |
| Asignación masiva | Lista blanca de campos editables por recurso; el hash nunca se devuelve. | RNF-08 |
| Cabeceras | `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Cache-Control: no-store`, sin `X-Powered-By`; cuerpo máximo 2 MB; errores sin traza. | RNF-09 |
| CORS | Orígenes de `CORS_ORIGIN` (lista separada por comas). | RNF-10 |

---

## 6. Roles y permisos

- **Fuente de verdad:** `src/utils/roles.js` (backend) define los permisos, los roles de
  cada sistema (`SUA_ROLES`, `RODADOS_ROLES`), `permissionsOf(user)` y `can(user, permiso)`.
  Un Administrador tiene todos los permisos.
- **Frontend:** `src/utils/access.js` repite solo los nombres de los permisos y las
  descripciones de los roles para la pantalla; decide con la lista `permissions` que manda
  el backend.
- **Para agregar un permiso o un rol:** se agrega en `roles.js`, se usa en la ruta con
  `requirePermission`, y en el frontend en `access.js` (menú, rutas y botones).
- **Migración:** `src/utils/migrateRoles.js` corre al conectar la base. Busca usuarios con
  los campos viejos (`role`, `permissions`), calcula los nuevos (`isAdmin`, `suaRole`,
  `rodadosRole`) y borra los viejos. Es idempotente. Equivalencias: `admin` →
  Administrador; en `gestionsua` o `estadocargas`, el rol más alto de los dos (`viewer` →
  Consulta, `operator` → Operador, `manager` → Supervisor); en `rodados`, `manager` →
  Encargado y el resto → Solicitante; `fiscalizado` → Encargado.

---

## 7. Proceso programado

- `startScheduler()` registra un `cron.schedule("*/5 * * * *")` al arrancar el backend.
- Una bandera `running` evita que dos vueltas se superpongan si un lote demora más de
  5 minutos.
- En cada vuelta toma lotes de a uno con
  `findOneAndUpdate({ status: "PENDING", scheduledAt: { $lte: ahora } }, { status: "PROCESSING" })`,
  ordenados por `scheduledAt`, hasta que no quede ninguno listo (RF-23).
- Por cada registro `PENDING` del lote: arma la llamada (`buildStrategy`), la ejecuta,
  guarda el resultado y suma `processed` (y `errorsCount` si falló) con `$inc`.
- Si algo inesperado falla al procesar un lote, se registra en el log, el lote se marca
  `COMPLETED` y la vuelta sigue con el próximo (RNF-03).
- El flujo completo está en `diagramas/actividad-procesar-lote.puml`.

---

## 8. Manejo de errores y casos de falla

### 8.1 Sesión

| Escenario | Qué hace el sistema |
|---|---|
| El token vence o la contraseña se cambió en otro lado. | La API responde 401; el cliente cierra la sesión y vuelve al ingreso, conservando el email recordado. |
| El backend no está configurado en el frontend (`VITE_ENDPOINT` vacío o mal). | El ingreso muestra "No se pudo conectar con el servidor", no el error de credenciales. |
| Un usuario sin permisos llama directo a la API. | 403 "No tenés permisos para realizar esta acción". |

### 8.2 Carga y procesamiento de lotes

| Escenario | Qué hace el sistema |
|---|---|
| El CSV tiene ids inválidos. | El frontend no deja agendar; si llegaran igual, el backend rechaza el lote completo indicando las filas. |
| Un usuario cancela un lote en el mismo instante en que el proceso lo toma. | Solo una de las dos operaciones gana, porque ambas se condicionan al estado `PENDING`. |
| El backend se reinicia en medio de un lote. | El lote queda `PROCESSING` con los registros ya procesados guardados. **No se retoma solo** (ver §10): hay que volver a ponerlo `PENDING` desde la base; los registros ya procesados no se reenvían porque solo se procesan los `PENDING`. |
| La API devuelve un error para algunos registros. | Quedan con su detalle; se descargan desde Estado de cargas y se vuelven a cargar. |

### 8.3 Concurrencia

| Escenario | Qué hace el sistema |
|---|---|
| Dos vueltas del cron coinciden. | La bandera `running` hace que la segunda no haga nada. |
| Dos instancias del backend en paralelo. | **No soportado** (RNF-04): el cron correría dos veces (la toma atómica evita procesar el mismo lote dos veces, pero el límite de intentos de login no se comparte). |

---

## 9. Configuración, despliegue y operación

### 9.1 Variables de entorno

| Variable | Dónde | Descripción |
|---|---|---|
| `VITE_ENDPOINT` | Frontend (`.env.development` / `.env.production`) | Dirección del backend terminada en `/api`. Se fija al compilar: cambiarla exige un nuevo `npm run build`. |
| `DATABASE_URL` | Backend | Cadena de conexión de MongoDB. |
| `SECRET_KEY` | Backend | Clave de firma de los JWT (mínimo 16 caracteres). |
| `JWT_EXPIRES_IN` | Backend | Vigencia de la sesión (por defecto `12h`). |
| `PORT` | Backend | Puerto (por defecto 3000). |
| `CORS_ORIGIN` | Backend | Orígenes permitidos, separados por comas. |
| `TRUST_PROXY` | Backend | `1` si el backend está detrás de un proxy inverso. |
| `ROSARIO_API_URL` | Backend | Base de la API SUA en el gateway, **sin versión**. |
| `ROSARIO_API_KEY` | Backend | API key del gateway. |

Ningún `.env` se sube al repositorio. El frontend trae un `.env.example` como guía.

### 9.2 Despliegue

1. Mergear frontend y backend **juntos** (comparten el formato de usuario y permisos).
2. Backend: `git pull`, `npm install`, revisar el `.env`, reiniciar (`npm start`). Al
   arrancar se migran los usuarios si hace falta.
3. Frontend: `git pull`, `npm install`, revisar `.env.production`, `npm run build` y publicar
   la carpeta `dist/`.

### 9.3 Operación

- **Usuarios desde la consola:** `node scripts/user-admin.js` (ver `RECURSOS.md`).
- **Copias de seguridad:** las define el CIL (RNF-19); con MongoDB alcanza con un
  `mongodump` programado.
- **Logs:** el backend registra cada petición (`morgan`), cada llamada a la API SUA y el
  inicio y fin de cada lote.

---

## 10. Pendientes técnicos

| Pendiente | Impacto | Propuesta |
|---|---|---|
| Confirmar la dirección de la API v2 en el gateway de testing | Todos los registros fallan con 404 hasta confirmarla | Validarla con el equipo de APIs y probar con un `curl` de solo lectura antes de cargar un lote. |
| Habilitar la verificación TLS en producción | Seguridad de la conexión con el gateway | Quitar `rejectUnauthorized: false` cuando el certificado sea válido (RNF-12). |
| Lotes que quedan `PROCESSING` tras un reinicio | Un lote puede quedar a medias | Al arrancar, devolver a `PENDING` los lotes `PROCESSING` (los registros procesados no se reenvían). |
| Tests automatizados | Las reglas de permisos y del proceso se prueban a mano | Tests del backend con una API SUA simulada y usuarios de cada rol. |
| Módulo Rodados | Solo modelos y altas básicas | Modelos `SolicitudVehiculo` y `MensajeSolicitud`, endpoints con filtro por área y pantallas (ver `Slicing.md`). |
| Varias instancias del backend | Hoy no soportado | Mover el límite de intentos a Redis y el proceso programado a una única instancia o a una cola. |
