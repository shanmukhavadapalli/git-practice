pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Welcome to my first Jenkins Pipeline'
                sh 'git --version'
                sh 'pwd'
                sh 'ls -l'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage executed successfully'
            }
        }
    }
}
