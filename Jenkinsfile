pipeline {

    agent {

        label 'windows-agent1'

    }
 
    stages {

        stage('Checkout') {

            steps {

                git branch: 'release2',

                    credentialsId: 'github-app-credentials',

                    url: 'https://github.com/mdkamran0401/Amazon-Jenkins.git'

            }

        }
 
        stage('Build') {

            steps {

                bat '"C:\\Tools\\apache-maven-3.10.2\\apache-maven-3.10.2\\bin\\mvn.cmd" clean install'

            }

        }

    }

}
