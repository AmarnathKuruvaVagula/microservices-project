pipeline {
    agent any
    environment{
        DOCKER_IMAGE = "amarnathkv/frontendservice"
        IMAGE_TAG = "${BUILD_NUMEBR}"
    }

    stages {
        stage('Build Docker Image') {
        steps {
            dir('src') {
                sh "docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} ."
            }
        }
    }
        
        stage('Push Docker Image') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker-cred', url: 'https://index.docker.io/v1/') {
                        sh "docker push ${DOCKER_IMAGE}:${IMAGE_TAG}"
                    }
                }
            }
        }
    }
}
