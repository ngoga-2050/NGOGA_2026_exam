pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting BMI Calculator source code from GitHub'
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
            }
        }
    }
}
