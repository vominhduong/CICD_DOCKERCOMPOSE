pipeline{
    agent any

    stages{

        stage('build')
        {
            steps{
                echo 'Building the application...'
                sh 'docker compose  build'
            }
        }
        stage('deploy')
        {
            steps{
                echo 'Deploying the application...'
                sh 'docker compose  up -d'
                sleep 10
            }
        }
        stage('test')
        {
            steps{
                echo 'Testing the application...'
                sh 'docker compose  ps'
                sh 'curl http://localhost:9090'
            }
        }
        
    }

}
        