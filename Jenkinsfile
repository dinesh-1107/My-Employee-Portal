pipeline {
    agent any

    tools {
        maven 'Maven-3.9.16'
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        APP_NAME = "Employee Portal"
        ENVIRONMENT = "Development"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/dinesh-1107/My-Employee-Portal.git'
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('Unit Test') {
            steps {
                echo "Executing Unit Tests"
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo "Running SonarQube Analysis"
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=my-employee-portal'
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo "Building Docker Image"
                bat 'docker build -t my-employee-portal:v1 .'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${ENVIRONMENT}"
                echo "Deployment stage configured"
            }
        }
    }

    post {
        success {
            echo "Build Successful"
        }

        failure {
            echo "Build Failed"
        }

        always {
            cleanWs()
        }
    }
}
