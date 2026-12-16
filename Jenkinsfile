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

        stage('Scan securite') {
            steps {
                sh '''
                  docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    -v trivy-cache:/root/.cache \
                    aquasec/trivy:0.58.0 image \
                    --exit-code 1 --severity CRITICAL --no-progress \
                    $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Push') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                      echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                      docker push $IMAGE_NAME:$IMAGE_TAG
                      docker tag  $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest
                      docker push $IMAGE_NAME:latest
                    '''
                }
            }
        }

        stage('Deploiement recette') {
            when { branch 'main' }
            steps {
                sh '''
                  docker rm -f demo-api-recette || true
                  docker run -d --name demo-api-recette -p 3001:3000 \
                    -e APP_VERSION=$IMAGE_TAG $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Smoke test') {
            when { branch 'main' }
            steps {
                sh '''
                  for i in 1 2 3 4 5; do
                    if docker exec demo-api-recette wget -qO- http://localhost:3000/health; then
                      echo " -> /health OK"; exit 0
                    fi
                    echo "Essai $i/5 : service pas encore pret"; sleep 3
                  done
                  exit 1
                '''
            }
        }

        stage('Validation production') {
            when { branch 'main' }
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: 'Deployer en production ?', ok: 'Deployer'
                }
                echo "Deploiement production simule : $IMAGE_NAME:$IMAGE_TAG"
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