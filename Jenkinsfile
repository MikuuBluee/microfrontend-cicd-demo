pipeline {
    agent any

    environment {
        DOCKER_USER = "dckywdya"
        DOCKER_CRED = "dockerhub-credentials"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t $DOCKER_USER/mfe-1:latest ./mfe-1'
                sh 'docker build -t $DOCKER_USER/mfe-2:latest ./mfe-2'
                sh 'docker build -t $DOCKER_USER/mfe-3:latest ./mfe-3'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CRED}", usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh 'docker push $DOCKER_USER/mfe-1:latest'
                    sh 'docker push $DOCKER_USER/mfe-2:latest'
                    sh 'docker push $DOCKER_USER/mfe-3:latest'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s-deploy.yaml'
                sh 'kubectl rollout restart deployment mfe-1 mfe-2 mfe-3'
            }
        }
    }
}
