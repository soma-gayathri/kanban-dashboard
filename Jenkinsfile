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
        AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '570100093207.dkr.ecr.ap-south-1.amazonaws.com'
    }

    stages {
        stage('Checkout source') {
            steps {
                checkout scm
            }
        }

        stage('Build and tag image') {
            steps {
                script {
                    def sha = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_URI = "${env.ECR_REGISTRY}/kanban-app:${env.BUILD_NUMBER}-${sha}"
                }

                sh 'docker build -t "$IMAGE_URI" .'
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''#!/bin/bash
set -euo pipefail
export DOCKER_CONFIG="$(mktemp -d)"
trap 'rm -rf -- "$DOCKER_CONFIG"' EXIT

/usr/local/bin/aws ecr get-login-password --region "$AWS_REGION" |
    docker login --username AWS --password-stdin "$ECR_REGISTRY"

docker push "$IMAGE_URI"
'''
            }
        }

        stage('Deploy and health check') {
            steps {
                sh '''#!/bin/bash
set -euo pipefail

# Keep the current container available for rollback.
if docker inspect kanban-previous >/dev/null 2>&1; then
    echo "kanban-previous already exists. Resolve it before deploying."
    exit 1
fi

had_previous=false
if docker inspect kanban-app >/dev/null 2>&1; then
    docker stop kanban-app
    docker rename kanban-app kanban-previous
    had_previous=true
fi

rollback() {
    echo "Deployment failed. Restoring previous container."
    docker rm -f kanban-app >/dev/null 2>&1 || true
    if [ "$had_previous" = true ]; then
        docker rename kanban-previous kanban-app
        docker start kanban-app
    fi
}
trap rollback ERR
echo "Simulated deployment failure for rollback test"
false
docker run -d \
    --name kanban-app \
    --restart unless-stopped \
    --memory 256m \
    --cpus 0.5 \
    -p 80:80 \
    "$IMAGE_URI"

for attempt in {1..12}; do
    status=$(docker inspect --format '{{.State.Health.Status}}' kanban-app)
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
curl -fsS --max-time 10 http://127.0.0.1/ | grep -qi '<html'

trap - ERR

if [ "$had_previous" = true ]; then
    docker rm kanban-previous
fi

echo "Deployment and health checks passed."
docker ps --filter name=kanban-app
'''
            }
        }
    }
}
