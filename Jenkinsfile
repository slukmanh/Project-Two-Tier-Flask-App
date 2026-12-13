pipeline {
    agent any

    stages {
        stage('Clone repo') {
            steps {
                git branch: 'main', url: 'https://github.com/slukmanh/Project-Two-Tier-Flask-App.git'
            }
        }

        stage('Trivy FS Scan') {
            steps {
                // Scans repository files and Dockerfile for vulnerabilities/misconfigurations
                sh 'trivy fs --format table -o trivy-fs-report.txt .'
                sh 'cat trivy-fs-report.txt'
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build -t flask-app .'
            }
        }

        stage('Trivy Image Scan') {
            steps {
                // Scans the built flask-app Docker image for HIGH and CRITICAL vulnerabilities
                sh 'trivy image --severity HIGH,CRITICAL --format table -o trivy-image-report.txt flask-app:latest'
                sh 'cat trivy-image-report.txt'
            }
        }

        stage('Deploy with docker compose') {
            steps {
                // Stop existing containers if they are running
                sh 'docker compose down || true'
                // Start app, rebuilding flask image
                sh 'docker compose up -d --build'
            }
        }
    }

    post {
        always {
            // Saves both Trivy reports on the Jenkins build page for download/screenshots
            archiveArtifacts artifacts: 'trivy-*.txt', allowEmptyArchive: true
        }
    }
}