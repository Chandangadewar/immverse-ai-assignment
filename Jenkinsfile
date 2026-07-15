pipeline {
    agent any

    environment {
        IMAGE_NAME = "chandan240603/sample-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker run --rm \
                    $IMAGE_NAME:$IMAGE_TAG \
                    npm test
                '''
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" \
                        --password-stdin

                        docker push $IMAGE_NAME:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker stop sample-app || true
                    docker rm sample-app || true

                    docker pull $IMAGE_NAME:$IMAGE_TAG

                    docker run -d \
                    --name sample-app \
                    -p 80:3000 \
                    $IMAGE_NAME:$IMAGE_TAG

                    sleep 5

                    curl -f http://localhost:80
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully'
        }

        failure {
            echo 'CI/CD Pipeline failed'
        }

        always {
            sh 'docker logout || true'
        }
    }
}