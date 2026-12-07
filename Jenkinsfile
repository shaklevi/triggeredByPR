pipeline {
    agent any
    stages {
        stage('Inspect PR Branches') {
            when {
                changeRequest()
            }
            steps {
                script {
                    echo "Source Branch: ${env.CHANGE_BRANCH}"
                    echo "Target Branch: ${env.CHANGE_TARGET}"
                }
                // Or directly inside a shell script:
                sh '''
                    echo "PR Source: $CHANGE_BRANCH"
                    echo "PR Target: $CHANGE_TARGET"
                '''
            }
        }
    }
}
