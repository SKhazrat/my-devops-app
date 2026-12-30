pipeline {
    agent any

    tools {
        maven 'Maven-3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build & Test') {
            steps {
                sh 'mvn clean test package'
            }
        }
    }

    post {
        success {
            echo 'Билдът и тестовете минаха успешно!'
        }
        failure {
            echo 'Грешка в пайплайна!'
        }
    }
}
