pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t gym-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop gym-container || true
                docker rm gym-container || true
                '''
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker run -d --name gym-container -p 80:80 gym-app
                '''
            }
        }
    }
}
