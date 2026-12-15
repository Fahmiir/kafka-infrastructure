
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Infrastructure repository is ready'
            }
        }

        stage('Validate Docker Compose') {
            steps {
                bat 'docker compose -p infrastructure config'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker compose -p infrastructure up -d'
            }
        }
    }
}
