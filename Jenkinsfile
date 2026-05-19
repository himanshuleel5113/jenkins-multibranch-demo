pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code checkout completed 2'
            }
        }

        stage('Build') {
            steps {
                echo "Building project on branch 2: ${env.BRANCH_NAME}"
            }
        }

        stage('Test') {
            steps {
                echo 'Running test cases 2'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application 2'
            }
        }
    }
}