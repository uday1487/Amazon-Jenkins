
pipeline {
    agent {
        label 'windows-agent'
    }

    stages {
        stage('Maven Build') {
            steps {
                checkout scm
                bat '"C:\\Tools\\apache-maven-3.10.2\\apache-maven-3.10.2\\bin\\mvn.cmd" clean install'
            }
        }
    }
}
