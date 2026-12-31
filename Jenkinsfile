pipeline {
    agent any
    parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'hello')
    }

    options {
        timeout(time: 5, unit: 'SECONDS')
        disableConcurrentBuilds()
    }
     stages{

        stage ('build') {
            steps {
                echo 'this is build step'
                echo "${params.PERSON}"
            }
        }

        stage ('test') {
            steps {
                echo 'this is to test'
            }
        }

     }

}