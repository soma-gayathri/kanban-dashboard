pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    triggers {
        githubPush()
    }

    environment {
        DOCKER_REPO = 'gopalkomma/kanban-dashboard'
    }

    stages {
        stage('Checkout Source') {
            steps {
                checkout scm
            }
        }

        stage('Build and Tag Image') {
            steps {
                script {
                    def sha = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_URI = "${DOCKER_REPO}:${BUILD_NUMBER}-${sha}"
                }

                sh 'docker build -t "$IMAGE_URI" .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''#!/bin/bash
set +x
set -euo pipefail

export DOCKER_CONFIG="$(mktemp -d)"
trap 'rm -rf -- "$DOCKER_CONFIG"' EXIT

printf '%s' "$DOCKER_TOKEN" | \
docker login -u "$DOCKER_USER" --password-stdin

docker push "$IMAGE_URI"
docker pull "$IMAGE_URI"

echo "Registry push and pull successful."
'''
                }
            }
        }

        stage('Deploy and Health Check') {
            steps {
                sh '''#!/bin/bash
set -Eeuo pipefail

had_previous=false
replacement_started=false

if docker inspect kanban-previous >/dev/null 2>&1; then
    echo "Previous backup container already exists."
    exit 1
fi

rollback() {
    echo "Deployment failed. Starting rollback."

    if [ "$replacement_started" = true ]; then
        docker rm -f kanban-app || true
    fi

    if [ "$had_previous" = true ]; then
        docker rename kanban-previous kanban-app
        docker start kanban-app
    fi
}

trap rollback ERR

if docker inspect kanban-app >/dev/null 2>&1; then
    docker rename kanban-app kanban-previous
    had_previous=true
    docker stop kanban-previous
fi

replacement_started=true

docker run -d \
    --name kanban-app \
    --restart unless-stopped \
    --memory 256m \
    --cpus 0.5 \
    -p 8081:8080 \
    "$IMAGE_URI"

for attempt in {1..18}; do
    status=$(docker inspect \
        --format '{{.State.Health.Status}}' kanban-app)

    echo "Health status: $status"

    if [ "$status" = healthy ]; then
        break
    fi

    if [ "$status" = unhealthy ]; then
        docker logs kanban-app
        false
    fi

    sleep 5
done

test "$(docker inspect --format '{{.State.Running}}' kanban-app)" = true
test "$(docker inspect --format '{{.State.Health.Status}}' kanban-app)" = healthy

curl -fsS --max-time 10 http://127.0.0.1:8081/ | grep -qi '<html'

trap - ERR

if [ "$had_previous" = true ]; then
    docker rm kanban-previous
fi

echo "Deployment and health checks passed."
docker ps --filter name=kanban-app

docker inspect --format \
'User={{.Config.User}} Health={{.State.Health.Status}} Memory={{.HostConfig.Memory}} NanoCPUs={{.HostConfig.NanoCpus}}' \
kanban-app
'''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully.'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }
    }
}
