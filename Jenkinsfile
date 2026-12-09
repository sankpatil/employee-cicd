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
               bat 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
               bat 'mvn test'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                        fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t employee-cicd .'
            }
        }

    }












    post {

        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }

    }
}