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

        stage('Docker Tag') {
            steps {
                bat 'docker tag employee-cicd sanketpatil2026/employee-cicd:%BUILD_NUMBER%'
                bat 'docker tag employee-cicd sanketpatil2026/employee-cicd:latest'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    bat 'powershell -NoProfile -Command "$env:DOCKER_PASSWORD | docker login -u $env:DOCKER_USER --password-stdin"'

                    bat 'docker push sanketpatil2026/employee-cicd:%BUILD_NUMBER%'

                    bat 'docker push sanketpatil2026/employee-cicd:latest'
                }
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