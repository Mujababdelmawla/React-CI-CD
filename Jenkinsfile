pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh '''
                    node --version
                    npm --version
                    npm install
                    npm run build
                '''
            }
        }
    }
}