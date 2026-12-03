# Recursos y prerrequisitos

> Guía de referencia para trabajar con el proyecto: cómo levantarlo, cómo trabajar con git
> y cómo administrar usuarios desde la consola.

---

## Antes de empezar (prerrequisitos)

- **Node.js** (versión LTS vigente) — [nodejs.org](https://nodejs.org).
- **MongoDB** local o una cadena de conexión a una base de pruebas.
- **Git** — [git-scm.com](https://git-scm.com/downloads).
- **Un editor de código** — recomendado [Visual Studio Code](https://code.visualstudio.com/).
- **Acceso a los repositorios** `sua-webservices` y `sua-webservices-backend` en GitHub.
- **Para los diagramas:** no hace falta instalar nada — se ven y editan en
  [plantuml.com/plantuml/uml/](https://www.plantuml.com/plantuml/uml/). En VS Code existen
  extensiones de PlantUML.

---

## Cómo levantar el proyecto en local

1. Clonar los dos repositorios en la misma carpeta:
   ```
   git clone https://github.com/MatiasRamirez3097/sua-webservices-backend.git
   git clone https://github.com/MatiasRamirez3097/sua-webservices.git
   ```
2. **Backend:** crear `sua-webservices-backend/.env` con las variables de
   `docs/arquitectura-tecnica.md` §9.1 (como mínimo `DATABASE_URL`, `SECRET_KEY` y
   `ROSARIO_API_URL`), y luego:
   ```
   cd sua-webservices-backend
   npm install
   npm run dev
   ```
   El backend queda en `http://localhost:3000`.
3. **Frontend:** copiar `.env.example` a `.env.development` (trae
   `VITE_ENDPOINT=http://localhost:3000/api`), y luego:
   ```
   cd sua-webservices
   npm install
   npm run dev
   ```
   El frontend queda en `http://localhost:5173`.
4. **Primer usuario:** crear un administrador desde la consola del backend:
   ```
   node scripts/user-admin.js create nombre@rosario.gob.ar --admin
   ```
5. **Usuario de prueba con rol Operador** (opcional): `node scripts/seed-qa-user.js`. Las
   credenciales quedan en `scripts/qa-user.local.json`, que no se sube al repositorio.

> **Cuidado con la API real:** un lote agendado en local llama a la API SUA configurada en
> `ROSARIO_API_URL` cuando llega su hora. Para probar sin tocar solicitudes reales, agendalo
> para dentro de varios días y cancelalo, o apuntá `ROSARIO_API_URL` a una API simulada.

---

## Consola de administración de usuarios

Se ejecuta en la carpeta del backend, con el mismo `.env` del servidor. Las contraseñas se
piden por consola, no se muestran ni quedan en el historial.

| Qué querés hacer | Comando |
|---|---|
| Listar usuarios (incluye eliminados) | `node scripts/user-admin.js list` |
| Crear un usuario (con `--admin` para administrador) | `node scripts/user-admin.js create <email> [--admin]` |
| Blanquear una contraseña | `node scripts/user-admin.js reset-password <email>` |
| Asignar el rol en un sistema | `node scripts/user-admin.js set-role <email> sua consulta\|operador\|supervisor\|none` |
| | `node scripts/user-admin.js set-role <email> rodados solicitante\|encargado\|none` |
| Asignar el área | `node scripts/user-admin.js set-area <email> "Arbolado"` |
| Dar o quitar administrador | `node scripts/user-admin.js set-admin <email> si\|no` |
| Eliminar (recuperable) | `node scripts/user-admin.js delete <email>` |
| Recuperar un eliminado | `node scripts/user-admin.js restore <email>` |
| Migrar usuarios con el esquema de roles viejo | `node scripts/user-admin.js migrate-roles` (el backend también lo hace al arrancar) |

---

## Cheatsheet de git

| Qué querés hacer | Comando |
|---|---|
| Traer el estado actual del repo | `git pull` |
| Crear una rama para un cambio | `git checkout -b nombre-de-la-rama` |
| Ver qué archivos cambiaste | `git status` |
| Agregar los cambios para el próximo commit | `git add .` |
| Guardar los cambios con un mensaje | `git commit -m "mensaje descriptivo"` |
| Subir la rama a GitHub | `git push -u origin nombre-de-la-rama` |
| Volver a `main` y actualizarla | `git checkout main` y `git pull` |
| Ver el historial | `git log --oneline` |

**Flujo recomendado:**

```
git checkout main
git pull
git checkout -b mi-cambio
... editás los archivos ...
git add .
git commit -m "Agrego el filtro por área en Rodados"
git push -u origin mi-cambio
→ abrir el Pull Request en GitHub y mergearlo a main
```

**Reglas para evitar líos:**

- Nunca trabajar directo sobre `main`: cada cambio en su rama y por Pull Request.
- Si un cambio toca frontend y backend, abrir los dos Pull Requests y mergearlos juntos.
- Nunca subir archivos `.env` ni credenciales (`*.local.json`).
- Mensajes de commit descriptivos: qué cambió y por qué, no "cambios".
- **Nunca uses `git push --force`** sobre una rama compartida.

---

## Recursos en línea

- Markdown: [guía básica de GitHub](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).
- PlantUML: [guía de diagramas](https://plantuml.com/es/).
- Documentación de las herramientas del proyecto: ver `docs/referencias.md`.
