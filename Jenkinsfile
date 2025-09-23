pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                // Mark the start of the build as pending
                githubNotify context: 'ci/jenkins', status: 'PENDING'
                
                // Example build command
                sh 'echo "Building project..."'

                // Mark build success
                githubNotify context: 'ci/jenkins', status: 'SUCCESS'
            }
        }
    }

    post {
        failure {
            // If the build fails, mark GitHub status as FAILURE
            githubNotify context: 'ci/jenkins', status: 'FAILURE'
        }
    }
}
