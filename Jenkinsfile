pipeline {
    agent any

    options {
        timestamps()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        COMPOSE_PROJECT_NAME = 'newsweb-pipeline'
        DB_USER = "${env.DB_USER ?: 'postgres'}"
        DB_PASSWORD = "${env.DB_PASSWORD ?: 'postgres'}"
        DB_NAME = "${env.DB_NAME ?: 'news_db'}"
        API_HOST = "${env.API_HOST ?: 'api-service'}"
        PORT = "${env.PORT ?: '4200'}"
        IMAGE_NAME = 'newsweb-pipeline-web-app'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Obteniendo el código fuente desde GitHub...'
                checkout scm
                script {
                    env.SHORT_COMMIT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }
                echo "Build #${env.BUILD_NUMBER} | Commit: ${env.SHORT_COMMIT}"
            }
        }

        stage('Build') {
            steps {
                echo "Limpiando ejecución previa y construyendo imagen con etiquetas :${env.BUILD_NUMBER}, :${env.SHORT_COMMIT} y :latest..."
                sh '''
                    set -e
                    docker compose down --remove-orphans || true
                    docker rm -f api-service newsweb_frontend 2>/dev/null || true
                    docker compose up --build -d

                    docker tag "${IMAGE_NAME}:latest" "${IMAGE_NAME}:${BUILD_NUMBER}"
                    docker tag "${IMAGE_NAME}:latest" "${IMAGE_NAME}:${SHORT_COMMIT}"
                    docker image ls "${IMAGE_NAME}"
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Ejecutando pruebas estrictas de red y consulta SQL real contra PostgreSQL...'
                sh '''
                    set -e
                    docker compose ps

                    # 1. Resolución DNS interna desde el contenedor frontend hacia el servicio de datos
                    docker compose exec -T web-app getent hosts "${API_HOST}"

                    # 2. Espera activa hasta que PostgreSQL acepte conexiones
                    RETRIES=15
                    until docker compose exec -T api-service pg_isready -U "${DB_USER}" -d "${DB_NAME}" -h localhost >/dev/null 2>&1; do
                        RETRIES=$((RETRIES - 1))
                        if [ "$RETRIES" -le 0 ]; then
                            echo "Error: PostgreSQL no respondió a tiempo."
                            exit 1
                        fi
                        sleep 2
                    done

                    # 3. Consulta SQL real contra news_db para validar lectura y escritura efectiva
                    docker compose exec -T api-service psql -U "${DB_USER}" -d "${DB_NAME}" -v ON_ERROR_STOP=1 -c "
                        CREATE TABLE IF NOT EXISTS ci_healthcheck (
                            id SERIAL PRIMARY KEY,
                            build_number VARCHAR(32) NOT NULL,
                            commit_sha VARCHAR(32) NOT NULL,
                            checked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                        );
                        INSERT INTO ci_healthcheck (build_number, commit_sha)
                        VALUES ('${BUILD_NUMBER}', '${SHORT_COMMIT}');
                        SELECT id, build_number, commit_sha, checked_at
                        FROM ci_healthcheck
                        ORDER BY id DESC
                        LIMIT 3;
                    "
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline exitoso para newsweb-platform (Build #${env.BUILD_NUMBER}, commit ${env.SHORT_COMMIT})."
        }
        failure {
            echo "El pipeline falló en el Build #${env.BUILD_NUMBER}. Revisa la salida de consola para el diagnóstico."
        }
        always {
            echo 'Finalizando ejecución del pipeline de CI en Jenkins.'
        }
    }
}