pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/swathi203dev/birthday-devops.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t birthday-website:v2 .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker rm -f birthday-container || true
                docker run -d -p 8085:80 --name birthday-container birthday-website:v2
                '''
            }
        }
    }
}