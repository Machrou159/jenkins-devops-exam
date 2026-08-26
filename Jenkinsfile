pipeline {

    agent any

    environment {
        DOCKERHUB_USER = 'ismailma159'
        IMAGE_MOVIE = 'ismailma159/movie-service'
        IMAGE_CAST = 'ismailma159/cast-service'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    echo "===== ENVIRONMENT ====="
                    git --version
                    docker --version
                    kubectl version --client
                    helm version

                    echo "===== HELM LINT ====="
                    helm lint ./charts
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    echo "===== BUILD MOVIE IMAGE ====="
                    docker build \
                      -t ${IMAGE_MOVIE}:${BUILD_NUMBER} \
                      -t ${IMAGE_MOVIE}:latest \
                      ./movie-service

                    echo "===== BUILD CAST IMAGE ====="
                    docker build \
                      -t ${IMAGE_CAST}:${BUILD_NUMBER} \
                      -t ${IMAGE_CAST}:latest \
                      ./cast-service

                    echo "===== IMAGES ====="
                    docker images | grep -E "movie-service|cast-service"
                '''
            }
        }

        stage('Push DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                          -u "$DOCKER_USER" \
                          --password-stdin

                        echo "===== PUSH MOVIE ====="
                        docker push ${IMAGE_MOVIE}:${BUILD_NUMBER}
                        docker push ${IMAGE_MOVIE}:latest

                        echo "===== PUSH CAST ====="
                        docker push ${IMAGE_CAST}:${BUILD_NUMBER}
                        docker push ${IMAGE_CAST}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy DEV') {
            steps {
                sh '''
                    echo "===== DEPLOY DEV ====="

                    helm upgrade --install app-dev ./charts \
                      --namespace dev \
                      --create-namespace

                    echo "===== DEV RESOURCES ====="
                    kubectl get pods -n dev
                    kubectl get svc -n dev
                '''
            }
        }

        stage('Deploy QA') {
            steps {
                sh '''
                    echo "===== DEPLOY QA ====="

                    helm upgrade --install app-qa ./charts \
                      --namespace qa \
                      --create-namespace

                    echo "===== QA RESOURCES ====="
                    kubectl get pods -n qa
                    kubectl get svc -n qa
                '''
            }
        }

        stage('Deploy STAGING') {
            steps {
                sh '''
                    echo "===== DEPLOY STAGING ====="

                    helm upgrade --install app-staging ./charts \
                      --namespace staging \
                      --create-namespace

                    echo "===== STAGING RESOURCES ====="
                    kubectl get pods -n staging
                    kubectl get svc -n staging
                '''
            }
        }

        stage('Production Approval') {
            when {
                branch 'master'
            }

            steps {
                input(
                    message: 'Autoriser le déploiement en PRODUCTION ?',
                    ok: 'DEPLOY PRODUCTION'
                )
            }
        }

        stage('Deploy PRODUCTION') {
            when {
                branch 'master'
            }

            steps {
                sh '''
                    echo "===== DEPLOY PRODUCTION ====="

                    helm upgrade --install app-prod ./charts \
                      --namespace prod \
                      --create-namespace

                    echo "===== PRODUCTION RESOURCES ====="
                    kubectl get pods -n prod
                    kubectl get svc -n prod
                '''
            }
        }
    }

    post {

        success {
            echo '======================================'
            echo 'PIPELINE SUCCESS'
            echo '======================================'
        }

        failure {
            echo '======================================'
            echo 'PIPELINE FAILED'
            echo '======================================'
        }

        always {
            echo "Build number: ${BUILD_NUMBER}"
            echo "Branch: ${env.BRANCH_NAME}"
        }
    }
}
