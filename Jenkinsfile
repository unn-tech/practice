
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/unn-tech/practice.git'
            }
        }

        stage('Check Source Code') {
            steps {
                sh '''
                    echo "Checking application files"
                    ls -la app/
                    test -f app/app.py
                    test -f app/Dockerfile
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t incident-app:${BUILD_NUMBER} \
                    -f app/Dockerfile app/
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    docker images | grep incident-app
                '''
            }
        }
    }

    post {
        success {
            echo 'GitHub CI Pipeline Successful!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
