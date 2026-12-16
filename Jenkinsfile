pipeline {
    agent any

    environment {
        REGISTRY   = 'docker.io'
        IMAGE_NAME = 'loicsaffo/demo-api'
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
                }
                echo "Image : ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
            }
        }

        stage('Install & Lint') {
            agent { docker { image 'node:22-alpine'; reuseNode true } }
            steps {
                sh 'npm ci --cache .npm-cache'
                sh 'npm run lint'
            }
        }

        stage('Tests') {
            agent { docker { image 'node:22-alpine'; reuseNode true } }
            steps {
                sh 'JEST_JUNIT_OUTPUT_DIR=reports npm test -- --reporters=default --reporters=jest-junit'
            }
            post {
                always { junit 'reports/junit.xml' }
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }
    }

    post {
        success { echo "Pipeline reussi : build #${env.BUILD_NUMBER}" }
        failure { echo "Pipeline en echec : voir les logs du build #${env.BUILD_NUMBER}" }
        always {
            sh 'docker logout || true'
            cleanWs()
        }
    }
}