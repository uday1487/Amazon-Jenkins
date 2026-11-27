pipeline {
    agent {
        label 'windows-agent'
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Git Verification') {
            steps {
                bat 'where.exe git'
                bat 'git --version'
            }
        }

        stage('Java Verification') {
            steps {
                bat 'java -version'
            }
        }

        stage('Maven Verification') {
            steps {
                bat 'mvn -version'
            }
        }
    }
}
