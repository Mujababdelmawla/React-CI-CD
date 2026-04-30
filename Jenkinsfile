pipeline {
    agent any // any available agent 
    stages {
        stage ('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNose true // reuse the node for the next stages 
                }
            }

            steps {
                sh '''

                    ls -l 
                    node --version
                    npm --version

                    npm install
                    npm run build 

                    ls -l







                '''
            }
        }
    }
}