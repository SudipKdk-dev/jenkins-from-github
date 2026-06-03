pipeline {
    // This tells Jenkins to run this on the agent you just set up!
    // If you want it to run anywhere, you would use: agent any
    agent { 
        label 'jenkins_slave_agent' 
    }

    stages {
        stage('Preparation') {
            steps {
                echo 'Step 1: Cleaning up workspace...'
                echo 'Step 2: Preparing variables...'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Simulating a build process...'
                // The 'sh' command runs standard Linux terminal commands
                sh 'sleep 3' 
                echo 'Build complete!'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running automated tests...'
                sh 'sleep 2'
                echo 'All tests passed!'
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying application to the server...'
                sh 'sleep 1'
            }
        }
    }
    
    // The post block runs after all stages finish
    post {
        always {
            echo '🧹 This cleanup step runs no matter what (Success or Failure).'
        }
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Oh no, something failed!'
        }
    }
}
