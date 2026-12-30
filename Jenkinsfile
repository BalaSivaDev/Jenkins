pipeline {
    agent any
    stages {
        stage('Example') {
            steps {
                echo 'Running example stage'
            }
        }
    }
    post {
        always {
            echo 'Cleaning up / archiving artifacts if any'
        }
        changed {
            echo 'Build status changed from the previous run'
        }
        failure {
            echo 'Send failure notification (email, Slack, Teams, etc.)'
        }
        fixed {
            echo 'Build recovered—send recovery notification'
        }
    }
}