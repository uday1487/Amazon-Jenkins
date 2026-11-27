pipeline {
    agent {
        label 'windows-agent'
    }

    environment {
        PATH = 'C:\\Windows\\System32;C:\\Program Files\\Git\\cmd;C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot\\bin;C:\\Tools\\apache-maven-3.10.2\\apache-maven-3.10.2\\bin'

        JAVA_HOME = 'C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot'

        MAVEN_HOME = 'C:\\Tools\\apache-maven-3.10.2\\apache-maven-3.10.2'
    }

    stages {
        stage('Verify Tools') {
            steps {
                bat 'git --version'
                bat 'java -version'
                bat 'mvn -version'
            }
        }

        stage('Maven Clean Install') {
            steps {
                bat 'mvn clean install'
            }
        }
    }

    post {
        success {
            echo 'Maven build completed successfully!'
        }
        failure {
            echo 'Maven build failed. Check the console output.'
        }
    }
}
