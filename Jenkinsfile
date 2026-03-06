


  pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/AyanX0723/Webpage.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building website...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website...'
            }
        }

    }
}
