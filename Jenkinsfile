pipeline {
    agent any
    
    stages {
        stage('Clone') {
            steps {
                echo "🚀 Cloning repository from GitHub"
                git branch: 'dev', url: 'https://github.com/robertosama/webapp-tp.git'
                slackSend channel: '#jenkins-notifications', message: "✅ CLONE: Repository cloned successfully - Build ${env.BUILD_NUMBER}"
            }
        }
        
        stage('Build') {
            steps {
                echo "🔨 Building Docker image"
                sh 'docker build -t robertosama/webapp-tp:latest .'
                slackSend channel: '#jenkins-notifications', message: "✅ BUILD: Docker image built successfully - Build ${env.BUILD_NUMBER}"
            }
        }
        
        stage('Deploy') {
            steps {
                echo "🚀 Deploying application"
                sh '''
                    docker stop webapp-tp || true
                    docker rm webapp-tp || true
                    docker run -d -p 8085:80 --name webapp-tp robertosama/webapp-tp:latest
                '''
                slackSend channel: '#jenkins-notifications', message: "✅ DEPLOY: Application deployed on port 8085 - Build ${env.BUILD_NUMBER}"
            }
        }
    }
    
    post {
        always {
            echo "🎉 Pipeline execution completed"
            slackSend channel: '#jenkins-notifications', message: "🏁 PIPELINE COMPLETE: Build ${env.BUILD_NUMBER} finished"
        }
    }
}
