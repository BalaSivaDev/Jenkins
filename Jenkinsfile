pipeline {
    agent any

    options {
        timeout(time: 5, unit: 'SECONDS')
    }
     stages{

        stage ('build') {
            steps {
                echo 'this is build step'
            }
        }

        stage ('test') {
            steps {
                echo 'this is to test'
            }
        }

     }

}