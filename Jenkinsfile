pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                echo "Cloning repository..."
                checkout scm
            }
        }
        stage('Install') {
            steps {
                echo "Installing dependencies..."
                bat 'npm install'
            }
        }
        stage('Build') {
            steps {
                echo "Building the project..."
                bat 'dir'
            }
        }
        stage('Test') {
            steps {
                echo "Running tests..."
                bat 'npm test'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying to staging..."
                bat 'xcopy /E /I /Y . C:\\staging\\my-web-app'
            }
        }
    }
}
