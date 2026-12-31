pipeline {
    agent any

    options {
        timeout(time: 5, unit: 'SECONDS')       
    }
     parameters{
        string(name: 'PERSON', default value: 'Bala Siva', description:'Hi')
     }

     Stages {

        stage ('build') {
            steps {
                echo 'to build'
            }
        }

        stage ('test') {
            steps {
                echo 'to test'
            }
        }
     }
        

}