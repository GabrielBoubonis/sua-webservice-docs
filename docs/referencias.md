# Referencias y fuentes

Fuentes utilizadas para el desarrollo, el análisis y la documentación del sistema,
clasificadas en sistemas e integraciones de la Municipalidad, documentación técnica de las
herramientas usadas y fuentes internas del proyecto.

## Sistemas e infraestructura de la Municipalidad de Rosario

- **Sistema Único de Atención (SUA):** plataforma municipal de registro, derivación,
  seguimiento y resolución de reclamos ciudadanos. Destino de todas las operaciones del
  módulo Gestión SUA.
- **API SUA v2:** especificación de los endpoints `PUT /v2/solicitudes/{id}/resolver`
  (resolución sin adjuntos: `idArea`, `fecha`, `solucion`) y `PUT /v2/solicitudes/{id}/derivar`
  (`idAreaDerivada`, `solucion`), provista por el equipo de APIs municipales.
- **Gateway de APIs municipal (Gravitee):** entornos de testing (`t-apimgw.rosario.gob.ar`)
  y producción; autenticación por la cabecera `X-Gravitee-Api-Key`.

## Documentación técnica de las herramientas

- React — https://react.dev
- Vite — https://vite.dev
- Tailwind CSS — https://tailwindcss.com
- Redux Toolkit — https://redux-toolkit.js.org
- PapaParse — https://www.papaparse.com
- Express — https://expressjs.com
- Mongoose — https://mongoosejs.com y el plugin `mongoose-delete`
- MongoDB — https://www.mongodb.com/docs
- node-cron — https://github.com/node-cron/node-cron
- Axios — https://axios-http.com
- JSON Web Tokens (RFC 7519) — https://datatracker.ietf.org/doc/html/rfc7519
- Gravitee API Management — https://documentation.gravitee.io
- PlantUML — https://plantuml.com

## Documentación interna y fuentes primarias

- Repositorios del proyecto: `sua-webservices` (frontend) y `sua-webservices-backend`
  (backend), con su historial de commits y Pull Requests.
- Requerimientos relevados con la Dirección General de Parques y Paseos: áreas frecuentes
  (2098 y 2115), leyendas de solución, criterio de éxito de la API (HTTP 200 OK) y
  necesidades del módulo Rodados (pedido por área, negociación con los encargados).
- Pruebas en el entorno de testing del gateway (diciembre 2026), incluida la respuesta
  `404 No context-path matches the request URI`, que llevó a separar la versión de la API
  de la dirección base.

## Bibliografía de apoyo técnico y metodológico

- OWASP — *Authentication Cheat Sheet* y *Password Storage Cheat Sheet*: mensajes de error
  genéricos, límite de intentos y almacenamiento de contraseñas con bcrypt.
- OWASP — *Mass Assignment Cheat Sheet*: lista blanca de campos editables.
- Metodologías de Análisis y Diseño de Sistemas (UML): diagramas de casos de uso, estados,
  actividad y secuencia.
- Mike Cohn — *User Stories Applied*: formato de historias de usuario y criterios INVEST.
