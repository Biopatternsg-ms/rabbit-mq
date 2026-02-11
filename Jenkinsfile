pipeline {
    agent any

    environment {
        NETWORK_NAME = 'general-network'
    }

    stages {
        stage('Prepare Network') {
            steps {
                echo "Verifing network"
                sh "docker network create ${NETWORK_NAME} || true"
            }
        }

        stage('Run Rabbit-mq Service') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'rabbit-credentials', 
                        usernameVariable: 'RABBIT_USER',
                        passwordVariable: 'RABBIT_PASSWORD'
                    )
                ]) {
                    echo 'Starting the Rabbit-mq container and the internal network'
                    sh 'docker compose up -d'
                }
            }
        }
    }
    
}