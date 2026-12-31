pipeline {
    agent any 
    options{
        timeout(time: 5, units:'SECONDS')
    }
    
    stages {

        stage('build') {            
            steps {
                echo 'building the code'
            }
        }

        stage('test') {
            steps {
                echo 'testing the code'
                sh 'sleep 10'
            }
        }
    }
}