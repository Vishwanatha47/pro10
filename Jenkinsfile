
pipeline {
    agent any

    environment {
        PYTHON = 'C:/Users/sagar/AppData/Local/Programs/Python/Python313/python.exe'
        DOCKER = 'C:/Program Files/Docker/Docker/resources/bin/docker.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Checking Python Application'
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" -m py_compile app.py'
                bat '"%PYTHON%" app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"%DOCKER%" build -t student-demo-app .'
            }
        }

        stage('Push Image') {
            steps {
                echo 'Docker image built successfully'
            }
        }
    }
}
