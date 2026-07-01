@Library('Shared-Library-Task') _

pipeline {

    agent any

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
