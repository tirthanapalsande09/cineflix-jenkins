
pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/tirthanapalsande09/cineflix-jenkins.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t cineflix:latest .'
            }
        }

        stage('Deploy CineFlix') {
            steps {
                sh '''
                    docker rm -f cineflix || true

                    docker run -d \
                    --name cineflix \
                    --restart unless-stopped \
                    -p 8082:80 \
                    cineflix:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'CineFlix deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
