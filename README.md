pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/shankarsimbu460-crypto/basic-web-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t basic-web-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                docker stop webapp || true
                docker rm webapp || true
                '''
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 80:80 --name webapp basic-web-app'
            }
        }
    }
}
