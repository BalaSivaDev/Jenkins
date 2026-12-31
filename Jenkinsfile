pipeline {
    agent any

    options {
        timeout(time: 5,unit:'SECONDS')
    }
    parameters {
        string(name: 'PERSON', defaultValue: 'bala siva', description: 'hi')        
    }
    stages {

        stage ('build') {
            steps {
                echo "this is build"
                echo "hello ${params.PERSON}"
            }   
        
        }

        stage ('test') {
            steps {
                echo "this is test"
            }
        }
    }
}