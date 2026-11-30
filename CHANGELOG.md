# Changelog

Todos los cambios notables en la plataforma **`newsweb-platform`** y su infraestructura de Integración y Entrega Continua (CI/CD) se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/), y este proyecto adhiere a [Versionado Semántico](https://semver.org/lang/es/).

---

## [1.3.0] - 2026-11-30 — Integración en la Nube (GitHub Actions, CircleCI y Docker Hub)

### Agregado

- **Pipeline en CircleCI** (`.circleci/config.yml`): flujo `ci-cd` (`build-test-publish`) sobre ejecutor `ubuntu-2404:current` con disparo automático en cada `push` a `master`.
- **Publicación de artefactos en Docker Hub**: etiquetado automático (`latest`, número de build y SHA corto de commit) y despliegue de imagen hacia `franbetm/newsweb-platform-web-app` mediante credenciales seguras (`DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`).
- **Workflow en GitHub Actions** (`.github/workflows/ci.yml`): ejecución `build-and-test` activada por eventos `push` y `pull_request` sobre `master`.
- **Suite de verificación automatizada en la nube**: comprobación del estado de contenedores (`docker compose ps`), resolución DNS interna (`getent hosts api-service`), disponibilidad de motor (`pg_isready`) y auditoría SQL real en la tabla `ci_healthcheck`.
- **Documentación técnica comparativa** (`docs/CI_CD_REPORTE_COMPARATIVO.md`): análisis de rendimiento (`26 s` Jenkins, `31 s` GitHub Actions, `35 s` job CircleCI) y registro de incidentes reales depurados.

### Corregido

- **Estandarización de nombre de proyecto Compose**: definición explícita de `COMPOSE_PROJECT_NAME=newsweb-platform` en CircleCI para evitar que el directorio del runner (`~/project`) generara la imagen `project-web-app`.
- **Alineación de esquemas y nombres de imagen**: corrección de `IMAGE_NAME` (`newsweb-platform-web-app`) y unificación de la columna `run_number` en las consultas SQL de `ci_healthcheck` dentro de GitHub Actions.
- **Sintaxis declarativa YAML**: normalización de indentación en bloques `steps`, `jobs` y `branches` en `.github/workflows/ci.yml` y `.circleci/config.yml`.

---

## [1.2.0] - 2026-11-18 — Automatización Local con Jenkins (`pollSCM`)

### Agregado

- **Pipeline declarativo en Jenkins** (`Jenkinsfile`): orquestación de etapas de limpieza, construcción, despliegue local y verificación de salud sobre `newsweb-pipeline`.
- **Disparo automático por cambios en repositorio**: configuración de `pollSCM` monitoreando `refs/remotes/origin/master`.
- **Trazabilidad de ejecución**: etiquetado de imágenes locales con número de build (`BUILD_NUMBER`) y hash corto de commit (`GIT_COMMIT`), junto con registro de ejecución en PostgreSQL.

### Cambiado

- **Gestión de variables de entorno en Compose**: incorporación de valores por defecto y manejo seguro de caracteres especiales en `docker-compose.yml` para evitar fallos en ejecuciones no interactivas.

---

## [1.1.0] - 2026-11-10 — Arquitectura Base Multicontenedor

### Agregado

- **Contenerización de la plataforma** (`Dockerfile` y `docker-compose.yml`): definición de los servicios `web-app` (`newsweb_frontend` en Angular/Nginx expuesto en puerto `4200:80`) y `api-service` (`postgres:15.5-alpine` en puerto `5432`).
- **Aislamiento de red y persistencia**: configuración de red interna dedicada (`app-network`) y volumen persistente (`pgdata`) para la base de datos `news_db`.

---

[1.3.0]: https://github.com/FRANBETM/newsweb-platform/compare/v1.2.0...v1.3.0

[1.2.0]: https://github.com/FRANBETM/newsweb-platform/compare/v1.1.0...v1.2.0

[1.1.0]: https://github.com/FRANBETM/newsweb-platform/releases/tag/v1.1.0
