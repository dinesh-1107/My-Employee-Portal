@Library('Shared-Library-Task') _

pipeline {

    agent any

    tools {
        maven 'Maven-3.9.16'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                buildApp()
            }
        }

        stage('Test') {
            steps {
                testApp()
            }
        }

        stage('Docker Build') {
            steps {
                dockerBuild("My-Employee-Portal:v1")
            }
        }

    }
}
