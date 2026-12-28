pipeline {
    agent any

    options {
            timeout(time: 30, unit: 'SECONDS')
            disableConcurrentBuilds()
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building..'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing..'
                sh 'sleep 10'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }
}
