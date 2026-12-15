pipeline {
    agent any

    stages {
        stage('Deploy To Kubernetes') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'EKS-1', contextName: '', credentialsId: 'k8-token', namespace: 'myns', serverUrl: 'https://AEA3AD1EAE1A31F84A8E8AEA61F3EE89.gr7.us-east-1.eks.amazonaws.com']]) {
                    sh '''
                        sed "s|\\${BUILD_NUMBER}|${BUILD_NUMBER}|g" deployment-service.yml > deployment-service-rendered.yml

                        kubectl apply -f deployment-service-rendered.yml
                    '''
                    
                }
            }
        }
        
        stage('verify Deployment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'EKS-1', contextName: '', credentialsId: 'k8-token', namespace: 'myns', serverUrl: 'https://AEA3AD1EAE1A31F84A8E8AEA61F3EE89.gr7.us-east-1.eks.amazonaws.com']]) {
                     sh '''
                        kubectl get deployments -n myns
                        kubectl get pods -n myns
                        kubectl get svc -n myns
                    '''
                }
            }
        }
    }
}
