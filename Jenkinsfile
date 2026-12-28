
pipeline {
    agent any

    tools {
            maven 'Maven-3.9.'
        }


    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out application source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Spring Boot application'
                sh 'mvn clean package -DskipTests=false'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t simple-rest-api:latest .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application locally'

                sh '''
                    docker rm -f simple-rest-api-container || true

                    docker run -d \
                        --name simple-rest-api-container \
                        -p 8080:8080 \
                        simple-rest-api:latest
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'docker ps'
                echo 'Deployment completed'
            }
        }
    }
}
