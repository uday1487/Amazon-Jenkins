pipeline {
    agent {
        label 'windows-agent'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Tools') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean package'
            }
        }
    }
}
