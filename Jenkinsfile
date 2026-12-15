pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "amarnathkv/cartservice"
        
    }

    stages {

        stage('Build Docker Image') {
            steps {
                dir('src') {
                    sh "docker build -t ${DOCKER_IMAGE}:latest ."
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                withDockerRegistry(credentialsId: 'docker-cred', url: 'https://index.docker.io/v1/') {
                    sh "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }
    }
}
