
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                checkout scm
            }
        }

        stage('Build & Execute Script') {
            steps {
                bat 'python first.py'
            }
        }

        stage('Code Stability Check') {
            steps {
                bat 'echo "Python script executed successfully!"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
