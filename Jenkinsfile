
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ngoga-bmi:1.0 .'
                sh 'docker tag ngoga-bmi:1.0 ngoga2050/ngoga-bmi:1.0'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ngoga2050/ngoga-bmi:1.0
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([string(
                    credentialsId: 'kubernetes-token',
                    variable: 'K8S_TOKEN'
                )]) {
                    sh '''
                        kubectl \
                          --server=https://127.0.0.1:39677 \
                          --certificate-authority=/var/lib/jenkins/k8s-ca.crt \
                          --token="$K8S_TOKEN" \
                          set image deployment/ngoga-bmi-deployment \
                          ngoga-bmi=ngoga2050/ngoga-bmi:1.0 \
                          -n default

                        kubectl \
                          --server=https://127.0.0.1:39677 \
                          --certificate-authority=/var/lib/jenkins/k8s-ca.crt \
                          --token="$K8S_TOKEN" \
                          rollout status deployment/ngoga-bmi-deployment \
                          -n default
                    '''
                }
            }
        }
    }
}
