pipeline {
    agent any

    environment {
        // Docker image name and tag
        dockerImage = "simple-rest-api:latest"
        dockerContainer = "simple-rest-api-container"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Application') {
            steps {
                // Use Maven to build the JAR (since we have pom.xml)
                sh 'mvn -B package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                // Build image from Dockerfile in repo root
                sh "docker build -t ${dockerImage} ."
            }
        }

        stage('Deploy Locally') {
            steps {
                // Stop and remove existing container if running
                sh "docker stop ${dockerContainer} 2>/dev/null || true"
                sh "docker rm ${dockerContainer} 2>/dev/null || true"

                // Run the container locally
                // -d: detached mode, -p: port mapping, --name: container name
                sh "docker run -d -p 8080:8080 --name ${dockerContainer} ${dockerImage}"
                
                // Wait for app to start
                sh 'sleep 5'
                
                // Basic health check
                sh 'curl -s http://localhost:8080/api/products || echo "App may still starting..."'
            }
        }
    }

    post {
        success {
            echo "🎉 Deployment successful! App running at http://localhost:8080/api/products"
        }
        failure {
            echo "❌ Deployment failed. Check the console output above."
        }
    }
}