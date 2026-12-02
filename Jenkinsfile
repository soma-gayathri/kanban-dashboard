pipeline {
    agent any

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
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }
}
