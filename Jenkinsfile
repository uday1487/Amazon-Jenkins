pipeline {
    agent {
        label 'windows-agent'
    }

    environment {
        PATH = 'C:\\Program Files\\Git\\cmd;C:\\Windows\\System32;C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot\\bin;C:\\Tools\\apache-maven-3.10.2\\apache-maven-3.10.2\\bin'
        JAVA_HOME = 'C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot'
        MAVEN_HOME = 'C:\\Tools\\apache-maven-3.10.2\\apache-maven-3.10.2'
    }

    stages {
        stage('Check Tools') {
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
}
