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
                    @echo off
                    setlocal enabledelayedexpansion
                    set FAILURES=0

                    echo ^<?xml version="1.0" encoding="UTF-8"?^> > test-results.xml
                    echo ^<testsuite name="HTML_Quality_Tests" tests="4"^> >> test-results.xml

                    if exist index.html (
                        echo   ^<testcase name="index.html exists" /^> >> test-results.xml
                    ) else (
                        echo   ^<testcase name="index.html exists"^>^<failure message="index.html file is missing"/^>^</testcase^> >> test-results.xml
                        set /a FAILURES+=1
                    )

                    findstr /i "<html" index.html >nul && (
                        echo   ^<testcase name="Has HTML root tag" /^> >> test-results.xml
                    ) || (
                        echo   ^<testcase name="Has HTML root tag"^>^<failure message="Missing html tag"/^>^</testcase^> >> test-results.xml
                        set /a FAILURES+=1
                    )

                    findstr /i "<title" index.html >nul && (
                        echo   ^<testcase name="Has title tag" /^> >> test-results.xml
                    ) || (
                        echo   ^<testcase name="Has title tag"^>^<failure message="Missing title tag"/^>^</testcase^> >> test-results.xml
                        set /a FAILURES+=1
                    )

                    findstr /i "<h1" index.html >nul && (
                        echo   ^<testcase name="Has main h1 heading" /^> >> test-results.xml
                    ) || (
                        echo   ^<testcase name="Has main h1 heading"^>^<failure message="Missing h1 heading"/^>^</testcase^> >> test-results.xml
                        set /a FAILURES+=1
                    )

                    echo ^</testsuite^> >> test-results.xml

                    echo Total Test Failures: !FAILURES!
                    if !FAILURES! GTR 0 (
                        echo QUALITY GATE FAILED! Stopping pipeline.
                        exit /b 1
                    )
                    echo All 4 HTML Quality Gate tests PASSED!
                '''
            }
            post {
                always {
                    junit allowEmptyResults: false, testResults: 'test-results.xml'
                }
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
                        echo %DOCKER_PASS%| docker login -u %DOCKER_USER% --password-stdin
                        docker push %IMAGE_NAME%:%IMAGE_TAG%
                        docker push %IMAGE_NAME%:latest
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                bat '''
                    docker stop html-ci-app 2>nul || ver >nul
                    docker rm html-ci-app 2>nul || ver >nul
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
            echo "Pipeline failed. Check Console Output and Test Results."
        }
    }
}