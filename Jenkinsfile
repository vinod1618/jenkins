pipeline {
    agent { 
        node {
            label 'ROBOSHOP' 
        } 
    }
    environment { 
        course = 'jenkins'
    }
    options {
        disableConcurrentBuilds()
        timeout(time: 5, unit: 'SECONDS')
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

                        """
                        
                    }
            }// ...
        }
        stage('deploy') {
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