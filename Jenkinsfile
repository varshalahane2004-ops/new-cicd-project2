pipeline {
    agent any

    stages {
        stage('Clone Code') {
            steps {
                git 'https://github.com/varshalahane2004-ops/new-cicd-project2.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-website .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 8081:80 my-website'
            }
        }
    }
}