pipeline {
    agent any
    tools{
        maven 'Maven-3.9'
    }
    stages {
        stage('git repo & clean') {
            steps {
                //bat "rmdir  /s /q mavenjava"
                bat "git clone https://github.com/poojitha-ai/mavenjavaProject.git"
                bat "mvn clean -f mavenjavaProject"
            }
        }
        stage('install') {
            steps {
                bat "mvn install -f mavenjavaProject"
            }
        }
        stage('test') {
            steps {
                bat "mvn test -f mavenjavaProject"
            }
        }
        stage('package') {
            steps {
                bat "mvn package -f mavenjavaProject"
            }
        }
    }
}
