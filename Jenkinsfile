pipeline {
    agent any

    environment {
        IMAGE_NAME = "laxmikant1109/my-to-do"
        IMAGE_TAG  = "${BUILD_NUMBER}"
        DOCKER_CREDENTIALS_ID = "dockerhub-credentials"
        APP_DIR = "app"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/laxmikantat/To-Do-app.git'
            }
        }

        stage('Verify Project Files') {
            steps {
                sh '''
                    echo "Current workspace:"
                    pwd
                    ls -la
                    echo "App directory content:"
                    ls -la ${APP_DIR}
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                dir("${APP_DIR}") {
                    sh """
                        docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest
                    """
                }
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh """
                    docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    docker push ${IMAGE_NAME}:latest
                """
            }
        }

        stage('Image Cleanup') {
            steps {
                sh """
                    docker image rm ${IMAGE_NAME}:${IMAGE_TAG} || true
                    docker image rm ${IMAGE_NAME}:latest || true
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully."
            echo "Docker image pushed: ${IMAGE_NAME}:${IMAGE_TAG}"
        }

        failure {
            echo "Pipeline failed. Check stage logs."
        }

        always {
            cleanWs()
        }
    }
}