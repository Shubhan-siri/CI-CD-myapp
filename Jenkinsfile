pipeline {
    agent any

    environment {
        IMAGE_NAME = "myapp:latest"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/<your-username>/myapp.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}")
                }
            }
        }

        stage('Run Tests') {
            steps {
                echo "No tests yet, add your unit tests here."
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([string(credentialsId: 'docker-hub-password', variable: 'DOCKER_PASS')]) {
                    sh """
                    echo $DOCKER_PASS | docker login -u <docker-username> --password-stdin
                    docker tag ${IMAGE_NAME} <docker-username>/myapp:latest
                    docker push <docker-username>/myapp:latest
                    """
                }
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying app..."
                sh "docker run -d -p 3000:3000 <docker-username>/myapp:latest"
            }
        }
    }

    post {
        always {
            echo "Pipeline finished!"
        }
    }
}
