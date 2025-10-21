pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'git@github.com:Ikram-coder1/jenkins-demo.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker Image...'
                sh 'docker build -t jenkins-demo .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying container...'
                sh 'docker run -d -p 8080:80 jenkins-demo'
            }
        }
    }
}
