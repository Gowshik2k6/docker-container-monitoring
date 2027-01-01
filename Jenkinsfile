pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Project Information') {
            steps {
                sh 'echo "Project: Docker Container Monitoring System"'
            }
        }

        stage('Validate Docker Compose') {
            steps {
                sh 'docker compose config'
            }
        }

        stage('Build Nginx Image') {
            steps {
                sh 'docker build -t docker-container-monitoring-nginx:jenkins ./nginx'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded: Docker Compose validated and Nginx image built successfully.'
        }
        failure {
            echo 'Pipeline failed: Please check the console output above for errors.'
        }
    }
}
