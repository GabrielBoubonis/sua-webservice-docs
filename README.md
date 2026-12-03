# SUA Webservices — Documentación técnica

> Organismo: Dirección General de Parques y Paseos — Municipalidad de Rosario
> Área responsable: Centro de Informática Local (CIL)
> Repositorios: [sua-webservices](https://github.com/MatiasRamirez3097/sua-webservices) (frontend) · [sua-webservices-backend](https://github.com/MatiasRamirez3097/sua-webservices-backend) (backend)
> Estado: en pruebas sobre el entorno de testing de la API SUA v2 (diciembre 2026)

## Equipo

Ver [equipo.md](equipo.md)

## Descripción del proyecto

SUA Webservices es una aplicación web interna que permite resolver y derivar **de forma
masiva y programada** solicitudes del SUA (Sistema Único de Atención de la Municipalidad de
Rosario). En lugar de resolver o derivar una por una desde la interfaz del SUA, un operador
sube un archivo CSV con los ids de las solicitudes, completa una única vez los datos de la
operación (área, fecha, leyenda de solución o área de destino) y elige cuándo se ejecuta.
Un proceso programado del backend toma el lote a la hora indicada y llama, solicitud por
solicitud, a la API SUA v2 publicada en el gateway de APIs municipal. El resultado de cada
registro queda disponible para consultar y descargar.

El sistema incluye gestión de usuarios con roles por sistema, y un segundo módulo en
desarrollo, **Rodados**, para que las áreas pidan vehículos y los encargados de la flota
los asignen.

## Caso de estudio

**Organismo comitente:** Dirección General de Parques y Paseos — Municipalidad de Rosario.

Las áreas de la Dirección reciben a diario solicitudes del SUA que, una vez atendidas en
el terreno, tienen que cerrarse en el sistema: resolverlas con una leyenda de solución o
derivarlas a otra área. Cuando son decenas o cientos por día, hacerlo a mano desde el SUA
consume horas de trabajo administrativo repetitivo y es propenso a errores (solicitudes
olvidadas, leyendas distintas para el mismo trabajo, fechas mal cargadas).

SUA Webservices no reemplaza al SUA: se integra con él como una capa complementaria que
automatiza el cierre masivo a través de la API oficial (`PUT /v2/solicitudes/{id}/resolver`
y `PUT /v2/solicitudes/{id}/derivar`). La aplicación no lee ni modifica la base del SUA
directamente; todo pasa por el gateway, con una API key propia del sistema.

## Hitos

| Fecha | Hito o actividad | Estado |
|-------|------------------|--------|
| Nov 2025 | Inicio del frontend (React + Vite) y del backend (Express + MongoDB) | Realizado |
| Nov 2025 | Carga de lotes por número de SUA + año contra la API v1 | Reemplazado |
| Nov 2026 | Migración a la API SUA v2: lotes por id de solicitud, `resolver` y `derivar` | Realizado |
| Nov 2026 | Endurecimiento de seguridad: alta de usuarios solo por administrador, límite de intentos de login, política de contraseñas, invalidación de sesiones | Realizado |
| Nov 2026 | Rediseño visual completo (tema oscuro violeta, componentes propios) | Realizado |
| Nov 2026 | Roles por sistema (SUA y Rodados) con permisos y migración automática de usuarios | Realizado |
| Nov 2026 | Éxito de cada registro solo con HTTP 200 OK; versión de la API en cada endpoint | Realizado |
| Dic 2026 | Pruebas contra la API SUA v2 en el gateway de testing | En curso |
| A definir | Módulo Rodados conectado al backend (solicitudes, negociación y asignación) | Pendiente |
| A definir | Pase a producción en la infraestructura del CIL | Pendiente |

## Estructura del repositorio

```
/
├── README.md
├── equipo.md
├── RECURSOS.md                         ← leer antes de empezar: cómo levantar el proyecto, git, consola de usuarios
├── docs/
│   ├── stakeholders.md
│   ├── requisitos.md
│   ├── alcance.md
│   ├── historias-de-usuario.md
│   ├── casos-de-uso.md
│   ├── DoR.md
│   ├── Slicing.md
│   ├── er-modelo.md
│   ├── diseño-ui.md
│   ├── formato-csv.md                  ← detalle del archivo de carga y de los CSV que descarga el sistema (respaldo de diseño-ui.md)
│   ├── arquitectura-tecnica.md         ← decisiones técnicas de implementación (stack, API, seguridad, despliegue)
│   └── referencias.md
└── diagramas/
    ├── casos-de-uso.puml
    ├── er.puml
    ├── estados-lote.puml               ← estados del Lote y de cada registro
    ├── estados-solicitud-vehiculo.puml ← estados propuestos para Rodados
    ├── actividad-procesar-lote.puml    ← flujo del proceso programado contra la API SUA v2
    ├── secuencia-agendar-lote.puml     ← login, carga del CSV y ejecución del lote
    └── wireframes/
```

## Uso de inteligencia artificial

El equipo usó Claude (Anthropic) como herramienta de apoyo en el desarrollo (refactor del
frontend y del backend, rediseño visual, endurecimiento de seguridad, migración a la API v2
y modelo de roles) y en la redacción de esta documentación (`docs/`, `diagramas/`).
Las decisiones de fondo — alcance, reglas de negocio, roles y permisos, criterio de éxito de
la API, elección de tecnologías — fueron tomadas por el equipo; la IA se usó para
implementar, redactar y mantener la trazabilidad entre documentos una vez tomadas esas
decisiones. Todo el contenido generado fue revisado y probado por el equipo antes de
incorporarse.

## Instrucciones operativas

- Los cambios de código se suben en una rama nueva y entran a `main` por Pull Request,
  mergeando **frontend y backend juntos** cuando un cambio afecta a los dos.
- Mantener esta documentación al día cuando cambie una regla de negocio, un endpoint o un rol:
  el número de requisito (RF/RNF) es la referencia que usan el resto de los documentos.
- Los diagramas se mantienen en formato PlantUML (`.puml`). Se pueden visualizar en
  [plantuml.com](https://www.plantuml.com/plantuml/uml/).
- Los wireframes (`diagramas/wireframes/*.svg`) son esquemas de estructura, no capturas: la
  estética final está en la aplicación.
