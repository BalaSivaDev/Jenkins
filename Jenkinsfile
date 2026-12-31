pipeline {
    agent any

    options {
        timeout(time: 5,unit:'SECOND')
    }
    parameters {
        string(name: 'PERSON', defaultValue: 'bala siva', description: 'hi')        
    }
    stages {

        stage ('build') {
            steps {
                echo "this is build"
            }   
        
        }

        stage ('test') {
            steps {
                echo "this is test"
            }
        }
    }
}