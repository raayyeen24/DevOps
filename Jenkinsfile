 

pipeline {
    agent any

    tools {
        maven 'M2_HOME'
    }

    triggers {
        githubPush()
    }

    stages {
        stage('Recuperation du code') {
            steps {
                checkout scm
            }
        }

        stage('Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }
        stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube') {
            sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=backend -Dsonar.projectName=backend'
        }
    }
}
        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest -f backend/Dockerfile .'
            }
        }

        stage('Docker Push') {
            steps {
               withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker tag backend-app:latest "$DOCKERHUB_USER/backend-app:latest"
                        docker push "$DOCKERHUB_USER/backend-app:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker compose -f /home/vagrant/DevOps-AppGestionDesProjets/docker-compose.yml pull backend
                    docker compose -f /home/vagrant/DevOps-AppGestionDesProjets/docker-compose.yml up -d --no-deps backend
                '''
            }
        }
    }
}
