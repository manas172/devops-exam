pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Pull Source Code') {
            steps {
                checkout scm
                echo 'Source code pulled successfully'
            }
        }

        stage('Verify Source Code') {
            steps {
                bat 'dir'
                echo 'Source code verified successfully'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}