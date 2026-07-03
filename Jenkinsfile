pipeline {
    agent any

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
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
            }
        }

        stage('Unit Test') {
            steps {
                echo "Executing Unit Tests"
            }
        }

        stage('Code Quality') {
            steps {
                echo "Running SonarQube Analysis"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${ENVIRONMENT}"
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
