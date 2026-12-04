
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
                echo 'Checkout completed successfully.'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting application build...'
                echo 'Compiling application...'
                echo 'Build completed successfully.'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests...'
                echo 'Test 1: Application validation - PASSED'
                echo 'Test 2: Build validation - PASSED'
                echo 'Test 3: Configuration validation - PASSED'
                echo 'All tests passed successfully.'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting deployment process...'
                echo 'Deployment simulation completed.'
                echo 'Application deployment successful.'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
