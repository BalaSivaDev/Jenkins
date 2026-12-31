pipeline {
    agent any

    options {
        timeout(time: 5, unit: 'SECONDS')       
    }
     parameters{
        string(name: 'PERSON', defaultvalue: 'Bala Siva', description:'Hi')
     }

     stages {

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