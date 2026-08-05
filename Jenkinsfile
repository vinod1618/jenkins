pipeline {
    agent { 
        node {
            label 'ROBOSHOP' 
        } 
    }
    stages{
        stage('build') {
             steps{
                    script{
                        sh """
                            echo "Building"
                            exit 1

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