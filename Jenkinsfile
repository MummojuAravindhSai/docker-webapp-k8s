pipeline {
    agent any
    tools {
        maven 'MyMaven'
    }
    stages {
        stage('Code') {
            steps {
                git branch:'main', url:'https://github.com/MummojuAravindhSai/docker-webapp-k8s.git'
            }
        }
        stage('Build'){
            steps{
                sh 'mvn clean install'
            }                
        }
        stage('CQA'){
           steps{
                withSonarQubeEnv('MySonar') {
                  sh '''
                       mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                      -Dsonar.projectKey=MyProject \
                      -Dsonar.projectName='MyProject' \
                      -Dsonar.host.url=http://18.223.143.213:9000/ \
                      -Dsonar.token=sqa_03c40425097a1a8a833a03e71ba893748ca6d32b
                    '''
                }
           }  
        }
        stage('Quality Gates'){
            steps {
                waitForQualityGate abortPipeline: true, credentialsId: 'sonar-credentials'
            }
        }
        stage('Artifact'){
            steps{
                echo "add your nexus script here"
            }
        }
        stage('Images'){
            steps{
                sh 'docker build -t appimage .'
                sh 'docker build -t dbimage Docker-db'
            }
        }
        stage('scan'){
            steps{
                sh 'trivy image appimage >> app-image-reports.txt'
                sh 'trivy image dbimage >> db-image-reports.txt'
            }
        }
        stage('Registry'){
            steps{
                script {
                    withDockerRegistry(credentialsId: 'dockerhub-credentials') {
                        sh 'docker tag appimage aravindhsaimummoju/dockerwebappk8s:app'
                        sh 'docker tag dbimage aravindhsaimummoju/dockerwebappk8s:db'
                        sh 'docker push aravindhsaimummoju/dockerwebappk8s:app'
                        sh 'docker push aravindhsaimummoju/dockerwebappk8s:db'
                    }
                }
            }
        }
        stage('Compose'){
            steps{
				// sh 'docker-compose build'
                sh 'docker-compose up -d'
                sleep 10
                sh 'docker ps'
            }
        }
    }
}
