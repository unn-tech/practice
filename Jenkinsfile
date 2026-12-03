pipeline {
    agent any

    environment {
        IMAGE_NAME = 'incident-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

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
                    ls -la app/
                    test -f app/Dockerfile
                    test -f app/index.html
                    echo "Source validation successful"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} \
                        -f app/Dockerfile app/
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    docker images ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Test Container') {
            steps {
                sh '''
                    set -e

                    CONTAINER_NAME="incident-test-${BUILD_NUMBER}"

                    cleanup() {
                        docker rm -f "$CONTAINER_NAME" 2>/dev/null || true
                    }

                    trap cleanup EXIT

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        -p 8081:80 \
                        ${IMAGE_NAME}:${IMAGE_TAG}

                    sleep 5

                    curl -f http://localhost:8081/
                '''
            }
        }
stage('Deploy') {
    steps {
        echo 'Deploying application to Minikube'

        sh '''
            export KUBECONFIG=/var/lib/jenkins/.kube/config

            /usr/local/bin/kubectl apply -f k8s/deploy.yml

            /usr/local/bin/kubectl rollout status deployment/incident-app \
                --timeout=120s

            /usr/local/bin/kubectl get pods -o wide

            /usr/local/bin/kubectl get services
        '''
    }
}
        
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI/CD pipeline completed!'
        }

        failure {
            echo 'FAILURE: Jenkins pipeline failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
