
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'incident-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning GitHub repository...'

                git branch: 'main',
                    url: 'https://github.com/unn-tech/practice.git'
            }
        }

        stage('Check Source Code') {
            steps {
                echo 'Checking application files...'

                sh '''
                    echo "Application directory:"
                    ls -la app/

                    test -f app/Dockerfile
                    test -f app/index.html

                    echo "Source code validation successful!"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${IMAGE_TAG} \
                    -f app/Dockerfile app/
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                echo 'Verifying Docker image...'

                sh '''
                    docker images ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Test Container') {
            steps {
                echo 'Testing Docker container...'

                sh '''
                    docker run -d \
                    --name incident-test-${BUILD_NUMBER} \
                    -p 8081:80 \
                    ${IMAGE_NAME}:${IMAGE_TAG}

                    sleep 5

                    curl -f http://localhost:8081/

                    docker rm -f incident-test-${BUILD_NUMBER}
                '''
            }
        }stage('Deploy') {
    steps {
        sh '''
            kubectl apply -f deployment.yaml
            kubectl rollout status deployment/incident-app
        '''
    }
}
        
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI pipeline completed!'
        }

        failure {
            echo 'FAILURE: Jenkins CI pipeline failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
