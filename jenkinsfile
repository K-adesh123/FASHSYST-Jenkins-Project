pipeline {
    agent any

    stages {
        stage('Environment Check') {
            steps {
                echo 'Starting FASHSYST Pipeline'
                sh 'whoami'
                sh 'pwd'
                sh 'git --version'
            }
        }

        stage('Source Code Validation') {
            steps {
                sh 'ls -la'
                sh 'test -f README.md'
            }
        }
    }
}