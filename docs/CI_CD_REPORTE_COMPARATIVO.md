# Reporte Técnico CI/CD: Comparativa de Herramientas y Resolución de Incidentes

## 1. Comparativa de Herramientas CI/CD (`commit 305e6db` — rama `master`)

| Criterio                      | Jenkins (Local en Docker)                                              | GitHub Actions                                                            | CircleCI                                                                        |
|:----------------------------- |:---------------------------------------------------------------------- |:------------------------------------------------------------------------- |:------------------------------------------------------------------------------- |
| **Tipo de alojamiento**       | Autoalojado (contenedor `jenkins/jenkins:lts` en Docker Desktop)       | SaaS nativo integrado en GitHub                                           | SaaS externo en la nube conectado a GitHub                                      |
| **Archivo de configuración**  | `Jenkinsfile` (Groovy Declarative Pipeline)                            | `.github/workflows/ci.yml` (YAML)                                         | `.circleci/config.yml` (YAML v2.1)                                              |
| **Disparador usado**          | `pollSCM` contra `origin/master`                                       | `push` y `pull_request` a `master`                                        | Webhook automático en `push` a `master`                                         |
| **Ejecución evaluada**        | Build #20 (`305e6db`)                                                  | Run #18 (`305e6db`)                                                       | Pipeline #2 / Build #8 (`305e6db`)                                              |
| **Tiempo de ejecución**       | **26 s**                                                               | **31 s** (35 s en Run #16)                                                | **35 s** (job) / **1m 12s** (workflow completo)                                 |
| **Caché de capas Docker**     | Persistente en el daemon local de Docker Desktop                       | Efímero por runner (`ubuntu-latest`)                                      | Efímero en VM (`ubuntu-2404:current`)                                           |
| **Pruebas ejecutadas**        | Build Compose, DNS `api-service`, `pg_isready` y SQL `ci_healthcheck`  | Build Compose, DNS `api-service`, `pg_isready` y SQL `ci_healthcheck`     | Build Compose, DNS `api-service`, `pg_isready` y SQL `ci_healthcheck`           |
| **Publicación de artefactos** | Etiquetado local (`latest`, build, SHA)                                | Etiquetado en runner (`latest`, run, SHA)                                 | Etiquetado y `docker push` a Docker Hub (`franbetm/newsweb-platform-web-app`)   |
| **Gestión de secretos**       | Credenciales internas de Jenkins                                       | GitHub Secrets                                                            | Project Environment Variables (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`)         |
| **Ventaja principal**         | Control total del entorno, sin límites de minutos y caché local rápida | Cero infraestructura adicional y trazabilidad directa junto al código/PRs | Máquinas dedicadas con Docker nativo y flujo fluido hacia registros externos    |
| **Limitación principal**      | Requiere mantener el contenedor/servidor activo y administrar plugins  | Runners efímeros reconstruyen capas si no se configura caché externa      | Requiere configurar contexto/variables externas y tiene cuota gratuita limitada |

---

## 2. Registro de Problemas Reales Encontrados y Soluciones

**Discrepancia en el nombre de imagen generada por Docker Compose en GitHub Actions (`No such image: newsweb-pipeline-web-app:latest`)**

- **Causa:** En el entorno local el proyecto se ejecutaba bajo el nombre `newsweb-pipeline`, mientras que en el runner de GitHub Actions Docker Compose tomó el nombre del repositorio (`newsweb-platform`), generando `newsweb-platform-web-app`.
- **Solución:** Se actualizó la variable `IMAGE_NAME` a `newsweb-platform-web-app` en `.github/workflows/ci.yml` antes de ejecutar `docker tag`.

**Error de esquema SQL en verificación de base de datos (`column "build_number" of relation "ci_healthcheck" does not exist`)**

- **Causa:** Al adaptar la consulta de auditoría desde Jenkins hacia GitHub Actions, la tabla `ci_healthcheck` se creó con la columna `run_number`, pero las sentencias `INSERT` y `SELECT` seguían referenciando `build_number`.
- **Solución:** Se estandarizó el nombre de columna `run_number` en el DDL y DML del paso de pruebas en `.github/workflows/ci.yml`.

**Prefijo de proyecto dinámico en runners de CircleCI (`No such image: newsweb-platform-web-app:latest` / `project-web-app`)**

- **Causa:** CircleCI clona el código fuente dentro del directorio `~/project`, por lo que Docker Compose nombró automáticamente la imagen resultante como `project-web-app`.
- **Solución:** Se fijó `COMPOSE_PROJECT_NAME: newsweb-platform` en el bloque `environment` de `.circleci/config.yml` para garantizar nombres determinísticos de red, volúmenes e imágenes.

**Errores de indentación YAML al editar workflows declarativos**

- **Causa:** Al estructurar los bloques `branches`, `steps` y `jobs` en `.github/workflows/ci.yml` y `.circleci/config.yml`, algunos ítems de lista quedaron sin sangría respecto a su clave padre.
- **Solución:** Se normalizó la indentación a 2 espacios por nivel y se validó la sintaxis antes de confirmar los commits.

**Fallo de autenticación hacia Docker Hub por variables de entorno en CircleCI (`Faltan DOCKERHUB_USERNAME o DOCKERHUB_TOKEN`)**

- **Causa:** Inicialmente las credenciales no estaban cargadas en el proyecto de CircleCI y, en un primer intento, se registró el valor del usuario en el campo *Name* en lugar de crear las claves `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`.
- **Solución:** Se generó un Personal Access Token (`dckr_pat_...`) con permisos de lectura/escritura en Docker Hub, se validó localmente con `docker login` y se registraron las variables `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` en *Project Settings → Environment Variables* de CircleCI.
