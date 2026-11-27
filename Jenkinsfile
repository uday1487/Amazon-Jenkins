pipeline {
    agent {
        label 'windows-agent'
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Check Environment') {
            steps {
                bat 'echo %PATH%'
                bat 'echo %JAVA_HOME%'
                bat 'echo %MAVEN_HOME%'
            }
        }

        stage('Verify Git') {
            steps {
                bat '"C:\\Program Files\\Git\\cmd\\git.exe" --version'
            }
        }

        stage('Verify Java') {
            steps {
                bat '"C:\\Program Files\\Eclipse Adoptium\\jdk-21.0.13.10002-hotspot\\bin\\java.exe" -version'
            }
        }

        stage('Verify Maven') {
            steps {
                bat '"C:\\Tools\\apache-maven-3.10.2\\apache-maven-3.10.2\\bin\\mvn.cmd" -version'
            }
        }
    }
}
