pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test -- --watchAll=false'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage - e.g., upload build folder to server'
                // Example for SSH + rsync deployment:
                // sh 'rsync -avz build/ user@your-server:/var/www/react-app'
            }
        }
    }
}
