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
                bat 'dir C:\\Windows\\System32'
            }
        }
    }
}
