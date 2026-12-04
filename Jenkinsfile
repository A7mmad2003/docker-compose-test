pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
        DOCKERHUB_USER  = "${DOCKERHUB_CREDENTIALS_USR}"
        BACKEND_IMAGE   = "${DOCKERHUB_CREDENTIALS_USR}/car-rental-backend"
        FRONTEND_IMAGE  = "${DOCKERHUB_CREDENTIALS_USR}/car-rental-frontend"
        IMAGE_TAG       = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                dir('car-rental-spring') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('DockerHub Login') {
            steps {
                sh 'echo "$DOCKERHUB_CREDENTIALS_PSW" | docker login -u "$DOCKERHUB_CREDENTIALS_USR" --password-stdin'
            }
        }

        stage('Image Building') {
            steps {
                sh """
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} -t ${BACKEND_IMAGE}:latest ./car-rental-spring
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} -t ${FRONTEND_IMAGE}:latest ./car-rental-angular
                """
            }
        }

        stage('DockerHub Push') {
            steps {
                sh """
                    docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                    docker push ${BACKEND_IMAGE}:latest
                    docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                    docker push ${FRONTEND_IMAGE}:latest
                """
            }
        }

        stage('Docker Compose Up ') {
            steps {
                sh 'docker compose up -d'
            }
        }
        
        stage('Monitoring') {
            steps {
                sh 'docker compose -f monitoring/docker-compose.monitoring.yml up -d'
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}