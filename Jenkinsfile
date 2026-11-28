pipeline {
    agent { label 'DEV NODE' }

    stages {
        stage('Code Clone') {
            steps {
                git branch: 'master', url: 'https://github.com/Danish0703/two-tier-flaskapp.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t two-tier-flaskapp .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'DockerHubCreds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'docker login -u "$DOCKER_USER" -p "$DOCKER_PASS"'
                    sh 'docker image tag two-tier-flaskapp "$DOCKER_USER"/two-tier-flaskapp'
                    sh 'docker push "$DOCKER_USER"/two-tier-flaskapp:latest'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f mysql flask-app || true'
                sh 'docker volume rm demo-cicd_mysql-data || true'
                sh 'docker compose up -d --build flask-app'
                sh 'docker update --memory 400m --memory-swap 800m mysql || true'
            }
        }
    }
}
