pipeline {
    agent any
    environment{
        DOCKER_IMAGE = "amarnathkv/frontendservice"
       
    }

    stages {
        stage('Build Docker Image') {
        steps {
                    sh "docker build -t ${DOCKER_IMAGE}:latest ."
            }
    }
        
        stage('Push Docker Image') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker-cred', url: 'https://index.docker.io/v1/') {
                        sh "docker push ${DOCKER_IMAGE}:latest"
                    }
                }
            }
        }
    }
}
