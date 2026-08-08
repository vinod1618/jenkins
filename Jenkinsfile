pipeline {
    agent { 
        node {
            label 'roboshop' 
        } 
    }
    environment { 
        course = 'jenkins'
    }
    options {
        disableConcurrentBuilds()
        timeout(time: 5, unit: 'MINUTES')
    }
    parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
        text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')
        booleanParam(name: 'DEPLOY', defaultValue: false, description: 'Toggle this value')
        choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')
        password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    }
    stages{
        stage('build') {
             steps{
                    script{
                        sh """
                            echo "Building" 
                            echo $course
                            sleep 10

                        """
                    }
                }// ...
        }
        stage('test') {
            steps{
                    script{
                        sh """
                            echo "Testing"
                            echo "Hello ${params.PERSON}"
                            echo "Biography: ${params.BIOGRAPHY}"
                            echo "Toggle: ${params.DEPLOY}"
                            echo "Choice: ${params.CHOICE}"
                            echo "Password: ${params.PASSWORD}"

                        """
                        
                    }
            }// ...
        }
        stage('deploy') {
            when{
                expression { "${params.DEPLOY}" == "true"}
            }

            // input {
            //     message "Should we continue?"
            //     ok "Yes, we should."
            //     submitter "alice,bob"
            //     parameters {
            //         string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
            //     }
            // }
            steps{
                    script{
                        sh """
                            echo "Deploying"

                        """
                        
                    }
            }// ...
        }
    }
  // post build
    post { 
        always {     // Here always means even the pipeline is either success or failure it will run
            echo 'I will always say Hello again!'
        }
        success {
            echo "Pipeline success"
        }
        failure {
            echo "Pipeline failed"
        }
    }
}