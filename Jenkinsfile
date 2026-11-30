pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'mugishajeandedieu/my-web-app'
        DOCKER_CREDENTIALS_ID = 'docker-hub-credentials'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Install & Test') {
            steps {
                bat 'npm install'
                bat 'npm test'
            }
        }
        stage('Build Docker Image') {
            steps {
                bat "docker build -t ${DOCKER_IMAGE}:latest ."
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDENTIALS_ID}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    powershell '''
                        $env:DOCKER_PASS | Set-Content -NoNewline -Path pass.txt
                        cmd /c "docker login -u %DOCKER_USER% --password-stdin < pass.txt"
                        Remove-Item -Force pass.txt
                    '''
                    bat "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }
        stage('Deploy to Local Docker Host') {
            steps {
                bat 'docker rm -f my-web-app || exit /b 0'
                bat "docker run -d --name my-web-app -p 3000:3000 ${DOCKER_IMAGE}:latest"
            }
        }
    }
}
