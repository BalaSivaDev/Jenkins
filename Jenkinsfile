pipeline {
    agent any

    options {
        timeout(time: 5, unit: 'SECONDS')       
    }
     parameters{
        string(name: 'PERSON', defaultValue: 'Bala Siva', description:'Hi')
     }

     stages {

        stage ('build') {
            steps {
                echo 'to build'
                echo "hi ${params.PERSON}"
            }
        }

        stage ('test') {
            steps {
                echo 'to test'
            }
        }
     }
        

}