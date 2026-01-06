pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'echo Building... > /tmp/build.txt'
                sh '/var/jenkins_home/userinfo.sh'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Testing... > /tmp/test.txt'
                sh '/var/jenkins_home/script.sh'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo Deploying... > /tmp/deploy.txt'
            }
        }
        
        stage('Post Deploy') {
            steps {
                sh '/var/jenkins_home/choice.sh'
            }
        }
    }
