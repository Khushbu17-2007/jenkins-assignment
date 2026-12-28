pipeline {
    agent any
    options { skipDefaultCheckout() }
    stages {
        stage('Pull code') {
            steps {
                dir('my-folder') {
                    git branch: 'develop', url: 'https://github.com/Khushbu17-2007/jenkins-assignment.git'
                }
            }
        }
        stage('Show files') {
            steps {
                sh 'ls -l my-folder'
            }
        }
    }
}
