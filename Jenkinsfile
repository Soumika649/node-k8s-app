pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Soumika649/node-k8s-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t node-k8s-app:${BUILD_NUMBER} .
                docker tag node-k8s-app:${BUILD_NUMBER} soumika649/node-k8s-app:${BUILD_NUMBER}
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push soumika649/node-k8s-app:${BUILD_NUMBER}'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                sed -i "s/IMAGE_TAG/${BUILD_NUMBER}/g" k8s/deployment.yaml
                minikube image load soumika649/node-k8s-app:${BUILD_NUMBER}
                minikube kubectl -- apply -f k8s/deployment.yaml
                minikube kubectl -- apply -f k8s/service.yaml
                '''
            }
        }
    }
}