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
                echo 'Maven build stage'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing stage'
            }
        }

    }
}