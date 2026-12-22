pipeline {
    agent any

    environment {
        IMAGE_NAME = "mahnoorrkhan/jenkins-docker-ci-cd"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                bat '''
                    if not exist index.html (
                        echo index.html missing!
                        exit /b 1
                    )
                    echo Basic HTML check passed.
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat "docker build -t %IMAGE_NAME%:%IMAGE_TAG% -t %IMAGE_NAME%:latest ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat '''
                        echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                        docker push %IMAGE_NAME%:%IMAGE_TAG%
                        docker push %IMAGE_NAME%:latest
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                bat '''
                    docker stop html-ci-app || exit /b 0
                    docker rm html-ci-app || exit /b 0
                    docker run -d --name html-ci-app -p 8081:80 %IMAGE_NAME%:latest
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! App is running at http://localhost:8081"
        }
        failure {
            echo "Pipeline failed. Check Console Output for details."
        }
    }
}