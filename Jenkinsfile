pipeline {
    agent {
        label 'windows-agent'
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Verify Git') {
            steps {
                bat 'where.exe git'
                bat 'git --version'
            }
        }

        stage('Verify Java') {
            steps {
                bat 'java -version'
            }
        }

        stage('Verify Maven') {
            steps {
                bat 'mvn -version'
            }
        }
    }
}
