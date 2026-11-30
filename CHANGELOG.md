# \# Changelog

# 

# \## \[1.3.0] - 2026-11-30

# \- Pipeline en CircleCI (.circleci/config.yml) con pruebas de red/SQL y push a Docker Hub (franbetm/newsweb-platform-web-app).

# \- Definicion de COMPOSE\_PROJECT\_NAME=newsweb-platform, correccion de indentacion YAML y configuracion de DOCKERHUB\_USERNAME y DOCKERHUB\_TOKEN.

# 

# \## \[1.2.0] - 2026-11-30

# \- Workflow en GitHub Actions (.github/workflows/ci.yml) con validacion DNS (getent hosts api-service), pg\_isready y tabla ci\_healthcheck.

# \- Ajuste de IMAGE\_NAME y estandarizacion de columna run\_number.

# 

# \## \[1.1.0] - 2026-11-30

# \- Pipeline local en Jenkins (Jenkinsfile) con pollSCM sobre origin/master y orquestacion Docker Compose.

