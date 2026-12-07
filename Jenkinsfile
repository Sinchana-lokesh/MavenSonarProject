pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'sinchanaci155/jenkins-java-app'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sinchana-lokesh/MavenSonarProject.git'
            }
        }

        stage('Build Application') {
    steps {
        bat '"C:\\Users\\Student-A\\apache-maven-3.10.2\\bin\\mvn.cmd" clean package'
    }
}

        stage('Build Docker Image') {
            steps {
                script {
                    bat '"C:\\Users\\Student-A\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t "sinchanaci155/jenkins-java-app:%BUILD_NUMBER%" .'
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        DOCKER_CREDENTIALS
                    ) {
                        docker.image(
                            "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        ).push()

                        docker.image(
                            "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        ).push('latest')
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
